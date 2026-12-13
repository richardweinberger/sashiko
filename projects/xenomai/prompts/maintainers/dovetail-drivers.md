+++
title = "Dovetail: Irqchip, Timer, Clocksource, Console and Network Drivers"
paths = [
    "drivers/irqchip/",
    "drivers/clocksource/",
    "drivers/gpio/",
    "drivers/pinctrl/",
    "drivers/tty/serial/",
    "kernel/time/",
    "kernel/printk/",
    "include/linux/clockchips.h",
    "include/linux/clocksource.h",
]
symbols = [
    "IRQCHIP_PIPELINE_SAFE",
    "handle_oob_irq",
    "CLOCK_EVT_FEAT_PIPELINE",
    "clockevents_handle_event",
    "clockevent_is_oob",
    "tick_install_proxy",
    "tick_notify_proxy",
    "clock_proxy_device",
    "clocksource_user_mmio*",
    "raw_printk",
    "write_raw",
    "netdev_set_oob_capable",
    "netif_tx_lock_oob",
    "netif_schedule_oob",
    "ndo_enable_oob",
    "ndo_disable_oob",
    "PP_FLAG_PAGE_OOB",
    "DMA_OOB_INTERRUPT",
    "DMA_OOB_PULSE",
    "irq_cpuidle_control",
]
+++

# Dovetail: Drivers on the Interrupt Path

These drivers sit between the hardware and the pipeline. Their callbacks run on
the out-of-band stage whenever an interrupt arrives, whatever the in-band
kernel was doing.

## Interrupt controllers

Source: https://v4.xenomai.org/dovetail/porting/irqflow/; `kernel/irq/chip.c`.

- `IRQCHIP_PIPELINE_SAFE` in `irq_chip::flags` asserts that the driver was
  audited for pipelining. `irq_set_chip()` warns about a chip without it when
  pipelining is on. A patch that sets the flag must make the driver true to
  it; a patch that adds a chip, also a stacked or child one such as a GPIO or
  pinctrl interrupt chip, without the flag breaks the boards using it
  (`Medium`).
- The `irq_mask()`, `irq_unmask()`, `irq_ack()`, `irq_mask_ack()` and
  `irq_eoi()` callbacks run out-of-band from the flow handlers. Inside them
  and everything they call:
  - locks are `hard_spinlock_t`. A remaining `spinlock_t` or
    `raw_spinlock_t` is `Critical`;
  - `local_irq_save()` used for atomicity becomes `hard_local_irq_save()`;
  - nothing sleeps, allocates or takes a bus lock. A chip behind a slow bus
    (I2C, SPI) cannot be pipeline-safe.
- Other `irq_chip` callbacks (`irq_set_type()`, `irq_set_affinity()`,
  `irq_bus_lock()`) run in-band, but share state with the ones above. If a
  lock was converted to hard, check that their sections stay short.
- Flow handlers call `handle_oob_irq()` on pipeline entry. When it reports
  that the interrupt was not handled out-of-band, a level-triggered line must
  stay masked until the in-band replay runs, or the interrupt storms. A change
  to the ack, mask or EOI order in a flow handler has to keep this.
- An interrupt goes either to out-of-band or to in-band handlers, never to
  both. Chained and demultiplexing handlers (`generic_handle_domain_irq()` from
  a parent handler) run on pipeline entry too, so the rules above apply to the
  parent's handler.

## Clock event devices

Source: https://v4.xenomai.org/dovetail/porting/timer/;
`include/linux/clockchips.h`; `kernel/time/tick-proxy.c`.

- A device that can drive the real-time core's tick sets
  `CLOCK_EVT_FEAT_PIPELINE`, must be oneshot-capable
  (`CLOCK_EVT_FEAT_ONESHOT`), and sets `clock_event_device::irq`.
- Its interrupt handler calls `clockevents_handle_event(evt)` instead of
  `evt->event_handler(evt)`. A direct call bypasses the proxy and delivers the
  tick to the wrong stage (`Critical`).
- Its interrupt is requested with `IRQF_TIMER`, which keeps it out of the
  threaded and suspended paths.
- When the core takes over the device, its state is
  `CLOCK_EVT_STATE_RESERVED`. A driver that tests
  `clockevent_state_oneshot()` or `clockevent_state_shutdown()` to decide what
  to program has to handle `clockevent_is_oob()` as well.
- The `set_next_event()`, `set_state_*()` and interrupt-acknowledge code of
  such a device runs out-of-band with hard interrupts off. It needs no masking
  of its own, but data it shares across CPUs needs a hard lock, and it must not
  call in-band services.
- An idle state that stops the tick device (`CPUIDLE_FLAG_TIMER_STOP`) loses
  the real-time tick. The core vetoes such states through
  `irq_cpuidle_control()`; a change to idle entry must keep that check.

## Clock sources

Source: https://v4.xenomai.org/dovetail/porting/clocksource/;
`include/linux/clocksource.h`.

- Real-time threads read `CLOCK_MONOTONIC` and `CLOCK_REALTIME` through the
  vDSO without a system call, because a system call would switch them
  in-band. A memory-mapped counter is registered with
  `clocksource_user_mmio_init()` on a `struct clocksource_user_mmio`, so that
  the vDSO can map it into userspace.
- A patch that adds or converts a clocksource on a supported platform and
  registers it with plain `clocksource_register_hz()` leaves real-time
  applications on that platform with a system call per clock read (`Medium`).
- A change to the vDSO clock code must keep the fast path free of system
  calls for the clocksources that are user-mappable.

## Console and printk

Source: https://v4.xenomai.org/dovetail/porting/rawprintk/;
`kernel/printk/printk.c`; `include/linux/console.h`.

- `raw_printk()` writes through the console's `write_raw()` handler, from any
  context, with hard interrupts off. A `write_raw()` implementation must not
  take in-band locks (the port lock included, unless it was converted), must
  not sleep, and waits for the transmitter only as long as it must.
- `raw_printk()` is available under `CONFIG_RAW_PRINTK`. Code outside
  debugging aids should not depend on it.

## Network devices

Source: https://v4.xenomai.org/dovetail/kernel-api/net/devices/.

- A driver announces out-of-band capability with `netdev_set_oob_capable()`
  and implements `ndo_enable_oob()` and `ndo_disable_oob()`. After that its
  `ndo_start_xmit()` and its interrupt handler can run on either stage.
- Locks on the RX and TX paths of such a driver are hard spinlocks. The TX
  queue is locked with `netif_tx_lock_oob()` and `netif_tx_unlock_oob()` where
  the out-of-band stage can contend.
- No DMA mapping or unmapping on the out-of-band path. Buffers come from a
  page pool created with `PP_FLAG_PAGE_OOB` and are mapped in advance;
  `dma_sync_*()` is allowed.
- An interrupt the driver may switch out-of-band is requested with
  `IRQF_NO_THREAD`; `irq_switch_oob()` fails for a threaded action.
- Out-of-band socket buffers are told apart with `skb_is_oob()`. Freeing or
  queueing one through the in-band path from the out-of-band stage is
  `Critical`.

## DMA engines

Source: https://v4.xenomai.org/core/drivers/dma/.

- `DMA_OOB_INTERRUPT` and `DMA_OOB_PULSE` ask a DMA engine to run the
  completion callback out-of-band. A dmaengine driver that accepts them runs
  its interrupt handler and callback path under the out-of-band rules: hard
  locks on the channel, no tasklet, no in-band wakeup.
