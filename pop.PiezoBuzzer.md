PiezoBuzzer  

------------------
## Class PiezoBuzzer


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`PiezoBuzzer(dev='can0',bitrate=500000)` : PiezoBuzzer object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`tone(scale,pitch,duration=0)` : Run piezobuzzer.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scale` : Octaves, expressed in increments of 1 to 8. The commonly expressed degree is a 4-octave degree.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pitch` : The musical scale, ‘Do Re Mi Fa So La Si’ is expressed in numbers and expressed as numbers from 1 to 12, and the scale including # is also output. For example, if you want to express '#do', enter 2, and 8 for 'sol'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`duration` : Duration for output.  
<br/>


* **Example**
~~~python
from pop.PiezoBuzzer import PiezoBuzzer  

piezo = PiezoBuzzer()

piezo.tone(4,4,1)
~~~

