# c166_disasm

Linear C166/C167 disassembler as an IDA Pro plugin.

IDA's stock C166 module fragments DPP-banked EDC15 code into tiny 2-4 byte
"functions" and mis-renders operands, which makes tracing the fuel/CAN routines
hard. This plugin gives a clean linear decode of any address range (no
function-boundary guessing) and returns it as text, so it can also be driven
programmatically over the IDA MCP server.

Author: Kristof (krstoff.com).

## Files

- `c166_disasm.py` - the plugin
- `c166_is.txt`, `c166_cc.txt`, `c166_sfr.txt` - opcode / condition-code / SFR
  tables (must stay next to the .py)

## Install

Copy all four files into the IDA user plugins directory:

    %APPDATA%\Hex-Rays\IDA Pro\plugins\

No pip packages are required - it uses only IDAPython (`ida_bytes`,
`ida_idaapi`, `ida_kernwin`, `idc`), which ship with IDA. Restart IDA (or reload
plugins) to pick up the menu action.

## Interactive use

In IDA: Edit > Plugins > "C166 linear disassembler", or hotkey Ctrl-Shift-D.
It prompts for a start address (defaults to the cursor) and a byte count, then
prints the linear listing to the Output window.

Address = IDA address. For the EDC15 image loaded with the flash at 0x80000,
IDA address = file offset + 0x80000.

## Use with MCP (ida-pro-mcp)

Requires the ida-pro-mcp server already running inside IDA (the `py_eval` tool).
From an MCP `py_eval` call:

    import sys, os, importlib
    p = os.path.join(os.environ['APPDATA'], 'Hex-Rays', 'IDA Pro', 'plugins')
    sys.path.insert(0, p) if p not in sys.path else None
    import c166_disasm as c
    importlib.reload(c)
    print(c.disasm(0x94640, 0x40))     # start EA, length in bytes

`c.disasm(start_ea, length)` reads live IDA bytes and returns the listing as a
string.

## Standalone (no IDA)

The core decoder is pure Python and works on a raw buffer:

    from c166_disasm import C166Disassembler
    d = C166Disassembler()               # loads tables from this dir
    buf = open("firmware.bin", "rb").read()
    for ea, raw, text in d.decode_range(buf[0x14640:0x14680], 0x94640, 0x40):
        print("%08X  %-8s  %s" % (ea, raw, text))
