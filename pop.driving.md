Class that moves by driving the motor of AIoT AutoCar III G

------------------
## Class DrivingBase
> Inherited Pop.DrivingBase DrivingBase class.

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Driving(dev='can0',bitrate=500000)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`forward(throttle=None,cm=None)` : Method to move AutoCar forward  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`throttle` : moving speed, 0 ~ 100  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cm` : moving distance, Unit is cm, distance is unlimited if nothing is passed
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`backward(throttle=None,cm=None)` : Method to move AutoCar backward  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`throttle` : moving speed, 0 ~ 100  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cm` : moving distance, Unit is cm, distance is unlimited if nothing is passed
<br/>

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`steering` : Steering left or right in forward or reverse situations, -1.0 ~ 1.0   
<br/>

* **Example**
~~~python
from pop.driving import Driving
import time 

drv = Driving()
drv.forward(10)
time.sleep(2)
drv.backward(40)
time.sleep(2)
drv.stop()

~~~