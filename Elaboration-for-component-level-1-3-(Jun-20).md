
What happens after one call x.elaborate()
=========================================

ComponentLevel1: update blocks, U-U explicit constraints
----------------

+ 1> tag name and collect descendants (into a flat list --> better organization)
+ 1> enumerate collected objects
  + 1> collect and store update blocks and constraints of each descendant in x
+ 1> just copy explicit constraints over to constraints

+ 1> schedule update blocks
+ 1> generate tick function
+ 1> replace the ports with variables

ComponentLevel2: read/write/calls with slicing/nesting, U-RD/WR expl/impl constraints, update_on_edge
----------------

+ 1> tag names and collect
+ 1> enumerate collected objects:
  + 2> process update blocks, figure out what connectables each update block reads/writes
  + 1> collect update blocks and constraints
  + 2> collect metadata
+ 2> tag name and collect once more
+ 2> check multi-writer, port type
+ 2> process impl/expl constraints using the metadata

+ 1> schedule update blocks
+ 1> generate tick function
+ 1> replace the ports with variables

ComponentLevel3: nets
----------------

+ 1> tag name and collect
+ 1> enumerate collected objects and 
  + 2> process update blocks, figure out what connectables each update block reads/writes
  + 1> collect update blocks and constraints
  + 2> collect metadata of update blocks
  + 3> collect nets
+ 2> tag names and collect once more
+ 2> check multi-writer, port type
+ 3> resolve nets
+ 3> check nets
+ 3> generate net update blocks
+ 2> process impl/expl constraints using the metadata

+ 1> schedule update blocks
+ 1> generate tick function
+ 1> replace the ports with variables