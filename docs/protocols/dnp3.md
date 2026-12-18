# DNP3

DNPScop is the DNP3 (IEEE 1815) pair: **DNPScop Master** (the control-centre
side) and **DNPScop Slave** (the outstation). This chapter covers what is
specific to DNP3; the shared windows (Channels, Monitor, PCAP, workspaces) are
in [Using the tools](../shared/channels.md).

## Addressing

A DNP3 channel carries one or more **outstations**, each identified by a **link
address**; the master has its own link address too. On the Master side you set
the master address and the outstation address per channel.

## Points

DNP3 points are grouped by object group, shown on category tabs:

- **Indications** — Binary Input (g1/g2), Double-bit Input (g3/g4).
- **Measurands** — Analog Input (g30/g32), with per-point variation and
  deadband.
- **Counters** — Counter (g20/g22) and Frozen Counter (g21/g23).
- **Controls** — Binary Output / CROB (g10/g11/g12), Analog Output (g40/g41/g42).
- **Strings** — Octet String (g110/g111).
- **Internal Indications** — the IIN bits (its own tab; see below).

Each point has a **class** (0/1/2/3) that decides how it is reported.

---

## DNPScop Master

### Start-up and polling

When a channel starts, the Master runs a configurable start-up sequence
(clear restart, time sync, integrity poll) and then its scheduled polls. The
schedule lives in the **Messages** window.

### Messages window

Right-click an outstation → **Messages…**. The window has two tabs.

![DNP3 Master Messages — Communication Flow](../assets/screenshots/dnp3-master-commflow.png)

#### Communication Flow

The scheduled messages, grouped by phase — **Communication Start** (one-shots on
connect), **Integrity**, **Cyclic** and **Idle**. Each row is a message with an
enable checkbox, parameters, a period and a countdown. Pick an **RTU DNP3 level**
and **Suggest from level** to seed a sensible schedule. Use **+ Add message** to
add a class poll, a group read (with variation), a time sync or an ASSIGN_CLASS.

#### Inspect

![DNP3 Master Messages — Inspect](../assets/screenshots/dnp3-master-inspect.png)

The **Inspect** tab sends **one message at a time** with its parameters chosen
inline — a bench for poking an outstation. Each row has a **Send** button.

- **Link messages** — Reset Link, Link Status.
- **Classes** — Class read (Class 0/1/2/3), Enable / Disable unsolicited
  (Class 1/2/3).
