<!-- <h3 id="netio">NetIO</h3> -->
### NetIO
<b><i>
NOTE: While the NetIO application is no longer supported by its developers,
it still works and the NetIO plug-in may still be useful to those still using the app.
</i></b>
<br>
<br>
MQTT devices can be controlled via NetIO using a "netioaction" command in the NetIO application.
All forms of the serial commands are available for NetIO as well.
<br>
<br>
For example, to have a button set up to toggle a device <i>named</i> "sonoff1",
the button's <i>sends</i> attribute would be set to:
<pre>
    sends: netioaction mqtt sonoff1 toggle
</pre>
"mqtt" is whatever the "Netio string" is defined as.
"toggle" or "2", "on" or "1", "off" or "0", "on {level}" and "state" are allowed.
<br>
<br>
The device <i>name</i> is case-insensitive when matching a device <i>name</i> in the Device list.
The <i>command</i> portion is sent as-is, case-wise.
<br>
<br>
The state of the device can get retrieved by:
<pre>
    reads: get mqtt sonoff1
</pre>
The <i>get</i> command will return the object's state string, depending on the state of the device.
<br>
<br>
Note: This is a "convenience" command, since it actually just reads the state of the Flag or Variable associated with an external device,
or the state of an internal object.
For external devices, if no flag or variable are associated, an empty string is returned.
If the device's state has not yet been reported, the last value of the Flag or Variable will be returned.
<br>
<br>
Also note that this command is essentially the same as the more direct gets:
<pre>
    reads:  get var state <i>var#</i>
</pre>
or
<pre>
    reads:  get flag state <i>flag#</i>
</pre>
or
<pre>
    reads:  get x10 state <i>id#</i>
</pre>
except that no NetIO Custom Returns processing is done.
So the direct object gets are probably better to use than the MQTT versions.
<br>
<br>
Generic MQTT messages can be sent via NetIO using a "netioaction" command in the NetIO application in a similar way as serial commands.
<br>
<br>
Examples:
<pre>
    sends:  netioaction mqtt sub tele/somedevice/state mycb
    sends:  netioaction mqtt unsub tele/somedevice/state mycb
    sends:  netioaction mqtt pub {cmnd/living room/POWER} some payload info
    sends:  netioaction mqtt pub {cmnd/living room/POWER} some payload info retain
</pre>
Note: For NetIO, a topic with spaces must be enclosed by braces {}.
Double-quotes are not allowed due to the way NetIO handles arguments of the netioaction command.
