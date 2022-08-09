# General
## Create an instance of a Neosoco object 

<pre><code>
# Create an instance of a Neosoco object
from neobot import *

n =  Neosoco()
</code></pre>

##  Get a value of input port 
`get_value('in1')`

+ param1 - port: 'in1' ~ 'in3', 'remo', 'bat'

> example
<pre><code>
# Turn on LED when the distance is under 10cm
while True:
  if n.get_value('in1') < 10:
    n.led_on('out1','100')
  else:
    n.led_on('out1', '0')
</code></pre>

##  Set a value to output port 
`set_value('out1', 255)`

+ param1 - port: 'out1' ~ 'out3', 'all'
+ param2 - value to set: 0 ~ 255

> example
<pre><code>
# Turn on LED with 100% brightness during 1s
n.led_on("out1",255)
wait(1000)
</code></pre>

# LED
##  Turn on LED with 100% brightness during 1s
`led_on('out1', '100')`

+ param1 - port: 'out1' ~ 'out3', 'all'
+ param2 - percentage of brightness: '0', '10' ~ '100'

> example
<pre><code>
# Turn on LED with 100% brightness during 1s
n.led_on("out1",'100')
wait(1000)
</code></pre>