- **Group read** — one row per family (Binary, Double-bit, Binary Output,
  Counters, Frozen Counters, Analog, Analog Output, Octet Strings, Binary and
  Analog command events). Each row has:
    - a **Static / Event** toggle (picks e.g. g1 vs g2),
    - a **variation** combo (`v0 (any)` plus the family's variations),
    - a **range** selector — **All**, **Range** start..stop, **Count** (first N)
      or **List** of indices.
- **Time** — Write Time v1 (g50v1), Write Time v3 (LAN: record + write g50v3), a
  standalone Record Current Time, and Read Time.
- **Internal indications** — **Write IIN (g80v1)**: pick any of the 16 bits
  (`IIN1.0` … `IIN2.7`, with their names) and the value **0** or **1**, then
  **Send**. IEEE 1815 lets a master write only IIN1.7 = 0; the other bits and
  the value 1 are offered for testing (a conforming outstation answers them with
  a parameter error, IIN2.2). **Clear restart (IIN1.7 = 0)** sends the standard
  write in one click.
- **Assign class** — per static group, a single-class radio (0/1/2/3) and
  All/Range.

Replies appear on the Communication Flow events and in the
[Communication Monitor](../shared/monitor.md).

See the walk-through in [Inspect (one-shot messages)](../how-to/inspect-messages.md).

### Live Data Map and the RTU's points

**View → Live Data Map** lists every point the outstation has reported (static
and event) for the selected channel / RTU, with value, quality flags and
timestamp. It is the received image; the RTU's own **Points** window
(right-click an RTU → **Points…**) is the configured map — the named points
you poll, chart and control.

**Import to RTU** on the Live Data Map copies the received points into that
map in one click: every (type, index) listed that the map does not have yet is
added, named by type and index (`BI 100`, `AI 3`, `BO 1`…); addresses already
in the map are skipped, so names and scaling you entered are kept. The filter
row limits what is imported — filter to `index: 1-10` and only those are added.
A confirmation shows how many points will be added and how many are skipped.
The button is greyed when there is nothing new to import.

### Sending controls

From the point map, operate a control point (CROB / analog output) with
Direct-Operate or Select-before-Operate. See
[Send a control](../how-to/send-a-control.md).

### Automatic reactions

The Master can react to the outstation's IIN bits: clear a reported restart
(IIN1.7 → WRITE g80), sync the clock on IIN1.4, re-poll on buffer overflow
(IIN2.3), and so on. These are per-outstation settings.

Each reaction sends its request once and waits for the answer to that request
(or its timeout) before it looks at the IIN bits again: a poll that was already
waiting to go out may still report the bit, and does not trigger a second write.
If the outstation still reports the bit in the answer to the write itself, the
Master reacts again.

### Quality flags

The flags column of the Live Data Map, the point map and the event log shows the
raw flag octet and the names of the bits set, read by the point's data type
(see [Quality flags by data type](#quality-flags-by-data-type)): `0x21
(Online,Chatter)` on a binary input, `0x41 (Online,RefErr)` on an analog,
`0x61 (Online,Rollover,Discont)` on a counter. The state bits of the binary
types are the value, so they are part of the hex but are not named.

---

## DNPScop Slave

### Simulating an outstation

Add outstations to a channel, give each a link address and points, and start the
channel. Edit point values in the map to drive the data the master reads;
event-class points generate events, optionally delivered unsolicited.

### Quality flags by data type

The **flags** button of a point row (advanced columns) and the **Point Detail**
window (double-click a row) offer the quality bits of the point's own data type.
Bits 0 to 4 are the same everywhere; bits 5 and 6 depend on the type:

| Bit | Binary input | Double-bit input | Binary output status | Counter / frozen counter | Analog input / analog output status |
|---|---|---|---|---|---|
| 0 (`0x01`) | Online | Online | Online | Online | Online |
| 1 (`0x02`) | Restart | Restart | Restart | Restart | Restart |
| 2 (`0x04`) | Comm Lost | Comm Lost | Comm Lost | Comm Lost | Comm Lost |
| 3 (`0x08`) | Remote Forced | Remote Forced | Remote Forced | Remote Forced | Remote Forced |
| 4 (`0x10`) | Local Forced | Local Forced | Local Forced | Local Forced | Local Forced |
| 5 (`0x20`) | Chatter Filter | Chatter Filter | reserved | Rollover | Over Range |
| 6 (`0x40`) | reserved | state | reserved | Discontinuity | Reference Error |
| 7 (`0x80`) | state | state | state | reserved | reserved |

Toggling a flag with the **flags** button sends one event with the current
value and the new quality; in Point Detail the flags go out with **Apply
update**. With several rows selected the **flags** button changes all of them;
a row of another data type takes only the bits its type has. Notes:

- **Over Range** is also set by the slave itself when the value does not fit
  the variation being sent (for example a 16-bit analog above 32767).
- **Rollover** is obsolete since IEEE 1815-2012 (outstations should not set it,
  masters should ignore it). It is offered so that a master's handling of older
  devices can be tested; the slave does not set it when a counter wraps. Bit 5
  is set by the slave in one case: a count above 65535 sent in a 16-bit
  variation goes out as 65535 with the bit set.
- In scripts the bits are `Q.ONLINE`, `Q.RESTART`, `Q.COMM_LOST`,
  `Q.REMOTE_FORCED`, `Q.LOCAL_FORCED`, `Q.CHATTER_FILTER`, `Q.OVER_RANGE`,
  `Q.REFERENCE_ERR`, `Q.ROLLOVER` and `Q.DISCONTINUITY`.

### Points per object group

By default a response packs every point of one group and variation under a
single object header — one range for a contiguous run of static points, one
count-prefixed header for the events of a group. Two RTU settings cap that, for
masters that limit the objects they accept under one header:

- **Max points per object group** (RTU **Settings… → Application / Command**,
  *Message* section) applies to every response: class polls, group reads and the
  Class 0 scan. A longer run of static points is split into ranges of that
  length and events into several headers of the same group / variation, in
  buffer order. `0` = unlimited (the default).
- **Max points per object group** on the **Unsolicited and Event buffer** tab
  (under *Null unsolicited on start-up*) is the unsolicited messages' own limit:
  tick the box and set the value (`0` = unlimited). Unticked, unsolicited
  messages follow the general setting.

The message size is still the channel's *Application Layer Max Message Size*:
the extra headers count against it, and events that no longer fit wait for the
next poll with the class IIN bit set, as before.

### Internal Indications tab

The point window has an **Internal Indications** tab where you view and manually
set the IIN bits, per master/buffer slot — useful for making a master handle a
restart, need-time, or buffer-overflow indication. Each row shows the bit number
on the left (`IIN1.4`) and a checkbox with the bit name; the class bits
(IIN1.1 – IIN1.3) follow the event buffers and cannot be ticked. The DNP3
Master's point window has the same tab, with the same rows, showing the last IIN
received from the outstation: there the checkboxes are read only and a set bit's
name is drawn in amber.

### IIN settings (RTU Settings)

RTU **Settings…** has an **Internal Indications (IIN)** tab (the third tab) that
sets how the RTU handles its IIN bits:

- **Allow the master to write 0 to IIN1.4** — off by default (also on the
  *Time and restart* tab, directly below *Need time at start-up*). IIN1.4 (need
  time) is read only in IEEE 1815: off, a WRITE g80v1 of index 4 is answered with
  a parameter error (IIN2.2). On, a write of 0 to index 4 is accepted without
  the error, and the combo beside the option says what it does: **Clear IIN1.4**
  (the bit clears; the clock is not counted as synced) or **Keep IIN1.4 until a
  time sync** (the bit stays until the master writes the time, g50). A written 1,
  or any index other than 4 and 7, is always a parameter error and changes
  nothing. IIN1.7 = 0 is always accepted.
- **Device restart at start-up (IIN1.7)** — on by default (also on the *Time and
  restart* tab).
- **Need time at start-up (IIN1.4)** — the same option as on the *Time and
  restart* tab, with its sync period.
- **Open Internal Indications…** shows the live bits of each master.

Opening a workspace, starting the channel and enabling the RTU are start-ups.
COLD and WARM restart always set IIN1.7.

### Event buffers

Right-click a channel → **Event Buffers…** shows each RTU's queued events, per
master. **Clear all buffers** (under the RTU heading) and **Clear** (on each
master) drop the queued events at once — the unsolicited and confirm state is
kept. RTU **Settings… → Unsolicited and Event buffer → Clear the event buffers
when the RTU stops** (off by default) drops them whenever the channel is stopped
or the RTU is disabled.

### Changing a point's index

Right-click a point → **Change address…**, or select several rows and use
**Change address…** on the selection bar. The first row in screen order gets the
index you enter, the next ones follow (+1 each). If an index is already used by a
point that does not move, nothing changes and the dialog says which one. Glue
logic, simulation, queued events, tags, Watch rows and charts follow the point.
In **Point Detail** the index field has a **Set** button that does the same for
one point. The DNP3 Master's point map offers **Change address…** too (the row
then shows what the outstation reports at the new index).

### Communication Tests window

![DNP3 Slave Communication Tests](../assets/screenshots/dnp3-slave-commtest.png)

Right-click an outstation → **Communication Tests…** (right below Settings) opens
the fault-injection panel. Each fault has its own trigger (Off / Always / Once /
Every Nth) and a live *Fired* count:

- **Request handling** — No reply (drop the request), Response delay.
- **Link layer** — bad header CRC, bad data-block CRC, NACK confirmed user data
  (FC 1), NOT_SUPPORTED (FC 15), drop the link ACK, ignore RESET_LINK_STATES,
  ignore FCB, FCB filter (only accept FCB = 0 / 1).
- **Transport / application** — clear the transport FIN, wrong application
  sequence number.

(The IIN flags are **not** here — they have their own Internal Indications tab.)

See [Simulate faults](../how-to/simulate-faults.md).

---

## Timeouts and parameters

The channel **Settings…** dialog carries the DNP3 timers and sizes — link
confirm mode and timeout, application fragment size, control index qualifier
(0x28 / 0x17) — alongside the shared auto-reconnect, RS-485 and TLS options.
