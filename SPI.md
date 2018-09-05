# 정의
> 참고: www.mcublog.co.kr

Motorola사에서 처음 고안한 통신 방식임.<br />
MCU와 주변 장치들 간의 Serial통신을 위한 규약이고 통신을 하는 Device들을 하나의 Master device와 여러 개의 Slave device로 구분한다.<br />
보통은 Master deivce는 MCU이고 Slave device는 주변장치이다.

<br />

# 장점
 - 완전한 전이중(Full duplex) 통신: 양방향
 - 전송되는 Bit에 대한 완전한 프로토콜 유연성: 최대 16Bit
 - 전송기가 따로 필요하지 않음.
 - 매우 단순한 HW Interface 처리
 - IC Package에 4개의 핀만 사용

<br />

# 단점
 - HW Slave에 대한 인식이 없음.
 - Slave에 의한 HW 흐름 제어가 없음.
 - 오류 검사 프로토콜이 정의되어 있지 않음.
 - 노이즈 스파이크에 영향을 받는 경향이 있음.
 - RS-232, CAN 버스보다 비교적 짧은 거리에서 동작.
   -> 고로 Chip간 통신에서 주로 사용
 - 하나의 Master만 지원

<br />

# 4개의 핀
**SCLK**(SCK, CLK): Serial Clock<br />
단순한 동기화 신호핀.

**MOSI**(SDI, DI, SI): Master Output Slave Input<br />
Master -> Slave 방향의 Data 신호판.

**MISO**(SDO, DO, SO): Master Input Slave Output<br />
Slave -> Master 방향의 Data 신호핀.

**SS**(nCS, CS, nSS, STE, CE): Slave Select, Chip Enable<br />
Master장치가 여러 개의 Slave 중 하나를 지정하기 위한 신호핀.

<br />

# 3-Wire, 4-Wire?
3-Wire는 Slave가 SS핀을 GND에 연결하여 항상 데이터를 수신할 준비를 하는 경우를 뜻하고, 4-Wire는 Slave가 SS핀이 Master로부터 신호를 받았을 때만 데이터를 수신할 준비를 하는 경우를 뜻한다.

<br />

# 전송방식 예제
![image](https://user-images.githubusercontent.com/30428052/45091957-f3c2de80-b14e-11e8-88d3-067af7ffc4f5.png) <br />
![image](https://user-images.githubusercontent.com/30428052/45091961-f6253880-b14e-11e8-9afd-647d67e49463.png) <br />
**<<AD9171의 SPI Instruction byte format>>**
<br /><br />

![image](https://user-images.githubusercontent.com/30428052/45091966-f7eefc00-b14e-11e8-8c4a-a08bb2013df2.png) <br />
![image](https://user-images.githubusercontent.com/30428052/45091968-fa515600-b14e-11e8-9e93-7e23266f7598.png) <br />
![image](https://user-images.githubusercontent.com/30428052/45091971-fcb3b000-b14e-11e8-9c68-d093da4da519.png) <br />
![image](https://user-images.githubusercontent.com/30428052/45091977-fe7d7380-b14e-11e8-8cae-a442efcf7b69.png) <br />
**<<AD9171의 SPI Interface Timing>>**
<br />


