Led  

------------------
## Class Led


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Led(dev='can0',bitrate=500000)` : Led object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`onoff(front,rear)` : Turn on led.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`front` : Control the LED on the front of AutoVi, if it is '1', it is on and if it is '0', it is off. 
<br/>

* **Example**
~~~python
from pop.Led import Led
import time 

led = Led()

led.onoff(front=1,rear=0)
time.sleep(2)
led.onoff(front=0,rear=1)
time.sleep(2)
led.onoff(front=0,rear=0)

~~~

