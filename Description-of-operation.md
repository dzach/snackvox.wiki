## Description of operation
NOTE: 

- The slanted notion *-option* referes to a widget option. 
- *body* refers to audio content where the sound is above the trigger level, including troughs in between shorter than *-hold* seconds .

![how does it work](https://github.com/dzach/snackvox/blob/master/img/howdoesitwork.png)

Diagram description:

- time progresses from left to right
- *th* follows *t0*, trailing it by head time (*fH* frames).
- At *f1* the level drops below the trigger level, but hold 
  frames (*fh*) keep the event going.
- At *f2* the level rises again above trigger level.
- At *f3* the level drops again below trigger level.
- At *t4* the hold frames are exhausted, and the sound event ends.
- *Head* (*fH*) and *tail* (*fT*) frames are prepended and appended to the body.
- *th* marks the start of the head frames and *tt* the end of the 
  tail frames. These become the *start* and *end* pointers of the
  sound event. 

### Details:

The **switch** function works by examining the incoming audio for the presense of a sound. The **on** and **off** state of the switch depends on the following criteria:
- If a sound exists and is above a trigger level set with *-threshold*, or if a sound has just dropped below the trigger level but *-hold* time has not yet expired, then the switch is **on**. 
- If the sound has been below the trigger level for more than *-hold* seconds, then the switch is **off**. 

The transitions between the **on** and **off** states define a **sound event**. 

At the beginning and the end of a sound event, the *-oncommand* and *-offcommand* callback routines are called, if defined, with the following arguments in a [dict] format: *sound* object, *start* sample, *end* sample, *minlevel*, *maxlevel*, *onframes*, *continuous*-on frames. Certain arguments, i.e. *end*, *onframes*, *continuous*, have only meaning with the *-offcommand*.

The *-offcommand* callback can make use of the *start* and *end* values and, for example, further examine and/or save the sound event to disk.

The *activate* command acts similarly to a power knob; it turns on the widget and activates an internal timer which kicks in at frequent intervals and allows *snackvox* to continuously examine the contents of the widget's sound object. 

The **switch** functionality of the widget is turned on and off with the *start* and *stop* commands, independently from the *activate* command. This helps monitor the incoming sound without necessarily invoking the callback routines.

During each cycle of the detection process, the contents of the sound object, i.e. the sound samples, are segmented into **frames**. A *-head* length of past audio is kept in the sound object, as *snackvox* progresses through each frame. Each frame's maximum level value is written to the *-levelvariable*. Then:

- If the switch is *stop*'ped, the process goes immediately into sleep, waiting for another cycle to come.
- If the switch is *start*'ed, the process continues by examining the trigger criteria described above.
	- When a sound rises above the trigger level, the *start* pointer is set to point *-head* seconds back into past audio, and the *-oncommand* callback routine is called.
	- If a sound drops momentarily below the trigger level for less than *-hold* seconds and then rises again, the process continues.
	- If a sound drops for more than *-hold* seconds below the trigger level, then this is deemed the end of the sound. The *end* pointer is set to point *-tail* seconds after the last on-frame end, and the *-offcommand* callback is called. The *start* and *end* pointers define the extent of a sound event.

### Advantages ###
- Keeping *-head* seconds of past audio recorded before the onset of a sound event allows *snackvox* to capture the very start of a sound event, even when the sound is still below the trigger level. This cannot be easily accomplished by e.g. lowering the trigger level, because it would at the same time introduce numerous false events due to noise. Also, not all interesting sounds have enough energy at their onset to trigger a capture event by the sound apparatus.
- Going to sleep between cycles allows low end processors to easily cope with the detection and capture process, while at the same time performing other tasks. *Snackvox* successfully runs on a Raspberry Pi Zero as a sound sensor, while at the same time transferring the sound files it creates to a remote server using *rsync*. CPU utilization while listening is less than 15%. To avoid SDcard wear, a ramdisk can be effectively used.
- The low CPU load allows other tools to be used along *snackvox*, like [SoX](http://sox.sourceforge.net/) - the **Sound eXchange** tool for ***nix** like machines.
