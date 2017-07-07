- Arbitrary verilog import: one has to parse the verilog

- Arbitrary nested struct type: python doesn't have template so one has to trade off performance for syntax

- Translating interfaces to verilog:  

- Translating nested data struct types to verilog: python object's __dict__ is unordered

- Translating 3D array of wires: not supported by SV

- A bits is sliced into two parts in which one is sequential but the other is combinational?
