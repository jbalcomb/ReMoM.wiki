Here's what I know and the options:

Key fact: Borland's overlay manager hooks INT 3Fh. Every overlay load goes through it. The stub for each overlaid function does MOV AX, <segment_table_index> then INT 3Fh. So at the handler entry, AX = overlay segment index.

Option 1 — Trap INT 3Fh in DOSBox

At runtime, read IVT[3Fh]: d 0:FC gives the 4-byte far pointer to the handler
bp <handler_address> — fires on every overlay load
AX at the break = segment table index (0–175 from the borland table)
You need a pre-built table: index → segment name → functions
Option 2 — Trap the specific overlay thunk stubs

Each overlaid function has a resident stub. You'd breakpoint the stub for the specific function you care about, not every load.
Finer-grained but requires knowing the stub address per function.
Option 3 — Watch the overlay buffer address

The overlay manager loads segments into a fixed buffer. Watch that memory range for writes.
Tells you when a segment lands but not which one without cross-referencing.
For Option 1, the lookup table needs:

borland-ovrinfo.json: index → segment_base_linear (= load address)
IDA function dump: function → segment start EA
Those two join on segment_base_linear == segment_start_EA. I can generate that table as a script. Want me to build it?

