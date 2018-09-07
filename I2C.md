# 개념
　Inter Integrated Circuit의 약자로 MCU와 저속 주변장치 사이의 통신에 사용된다. Philips사에서 개발한 규격이며 두 개의 선을 사용하기 때문에 TWI(Tow Wire Interface)라고도 불린다. Wire는 SCL(Serial CLock)과 SDA(Serial DatA)로 구성되어 있으며, 양방향 통신이 가능하다. 동작은 여타 통신규격처럼 Master-Slave로 동작한다.<br />
 
　속도는 다른 통신 Interface들에 비해 현저히 느리지만 간단한 HW 구성과 대화형 Protocol을 만들 수 있고 하나의 버스에 많은 수의 Device들을 연결할 수 있다는 것이 큰 장점이다.<br />
 
<br />

# 구현
　보통은 직접 코드로 프로토콜을 코딩할 수 있지만 Linux에서는 I2C Subsystem, 즉 Library를 제공하기 때문에 이에 대해 알아보도록 하자.<br />

<br />
 
# 사용법