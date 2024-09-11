## Create an instance of a Neosoco object 

<pre><code>
# Create an instance of a Neosoco object
from neopia import *

n = Neosoco()
</code></pre>

## Face detection
<pre><code>
fd = FaceDetection()
if fd.camera_open(0):
    while True:
        if fd.start_detection() > 0:
            print('Kimdir kirdi!!!')
            n.led_on()
            n.buzzer()
            n.led_off()
</pre></code>


