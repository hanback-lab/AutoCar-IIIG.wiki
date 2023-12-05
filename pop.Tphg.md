Among the optional sensors of AIoT Auto Car III G, the class that can obtain Tphg(Temperature,Pressure,Humidity,Gas) sensor information

------------------
## Class Tphg


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Tphg(dev='can0',bitrate=500000)` : Tphg object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`read()` : return Tphg sensor value. temperature,pressure,humidity,gas in order 
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`callback(func,repeat=1,param=None)` : set callback  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`func` : Function to use when calling Callback.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`repeat` : Can broadcast interval. repeat * 100ms <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`param` : Parameters passed to the Callback function , Default None.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : stop callback and can broadcast.  
<br/>

* **Example**
~~~python
from pop.Tphg import Tphg
tphg = Tphg()
print(tphg.read())

~~~