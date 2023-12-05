------------------
## Class DrivingBase


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`DrivingBase(dev='can0',bitrate=500000)` : Class for moving Wheel driving body based on CAN communication.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`move(throttle=None, cm=None)` : CAN communication based motion command.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`throttle` : speed of motion of an object  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cm` : Distance designation movement, unit is cm
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : stop object movement    
<br/>

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`throttle` :   
<br/>

* **Example**
~~~python
from pop.driving_base import DrivingBase

~~~