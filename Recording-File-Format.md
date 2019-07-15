User recordings of robot behavior require a file format.  2019-07-14 Here are a few tentative notes on that format.  

# Head info #
UINT32 file version
ULONG date (epoch since jan 1, 1970)
DOUBLE frames per second

# World info #
World serialized to file, which should serialize all children and sub children and so on.

# Frame data #
unknown number of either
(a) ANOTHER FRAME FLAG + Single Frame
(b) NO MORE FRAMES FLAG

# Single frame #
ULONG frame number
- action data

# Action data #
unknown number of either
(a) ANOTHER ACTION FLAG + Single Action
(b) NO MORE ACTIONS FLAG

# Single Action #
Action serialized.  actions are not undo-able?
