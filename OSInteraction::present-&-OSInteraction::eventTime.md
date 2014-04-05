###osi.present
type: unsigned long long (64 bit)

Holds 'present time', in nanoseconds, since system start (i think...) which is updated when calling osi.checkMSG(). This variable is highly used by internal osi functions.

This variable and every variable that is updated using osi.getNanosecs() will reset every year or so... no precise calculations were done...
###osi.eventTime
type: unsigned long long (64 bit)

Holds the time when the last message or event was received from the operating system, in milliseconds. It is highly used internally by osi - not much use for it otherwise.
