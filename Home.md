# 피에조 부저 + 라즈베리파이를 활용한 피아노 만들기

목표: 흑건과 백건을 모두 구현한 피아노를 만드는 것.

아두이노가 아닌 라즈베리파이를 활용한 이유는
아두이노 디지털 핀의 갯수가 부족하여
한 옥타브 내의 음계를 모두 설정할 수 없기 때문에 라즈베리파이를 채택.
 

## 핀마다 해당 부저와 음 설정해주기 
GPIO핀 활용
27, 28번은 GPIO 0,1번 핀
-> 특수 기능으로 사용되니 가급적 사용하지 않는 것이 좋음.

```
import RPi.GPIO as GPIO
import time
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BCM)

buzzer = 37 // 부저 핀 설정

do = 36
dosharp = 35
re = 33
resharp = 32
mi = 31

fa = 29
fasharp = 26
sol = 24
solsharp = 23
ra = 22
rasharp = 21
si = 19
do2 = 18
```


## 음계 설정
(도, 도#, 레, 레#, 미, 파, 파#, 솔, 솔#, 라, 라#, 시, 도)

`scale = [262, 277, 294, 311, 330, 349, 370, 392, 415, 440, 466, 494, 523, 1]`

### GPIO 핀 설정

```GPIO.setup(do, GPIO.IN)
GPIO.setup(dosharp, GPIO.IN)
GPIO.setup(re, GPIO.IN)
GPIO.setup(resharp, GPIO.IN)
GPIO.setup(mi, GPIO.IN)

GPIO.setup(fa, GPIO.IN)
GPIO.setup(fasharp, GPIO.IN)
GPIO.setup(sol, GPIO.IN)
GPIO.setup(solsharp, GPIO.IN)
GPIO.setup(ra, GPIO.IN)
GPIO.setup(rasharp, GPIO.IN)
GPIO.setup(si, GPIO.IN)
GPIO.setup(do2, GPIO.IN)

p = GPIO.PWM(buzzer, 600) // PWM으로 부저 제어

p.start(10)
```


## try문을 활용하여 버튼 입력을 받았을 때, 해당 버튼에 맞는 소리를 내도록 설정.

### scale문은 0번부터 카운트됨.

```
try:
while True:


if GPIO.input(do) == GPIO.HIGH :
p.ChangeFrequency(scale[0])

elif GPIO.input(dosharp) == GPIO.HIGH :
p.ChangeFrequency(scale[1])

elif GPIO.input(re) == GPIO.HIGH :
p.ChangeFrequency(scale[2])

elif GPIO.input(resharp) == GPIO.HIGH :
p.ChangeFrequency(scale[3])

elif GPIO.input(mi) == GPIO.HIGH :
p.ChangeFrequency(scale[4])

elif GPIO.input(fa) == GPIO.HIGH :
p.ChangeFrequency(scale[5])

elif GPIO.input(fasharp) == GPIO.HIGH :
p.ChangeFrequency(scale[6])

elif GPIO.input(sol) == GPIO.HIGH :
p.ChangeFrequency(scale[7])

elif GPIO.input(solsharp) == GPIO.HIGH :
p.ChangeFrequency(scale[8])

elif GPIO.input(ra) == GPIO.HIGH :
p.ChangeFrequency(scale[9])

elif GPIO.input(rasharp) == GPIO.HIGH :
p.ChangeFrequency(scale[10])

elif GPIO.input(si) == GPIO.HIGH :
p.ChangeFrequency(scale[11])

elif GPIO.input(do2) == GPIO.HIGH :
p.ChangeFrequency(scale[12])
```

### 입력이 없는 경우 소리를 내지 않음.
```
else : 
p.ChangeFrequency(scale[13])


finally:
p.stop()
GPIO.cleanup()
```

