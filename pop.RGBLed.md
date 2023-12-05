Among the optional sensors of AIoT Auto Car III G, the class that can obtain RGBLED information

------------------
## Class RGBLed


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`RGBLed(dev='can0',bitrate=500000)` : Led object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`HEXtoRGB(color)` : Convert HEX value to RGB array and return.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`color` : Color information in hex code.

&nbsp;&nbsp;&nbsp;&nbsp;`on(led_id,color)` : Turn on led.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`led_id` : Led number to turn on. range 0 ~ 3.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`color` : Color information in RGB array or HEX code.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`off(led_id)` : Turn off led.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`led_id` : Led number to turn on. range 0 ~ 3.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`allOn(color)` : Turn on all led with the same color.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`color` : Color information in RGB array or HEX code.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`allOff()` : Turn off all led.  
<br/>


* **Example**
~~~python
from pop.RGBLed import RGBLed
import time 

led = RGBLed()


~~~

