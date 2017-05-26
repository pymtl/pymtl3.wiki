Roadmap: Close up RTL part (Level 1-3) before going to method part
------------------------------------------------------------------

  Yield: highly productive python based RTL modeling framework

  Related: More succinct than pymtl-v2. Higher-level and (hopefully)faster
           than myhdl. Stronger than cascade in terms of translation.
           Way more beautiful than SystemC RTL.

  + Fast pypy simulation at scale, RPython Bits
  + Detailed error message and high robustness
  + Extensive DC-synthesizable Verilog translation and C++ translation
  + Verilog/SystemC port-based import
  + Enable multiple reset signals and clock domains

Tentative plan: due mid-July (7 weeks)
--------------------------------------
  + 2 weeks on ramping up robustness, detailed error message and tests
  + 2 weeks on translation
  + 1 week  on v/sc import
  + 1 week  on multiple clock domain and reset signals
  + 1 week  on simulation performance and native study
  - (explore rpython Bits, if there is time left)

Software architecture: reuse the code base of each part by inheritance
-------------------------------------------------------------------------
Overall it's very similar to v2

  components/
  + Components: NamedObject, UpdateOnly, UpdateWithVar, UpdateConnect
  + Connectable: Connectable, Wire, Const, ValuePort, PortBundle

  tools/
  + Tool/Pass : SimBase,     SimLevel1,  SimLevel2,     SimLevel3,
                and translation/integration

  datatypes/:
  + Datatypes : Bits, helper functions

  * The very first key question: NAME OF THESE classes?

Narrative: always beware of Bits slicing and nested datastruct
--------------------------------------------------------------

  0. **NamedObject/SimBase, Connectable, Bits**
    - SimBase only support recursive name tagging on NamedObjects
    - Connectable only implements union-find set
  
  1. **UpdateOnly/SimLevel1 (update blocks, just variables)**
    - UpdateOnly caches the source and AST in type(s) for "hacky"
    - SimLevel1 schedules upblks based on U-U explicit constraints only
    - 3 ways to assemble the tick function: normal, unroll, hacky
    - No wires/valueports, no connection concept
  
    * Syntactic sugar: UpdateOnly provides @s.update
 
  2. **UpdateWithVar/SimLevel2, Wire**
    - UpdateWithVar caches the read/write name strings in type(s)
    - Explicit constraints: U(up) < RD/WR(x) where x is a Wire
    - Implicit constraints: U1 == WR(x) < RD(x) == U2
    - No connections

    * Syntactic sugar: UpdateWithVar provides @s.up_on_edge

  3. **UpdateConnect, ValuePort, Const**
    - ValuePort and connectable Const.
    - Difference between Wire and ValuePort: cannot connect a Wire to a
      Valueport that lies deeper or shallower in the hierarchy.

    * Syntactic sugar: UpdateConnect overrides __call__ for verilog-style
                  instantiation and also provides connect/connect_pairs.

  0-3 forms the RTL simulation part of framework. At level3, translation
  tools and integrations are added.

A LOT of questions
------------------

  - What does the error messages look like?
  - What corner cases/errors do we want to catch?
  - ...
