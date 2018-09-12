# 개념
　Inter Integrated Circuit의 약자로 MCU와 저속 주변장치 사이의 통신에 사용된다. Philips사에서 개발한 규격이며 두 개의 선을 사용하기 때문에 TWI(Tow Wire Interface)라고도 불린다. Wire는 SCL(Serial CLock)과 SDA(Serial DatA)로 구성되어 있으며, 양방향 통신이 가능하다. 동작은 여타 통신규격처럼 Master-Slave로 동작한다.<br />
 
　속도는 다른 통신 Interface들에 비해 현저히 느리지만 간단한 HW 구성과 대화형 Protocol을 만들 수 있고 하나의 버스에 많은 수의 Device들을 연결할 수 있다는 것이 큰 장점이다.<br />
 
<br />

# 구현
　보통은 직접 코드로 프로토콜을 코딩할 수 있지만 Linux에서는 I2C Subsystem, 즉 Library를 제공하기 때문에 이에 대해 알아보도록 하자.<br />

**<<주의사항!! 커널에 I2C 드라이버가 설치되어 있지 않다면 사용할 수 없다.>>**<br />

<br />

# 구조체
## struct i2c_msg
```c
#include <linux/i2c.h>

struct i2c_msg{
    __u16 addr;
    __u16 flags;
    __u16 len;
    __u8 *buf;
};
```
### 설명
I2C 드라이버를 통하여 수행할 동작을 정의할 구조체이다.

### 멤버
**addr**<br />
Slave address<br />

**flags**<br />
> 1번과 2번을 제외한 Flag들은 Slave 또는 I2C Driver가 Master에게 보내는 Mesg flag임. 그리고 i2c_check_functionality()함수를 통해서만 전달한다.<br />

　1. 0
Write data from Master to Slave<br />

　2. I2C_M_RD
Read data from Slave to Master<br />

　3. I2C_M_TEN
This is a ten bit chip address<br />

　4. I2C_M_STOP
If I2C_FUNC_PROTOCOL_MANGLING<br />

　5. I2C_M_NOSTART
If I2C_FUNC_NOSTART<br />

　6. I2C_M_REV_DIR_ADDR
If I2C_FUNC_PROTOCOL_MANGLING<br />

　7. I2C_M_IGNORE_MASK
If I2C_FUNC_PROTOCOL_MANGLING<br />

　8. I2C_M_NO_RD_ACK
If I2C_FUNC_PROTOCOL_MANGLING<br />

　9. I2C_M_RECV_LEN
Length will be first received byte<br />

**len**<br />
인자"buf"를 통해서 Slave에 전달하거나 Slave로부터 받아올 Mesg 개수<br />

**buf**<br />
Slave에게 보낼 데이터를 가리키거나 Slave에서 보내어온 데이터를 가리킨다.<br />

<br />



<br />
 
# 사용법