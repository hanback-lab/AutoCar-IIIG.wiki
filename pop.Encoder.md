Classes that can obtain Encoder information of AIoT Auto Car III G 

------------------
## Class Encoder


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Encoder(dev='can0',bitrate=500000)` : Battery object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`callback(func,repeat=1,param=None)` : set callback function 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`func` : Function to use when calling Callback.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`repeat` : Can broadcast interval. repeat * 100ms      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`param` : Parameters passed to the Callback function , Default None.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : unset callback  
<br/>

* **Example**
~~~python
from pop.driving import Driving
from pop.Encoder import Encoder
import time 

def enc_cb(enc_data):
   print(enc_data)

car = Driving()
enc = Encoder() 
enc.callback(enc_cb)

car.forward(20)
for i in range(10):
   time.sleep(1)

car.stop()
enc.stop()
~~~

