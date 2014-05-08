void update()

Overview
--------

Calling this function, updates all the HIDs **that are active**. If the mouse or keyboard are in a different mode than 1, this function updates their internal values too.

This function **should be placed in the main program loop** or on a different thread that only updates human-interface-devices.

