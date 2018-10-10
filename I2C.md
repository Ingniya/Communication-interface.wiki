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

## struct i2c_rdwr_ioctl_data 
```c
#include <linux/i2c-dev.h>

struct i2c_rdwr_ioctl_data {
    struct i2c_msg *msgs;
    __u32 nmsgs;
};
```
### 설명
ioctl()함수를 통해 Driver로 전달한 mesg들을 지정한다.<br />

### 멤버
**msgs**<br />
mesg들의 집합을 가리키는 포인터<br />

**nmsgs**<br />
전달할 mesg들의 개수<br />

<br />

## ioctl flag
```c
#include <linux/i2c-dev.h>

#define I2C_RETRIES	0x0701
#define I2C_TIMEOUT	0x0702

#define I2C_SLAVE	0x0703
#define I2C_SLAVE_FORCE	0x0706

#define I2C_TENBIT	0x0704

#define I2C_FUNCS	0x0705

#define I2C_RDWR	0x0707

#define I2C_PEC		0x0708
#define I2C_SMBUS	0x0720
```
### 설명
ioctl()함수로 I2C Driver를 사용할 때 사용해야 하는 Flag.<br />

**I2C_RETRIES**<br />
명령의 첫 시도가 실패했을 때, 재시도할 횟수 지정<br />

**I2C_TIMEOUT**<br />
timeout값을 10ms단위로 설정<br />

**I2C_SLAVE, I2C_SLAVE_FORCE**<br />
Slave address 지정.<br />

**I2C_TENBIT**<br />
ioctl()의 argp값을 0으로 지정했을 때, 통신할 Slave address bit는 7bit. 0이 아닌 값으로 지정했을 때는 10bit<br />

**I2C_FUNCS**<br />
argp로 지정한 포인터로 The adapter functionality mask를 얻어온다.<br />

**I2C_RDWR**<br />
Register값을 Read or Write한다.<br />

**I2C_PEC**<br />
argp를 0이 아닌 값으로 지정하면, SMBus로 PEC을 사용할 수 있도록 활성화.<br />

**I2C_SMBUS**<br />
Read or Write를 smbus를 이용하여 한다.<br />

<br />

### argp
```c
#include <sys/ioctl.h>

int ioctl(int fd, int request, ...);
```
　3번째 인수는 argp(argument pointer)로 생략 가능하지만, I2C Driver를 사용할 땐 생략하면 안된다.<br />
　i2c driver의 argp는 flag가 I2C_FUNCS, I2C_RDWR, I2C_SMBUS가 아닌 경우엔 unsigned long형 변수를 지정해야 한다. flag가 I2C_FUNCS일 땐 argp를 unsinged long형 pointer로 지정해야하고, I2C_RDWR일 땐 struct i2c_rdwr_ioctl_data형 Pointer로 지정해야 하며, I2C_SMBUS일 땐 struct i2c_smbus_ioctl_data형 Pointer를 지정해야 한다.<br />
 
<br />

<br />
 
# 사용법
## Read
```c
#include <sys/ioctl.h>
#include <linux/i2c.h>
#include <linux/i2c-dev.h>
#include <stdio.h>
#include <fcntl.h>
#include <stdint.h>

#define I2C_ADDRESS_SLAVE 0x68
#define i2c_dev "/dev/i2c-0"

bool read_from_slave(uint16_t addr, uint8_t *data)
{
    int fd;
    struct i2c_rdwr_ioctl_data ioctl_data;
    struct i2c_msg msg[2];
    uint8_t inter_data[2];
    int result;
    bool ret;
    
    fd = open(i2c_dev, O_RDWR);
    if(fd < 0){
        perror("<<ERROR>> FAILED to open I2C\n");
        return false;
    }
    
    inter_data[0] = (addr>>8) & 0xff;
    inter_data[1] = addr & 0xff;
    
    msg[0].addr = I2C_ADDRESS_SLAVE;
    msg[0].flags = 0;
    msg[0].len = 2;
    msg[0].buf = inter_data;
    
    msg[1].addr = I2C_ADDRESS_SLAVE;
    msg[1].flags = i2C_M_RD;
    msg[1].len = 1;
    msg[1].buf = &(inter_data[0]);
    
    ioctl_data.msgs = msg;
    ioctl_data.nmsgs = 2;
    
    result = ioctl(fd, I2C_RDWR, &ioctl_data);
    if(result >= 0){
        *data = inter_data[0];
        ret = true;
    }
    else {
        fprintf(stderr, "<<ERRNO>> Mesg: %s\n", strerror(errno));
        perror("<<ERROR>> FAILED to do I2C IOCTL\n");
        ret = false;
    }

    close(fd);

    return ret;
}
```

## Write
```c
#include <stdio.h>
#include <fcntl.h>
#include <stdint.h>
#include <sys/ioctl.h>
#include <linux/i2c.h>
#include <linux/i2c-dev.h>

#define i2c_dev "/dev/i2c-0"
#define I2C_ADDRESS_SLAVE 0x68

bool write_to_slave(uint16_t addr, uint8_t data)
{
    int fd;
    int result;
    bool ret;
    uint8_t inter_data[3];
    struct i2c_msg msg;
    struct i2c_rdwr_ioctl_data ioctl_data;
    
    fd = open(i2c_dev, O_RDWR);
    if(fd < 0){
        perror("<<ERROR>> FAILED to open I2C\n");
        return false;
    }
    
    inter_data[0] = (addr>>8) & 0xff;
    inter_data[1] = addr & 0xff;
    inter_data[2] = data;
    
    msg.addr = I2C_ADDRESS_SLAVE;
    msg.flags = 0;
    msg.len = 3;
    msg.buf = inter_data;
    
    ioctl_data.msgs = &msg;
    ioctl_data.nmsgs = 1;
    
    result = ioctl(fd, I2C_RDWR, &ioctl_data);
    if(result >= 0){
        ret = true;
    }
    else {
        fprintf(stderr, "<<ERRNO>> Mesg: %s\n", strerror(errno));
        perror("<<ERROR>> FAILED to do I2C IOCTL\n");
        ret = false;
    }
    
    closd(fd);

    return ret;
}
```