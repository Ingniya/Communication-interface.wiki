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
SPI에서 송수신하는 신호는 Instruction과 Data로 나뉜다. Instruction은 Slave device 내 Register address를 의미하고 Data는 말그대로 Write 또는 Read 하는 Data를 의미한다.<br />
Intruction signal은 16Bit이고 Data signal은 8Bit로 한 번의 Write or Read 동작 간 주고 받는 Signal은 총 24Bit이다.<br />
<br />

![image](https://user-images.githubusercontent.com/30428052/45091957-f3c2de80-b14e-11e8-88d3-067af7ffc4f5.png) <br />
![image](https://user-images.githubusercontent.com/30428052/45091961-f6253880-b14e-11e8-9afd-647d67e49463.png) <br />
**<<AD9171의 SPI Instruction byte format>>**<br />
Table13을 보면 Instruction signal에서 0~14번 Bit들이 실질적으로 Slave device 내 Register address를 의미하고, 15번 Bit는 Master device가 Write하려는 건지, Read하려는 건지 Signal을 보내는 의도를 의미한다.
15번 Bit가 1이면 Read동작을, 0이면 Write동작을 의미한다.<br />
<br /><br />

![image](https://user-images.githubusercontent.com/30428052/45091966-f7eefc00-b14e-11e8-8c4a-a08bb2013df2.png) <br />
![image](https://user-images.githubusercontent.com/30428052/45091968-fa515600-b14e-11e8-9e93-7e23266f7598.png) <br />
![image](https://user-images.githubusercontent.com/30428052/45091971-fcb3b000-b14e-11e8-9c68-d093da4da519.png) <br />
![image](https://user-images.githubusercontent.com/30428052/45091977-fe7d7380-b14e-11e8-8cae-a442efcf7b69.png) <br />
**<<AD9171의 SPI Interface Timing>>**<br />
Figure22, 23을 보면 Signal을 MSB방식으로 보내는 방법, LSB방식으로 보내는 방법을 확인할 수 있다. 설명을 잘 읽어보면 0x0주소 레지스터의 1, 6번 Bit가 모두 0일 때 MSB방식으로 해야 하고, 모두 1이면 LSB방식으로 해야한다고 나와 있다.<br />
이런 식으로 항상 Chip에 대한 Data sheet를 확인해야 한다.<br /><br />

또한 Write 동작 시 Signal timing도 확인할 수 있다.<br />
원래 SPI Write의 기본 동작은 CS Pin을 Set하면서 Slave에 동작의 시작을 알리고, SCLK Pin은 Clear->Set을 하나의 주기로 하여 한 번에 Data 1 Bit씩 전달하는 역할을 한다. SDIO Pin은 Data bit를 의미한다.<br />
총 시퀀스는 CS Pin Set -> SCLK Pin을 Clear -> SDIO Pin Set or Clear -> SCLK Pin Set -> SCLK Pin Clear -> SDIO Pin Set or Clear -> SCLK Pin Set -> ... -> SCLK Pin Set -> CS Pin Clear이다.<br /><br />

하지만 여기서는 CS Pin이 반전으로 신호를 인식하기 때문에 CS Pin를 Clear해야 동작의 시작, Set해야 동작의 끝을 알린다. 이걸 총 시퀀스로 다시 표현해 보자면, CS Pin Clear -> SCLK Pin을 Clear -> SDIO Pin Set or Clear -> SCLK Pin Set -> SCLK Pin Clear -> SDIO Pin Set or Clear -> SCLK Pin Set -> ... -> SCLK Pin Set -> CS Pin Set 이다.<br /><br />

Read동작은 그림으로 나와있지 않으나, CS Pin을 Clear하고 Slave Device에 15번 Bit가 1인 Instruction signal을 송신한 후, SDIO Pin을 건들지 않아도 SCLK Pin의 순환주기(0->1) 때마다 Slave device가 SDO Pin을 Set or Clear를 하는데 총 8번의 주기를 실행하여 Master device에게 Data를 송신한다.<br />
이를 총 시퀀스로 표현해보자면, CS Pin Clear -> SCLK Pin Clear -> SDIO Pin Set or Clear -> SCLK Pin Set -> SCLK Pin Clear -> SDIO Pin Set or Clear -> SCLK Pin Set -> ... -> SCLK Pin Set(여기까지 Instruction signal) -> SCLK Pin Clear -> SCLK Set -> SCLK Clear -> SCLK Set -> SCLK Clear -> ... -> SCLK Set -> CS Set 이다.<br />

<br />

# 코드 예제
SPI R/W 동작을 코드화한 예제를 확인해보자.<br />
<br />

```c
typedef union {
    struct {
    	volatile unsigned int MOSI:1;
        //Master Out Slave In
        //Slave device(AD9171) 기준 SDIO Pin을 의미.
        volatile unsigned int SCLK:1;
        volatile unsigned int CS:1;
        volatile unsigned int Reserved:29;
    }bits;
    volatile unsigned int reg;
}SpiCtrlOutReg_t;

typedef union {
    struct {
    	volatile unsigned int MISO:1;
        //Master In Slave Out
        //Slave device(AD9171) 기준 SDO Pin을 의미.
        volatile unsigned int Reserved:31;
    }bits
    volatile unsigned int reg;
}SpiCtrlInReg_t;

//MSB방식
void SpiWrite(uint16_t addr, uint8_t data)
{
    uint16_t intructtion;
    register uint32_t index;
    uint32_t trans_bits;
    SpiCtrlOutReg_t *SpiCtrlOutReg;
    
    SpiCtrlOutReg = (SpiCtrlOutReg_t *)(fpga_base+SPI_CTRL_OUT_OFFSET);
    instruction = (0x0<<15) | ((addr&0x7ff)<<0);
    trans_bits = (instruction<<8) | ((data&0xff)<<0);
    
    SpiCtrlOutReg->bits.CS = 0;
    for(index=0; index<24; index++){
    	SpiCtrlOutReg->bits.SCLK = 0;
    	SpiCtrlOutReg->bits.MOSI = trans_bit & (0x1<<index);
        SpiCtrlOutReg->bits.SCLK = 1;
    }
    SpiCtrlOutReg->bits.CS = 1;
}

//MSB방식
uint8_t SpiRead(uint16_t addr)
{
    uint16_t instruction;
    register uint16_t index;
    uint8_t data = 0;
    SpiCtrlOutReg_t *SpiCtrlOutReg;
    SpiCtrlInReg_t *SpiCtrlInReg;
    
    SpiCtrlOutReg = (SpiCtrlOutReg_t *)(fpga_base+SPI_CTRL_OUT_OFFSET);
    SpiCtrlInReg = (SpiCtrlInReg_t *)(fpga_base+SPI_CTRL_IN_OFFSET);
    instruction = (0x1<<15) | ((addr&0x7ff)<<0);
    
    SpiCtrlOutReg->bits.CS = 0;
    for(index=0; index<16; index++){
    	SpiCtrlOutReg->bits.SCLK = 0;
        SpiCtrlOutReg->bits.MOSI = instruction & (0x1<<index);
        SpiCtrlOutReg->bits.SCLK = 1;
    }
    
    for(index=0; index<8; index++){
    	SpiCtrlOutReg->bits.SCLK = 0;
        data = (data<<1) | SpiCtrlInReg->bits.MISO;
        SpiCtrlOutReg->bits.SCLK = 1;
    }
    SpiCtrlOutReg->bits.CS = 1;

    return data;
}

```
