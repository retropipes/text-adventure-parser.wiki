\#Text Adventure Parser Grammar v2

\#The first character in a line tells the parser what kind of line this is.

\#Lines that start with "#" are comments.

\#Other line types:

\#! = Adventure file type ID

\#^ = Adventure format version

\#~ = Adventure name

\#$ = Adventure summary

\#& = Adventure file version (default 0)

\#% = Adventure author name (default empty)

\#@ = Adventure author contact (default empty)

\#* = Adventure last updated (date/time stamp in UTC, default now as of last save)

\#1/2/3/4/5/6/7/8/9/0 = Additional argument values (must follow a command taking more than 1 argument)

\#/ = Continuation of previous command

\#// = Nested continuation (no limit on nesting)

\#F = First room name

\#f = Final room name (used as a hint, if specified)

\#N = Room name

\#n = Room exit definitions

\#C = Room command (what the user inputs)

\#c = Room command (only works once)

\#D = Room description text

\#d = Room description text to be displayed once

\#I = Show player inventory

\#i = Show room inventory

\#T = Text to display

\#t = Text to display once

\#W = Warp to room

\#w = Kill current room and warp to room

\#K = Kill player (with text - ends game)

\#k = Kill command in current room

\#A = Add object to player inventory

\#a = Add object to current room

\#R = Remove object from player inventory

\#r = Remove object from current room

\#L = Alter state of object in player inventory (2 args: obj name, new state)

\#l = Alter state of object in current room (2 args: obj name, new state)

\#P = Test presence of object in player inventory (3 args: obj name, true result, false result)

\#p = Test presence of object in current room (3 args: obj name, true result, false result)

\#S = Test state of object in player inventory (4 args: obj name, state name, true result, false result)

\#s = Test state of object in current room (4 args: obj name, state name, true result, false result)

\#E = Equip object (transfers object from player inventory to player equipment)

\#e = Test presence of object in player equipment (3 args: obj name, true result, false result)

\#U = Unequip object (transfers object from player equipment to player inventory)

\#u = Test state of object in player equipment (4 args: obj name, state name, true result, false result)

\#Q = Alter state of object in player equipment (2 args: obj name, new state)

\#q = Define object in initial player equipment (4 args: name, initial state, can be dropped, can change state)

\#O = Define object in current room (4 args: name, initial state, can be taken, can change state)

\#o = Define object in initial player inventory (4 args: name, initial state, can be dropped, can change state)

\#G = Define global command (up to 11 args: first is command name)

\#g = Define global command that only works once (up to 11 args: first is command name)

\#V = Activate global command

\#v = Deactivate global command

\#B = General response for bad command

\#b = Room specific response for bad command

\#H = Global hint or help text

\#h = Room-specific hint or help text

\#J = Jump to subroutine with name

\#j = Jump to subroutine with name once

\#M = Start of subroutine with name

\#m = End of subroutine with name

\#T = Return from subroutine with success

\#t = Return from subroutine with failure

\#Z = Begin quest

\#z = End quest

\#Y = Set quest status

\#y = Test quest status equal to

\#X = Test quest status greater than

\#x = Test quest status less than

\#I = Increment quest status

\#i = Decrement quest status

\#= = Define synonym

\#+ = Show inventory

\#- = Show equipment

\#: = Show quest status

\#; = Show quest details

\#_ = Show statistics

Any other characters are not used currently.