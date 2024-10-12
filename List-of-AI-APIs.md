## Create an instance of a Neosoco object 

<pre><code>
from neopia import *

n = Neosoco()
</code></pre>
## Basic functions
`camera_open(param1)`
+ param1 - komputerga ulangan kemeraning raqami. 1-ta kamera bor paytda qiymat '0', 2-ta bor bo'lsa '0' yoki '1' ni tanlash kerak.

`start_detection()`
+ Continuously checks for faces and returns the number of faces detected.
## Face detection
`FaceDetection()`
+ Yuz tanish bo'yicha hamma funksiyalarga ega python obyektini yaratish
> Misol: Nazorat AI kamerasi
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

## Face mesh detection
`FaceMeshDetection()`
+ Yuz tanish bo' yicha hamma funksiyalarga ega python obyektini yaratish
`start_detection(target_fps=param1)`
+ param1 - komputer protsessor kuchiga qarab kamera orqali ma'lumotlarni o'qish tezligini sozlaydi. Parametr kiritilmasa, 30FPS bo'ladi
> Misol: Nazorat AI camerasi 2
<pre><code>
fd = FaceMeshDetection()
if fd.camera_open(0):
    while True:
        if fd.start_detection() > 0:
            print('Kimdir kirdi!!!')
            n.led_on()
            n.buzzer()
            n.led_off()
</pre></code>

## Pose detection
<pre><code>
pd = PoseDetection()
if pd.camera_open(0):
    while True:
        nose = pd.start_detection()
        print(nose)
</pre></code>

## Object detection
`ObjectDetection()`
+ Buyumlarni tanish bo' yicha hamma funksiyalarga ega python obyektini yaratish
`start_detection (target_fps=param1)`
+ param1 - komputer protsessor kuchiga garab kamera orgali ma'lumotlarni o'qish tezligini sozlaydi. Parametr kiritilmasa, 30 FPS bo'ladi.
> Misol
<pre><code>
od = ObjectDetection()
if od.camera_open(0):
    while True:
        obj = od.start_detection()
        print(obj)


import sys, keyboard
def on_press(key): 
    if key == Keyboard.ESC:
    #   sys.exit()
        return False
    
def on_space():
    print("pressed")
    sys.exit()
keyboard.add_hotkey('space', on_space)
</pre></code>

## Gesture detection
<pre><code>
gd = GestureDetection()
if gd.camera_open(0):
    while True:
        category = gd.start_detection()
        if category == "Open_Palm":
            n.motor_move('forward')  
        elif category == "Closed_Fist":
            n.motor_stop()
        elif category == "Thumb_Up":
            n.motor_move('right')
        elif category == "Thumb_Down":
            n.motor_move('left')
        elif category == "Pointing_Up":
            n.motor_move('backward')
</pre></code>
>If your hand are being detected very slow consider lowering FPS
<pre><code>
from neopia import *
import time

n = Neosoco()
gd = GestureDetection()

target_fps = 15
prev_time = 0

if gd.camera_open(0):
    while True:
        current_time = time.time()
        if (current_time - prev_time) > 1.0/target_fps:
            gd.start_detection()
            
            prev_time = current_time
</pre></code>

## QR code detection
>If your camera is able to find QR code but not decode it, you might want to check if your camera image is flipped
<pre><code>
qr = QRDetection()
if qr.camera_open(1):
    while True:
        decode_data = qr.start_detection()
        if decode_data:
            print(decode_data)
            n.led_on()
            n.buzzer()
            n.led_off()
</pre></code>


## Voice TTS / STT
`Voice.tts(param1)`
+ param1: AI dan gapirib berish xohlaydigan gaplar

`Voice.stt(language=param1)`
+ param1: Al tushunib oladigan tilini sozlash: inglizcha uchun "en-US", Ruscha uchun "ru-RU". Hech sozlanmasa, o'zbek tili bo'ladi. 
> Misol: Ovoz orqali LEDni boshqarish
<pre><code>
result = False
while not result:
    try:    
        Voice.tts("I'm hearing. Please speak in 3 secconds.")
        print("Eshityapman. 3 soniya ichida gapirib bering.")
        result = Voice.stt()
        print(result)
        if result == "Chiroqni yoq":
            n.led_on()
            wait(3000)
        elif result == "Chiroqni o'chir":
            n.led_off()
            wait(3000)
    except:
        result = False
</pre></code>