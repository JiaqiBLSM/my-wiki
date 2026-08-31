# 1. I2C

## 1.1. I2C 简介

![20250604153705](https://raw.githubusercontent.com/JiaqiBLSM/gallery-for-md/main/communication_bus20250604153705.png)

- I2C 和异步串口一样，只需要两根信号线，但这两根线可以**支持多达 1008 个从设备（peripheral devices）**。同时，不同于 SPI，I2C 支持**多主控（multi-controller）与总线上的所有从设备通信**（尽管主控设备之间不能互相通信，且必须轮流使用总线）。

- 数据传输速率介于异步串口和 SPI 之间；大多数 I2C 设备可以在 100kHz 或 400kHz 的速率下通信。

- I2C 通信中也存在一些开销：**每发送 8 位数据，都需要额外发送 1 位元数据（即 ACK/NACK 位）**

### 1.1.1. I2C 硬件

每条 I2C 总线由两根信号线组成：**SDA（Serial Data，串行数据）** 和 **SCL（Serial Clock，串行时钟）** 。其中，SDA 是传输数据的信号线，SCL 是传输时钟的信号线。**时钟信号始终由当前的主设备生成**。有些从设备在需要时会将时钟线拉低，来延迟主设备发送更多数据（或争取时间来准备数据）。这种机制被称为 **“时钟延展（clock stretching）”**，将在协议部分详细介绍。

**I2C 的驱动方式是“开漏”（open drain）**，设备可以将信号线拉低，但**不能主动将其拉高**。因此，I2C 不存在总线争用的风险（例如一个设备试图将信号线拉高，而另一个同时将其拉低）。当设备释放总线时，为了让信号线在没有设备拉低时恢复为高电平，**每条信号线上都需要一个上拉电阻（通常为 4.7kΩ）**。

```txt
         VCC
          |
         RP (上拉电阻)
          |
          +----> Output
          |
        MOSFET 
          |
         GND
当MOSFET导通时，输出被拉低；断开时，输出由上拉电阻拉高。
```

### 1.1.2. I2C 协议

**I2C 消息由两种帧组成：**

- **地址帧（Address Frame）**：主控器指明要与哪个外设通信。
- **数据帧（Data Frame）**：一个或多个 8 位数据的读/写操作，方向取决于 R/W 位的设置。

![20250610222524](https://raw.githubusercontent.com/JiaqiBLSM/gallery-for-md/main/communication_bus20250610222524.png)

**起始条件（Start Condition）**

**保持 SCL 为高电平，然后将 SDA 从高拉低**
如果有两个主控器同时想控制总线，那么**哪个先将 SDA 拉低，哪个就获得总线控制权**。

**地址帧（Address Frame）**

通信开始时，地址帧总是先发送。
对于 **7 位地址模式**，地址**从高位（MSB）到低位**依次发送，**最后跟一个 读/写（R/W）位**：

- 读：1
- 写：0

帧的**第 9 位是 ACK/NACK 位**。

- 前 8 位发送完后，接收方获得 SDA 控制权。
- 若接收设备未在第 9 个时钟周期前将 SDA 拉低，说明它未能接收或无法识别该帧。

**数据帧（Data Frames）**

地址帧之后便开始数据帧传输：

- 主控器持续提供时钟信号。
- 数据的发送方（主控器或外设）依据 R/W 位来确定。

**停止条件（Stop Condition）**

通信结束时，主控器会发出停止信号：

- SCL 为高电平时，SDA 从低电平变为高电平。

## 1.2. I2C总线框架简介

**Linux内核将 I2C 驱动分为三部分：**

- **I2C 核心**
  - 提供总线驱动和设备驱动的注册、注销方法
  - I2C 通信方法（即Algorithm）
  - 探测设备、检测设备地址的上层代码

- **I2C 总线驱动**：SoC 的 I2C 控制器驱动（I2C 适配器驱动）。
  - I2C 适配器的实现（SoC 中内置 I2C 控制器的软件抽象，可以理解为他所代表的是一个 I2C 主机）
  - 包含 I2C 适配器数据结构 ```i2c_adapter```、I2C 适配器的 Algorithm数据结构 ```i2c_algorithm``` 和控制 I2C 适配器产生通信信号的函数。
  - 由 I2C 总线驱动的代码，可以控制 I2C 适配器以主控方式产生开始位、停止位、读写周期，以及以从设备方式被读写、产生 ACK 等。

- **I2C 设备驱动**
  - I2C 设备的实现：设备注册和驱动注册
  - 主要包含数据结构: ```i2c_driver``` 和 ```i2c_client```

![20250621145826](https://raw.githubusercontent.com/JiaqiBLSM/gallery-for-md/main/communication_bus20250621145826.png)

### 1.2.1. I2C 总线驱动

将 SoC 的 I2C 适配器抽象成一个 ```i2c_adapter``` 结构体，定义在 ```include/linux/i2c.h``` 中：

```C
struct i2c_adapter {
 struct module *owner;
 unsigned int class;    /* classes to allow probing for */
 const struct i2c_algorithm *algo; /* the algorithm to access the bus */
 void *algo_data;

 /* data fields that are valid for all devices */
 const struct i2c_lock_operations *lock_ops;
 struct rt_mutex bus_lock;
 struct rt_mutex mux_lock;

 int timeout;   /* in jiffies */
 int retries;
 struct device dev;  /* the adapter device */
 unsigned long locked_flags; /* owned by the I2C core */
#define I2C_ALF_IS_SUSPENDED  0
#define I2C_ALF_SUSPEND_REPORTED 1

 int nr;
 char name[48];
 struct completion dev_released;

 struct mutex userspace_clients_lock;
 struct list_head userspace_clients;

 struct i2c_bus_recovery_info *bus_recovery_info;
 const struct i2c_adapter_quirks *quirks;

 struct irq_domain *host_notify_domain;
 struct regulator *bus_regulator;
};
```

```const struct i2c_algorithm *algo;``` 对外提供读写 API 函数，设备驱动程序可以使用这些 API 函数来完成读写操作。```i2c_algorithm```结构体定义在 ```include/linux/i2c.h``` 文件中：

```C
struct i2c_algorithm {
 /*
  * If an adapter algorithm can't do I2C-level access, set master_xfer
  * to NULL. If an adapter algorithm can do SMBus access, set
  * smbus_xfer. If set to NULL, the SMBus protocol is simulated
  * using common I2C messages.
  *
  * master_xfer should return the number of messages successfully
  * processed, or a negative value on error
  */
 int (*master_xfer)(struct i2c_adapter *adap, struct i2c_msg *msgs,
      int num);
 int (*master_xfer_atomic)(struct i2c_adapter *adap,
       struct i2c_msg *msgs, int num);
 int (*smbus_xfer)(struct i2c_adapter *adap, u16 addr,
     unsigned short flags, char read_write,
     u8 command, int size, union i2c_smbus_data *data);
 int (*smbus_xfer_atomic)(struct i2c_adapter *adap, u16 addr,
     unsigned short flags, char read_write,
     u8 command, int size, union i2c_smbus_data *data);

 /* To determine what the adapter supports */
 u32 (*functionality)(struct i2c_adapter *adap);

#if IS_ENABLED(CONFIG_I2C_SLAVE)
 int (*reg_slave)(struct i2c_client *client);
 int (*unreg_slave)(struct i2c_client *client);
#endif
};
```

- ```master_xfer()``` I2C 适配器的传输函数，通过改函数完成与 I2C 设备之
间的通信。以 ```i2c_msg```为单位。i2c_msg 结构体定义于 ```include/uapi/linux/i2c.h```（在uapi目录下，用户空间的应用也可能使用这个结构体）中，其中的成员表明了 I2C 的传输地址、方向、缓冲区、缓冲区长度等信息。

```C
struct i2c_msg {
    __u16 addr;
    __u16 flags;
    #define I2C_M_RD  0x0001 /* guaranteed to be 0x0001! */
    #define I2C_M_TEN  0x0010 /* use only if I2C_FUNC_10BIT_ADDR */
    #define I2C_M_DMA_SAFE  0x0200 /* use only in kernel space */
    #define I2C_M_RECV_LEN  0x0400 /* use only if I2C_FUNC_SMBUS_READ_BLOCK_DATA */
    #define I2C_M_NO_RD_ACK  0x0800 /* use only if I2C_FUNC_PROTOCOL_MANGLING */
    #define I2C_M_IGNORE_NAK 0x1000 /* use only if I2C_FUNC_PROTOCOL_MANGLING */
    #define I2C_M_REV_DIR_ADDR 0x2000 /* use only if I2C_FUNC_PROTOCOL_MANGLING */
    #define I2C_M_NOSTART  0x4000 /* use only if I2C_FUNC_NOSTART */
    #define I2C_M_STOP  0x8000 /* use only if I2C_FUNC_PROTOCOL_MANGLING */
    __u16 len;
    __u8 *buf;
};
```

在 I2C 核心（```drivers/i2c/i2c-core-base.c```）中，有

```C
i2c_add_adapter(struct i2c_adapter *adapter)
i2c_del_adapter(struct i2c_adapter *adap)
```

来增加/删除 ```i2c_adapter```

### 1.2.2. I2C 设备驱动

I2C 设备驱动重点关注两个数据结构： ```i2c_client``` 和 ```i2c_driver```。 ```i2c_client``` 用于描述 I2C 总线下的设备，```i2c_driver``` 则用于描述 I2C 总线下的设备驱动。

结构体 ```i2c_client``` 定义在 ```include/linux/i2c.h```，对应于真实的物理设备，每个 I2C 设备都需要一个 ```i2c_client``` 来描述：

```C
struct i2c_client {
    unsigned short flags;  /* div., see below  */
    #define I2C_CLIENT_PEC  0x04 /* Use Packet Error Checking */
    #define I2C_CLIENT_TEN  0x10 /* we have a ten bit chip address */
     /* Must equal I2C_M_TEN below */
    #define I2C_CLIENT_SLAVE 0x20 /* we are the slave */
    #define I2C_CLIENT_HOST_NOTIFY 0x40 /* We want to use I2C host notify */
    #define I2C_CLIENT_WAKE  0x80 /* for board_info; true iff can wake */
    #define I2C_CLIENT_SCCB  0x9000 /* Use Omnivision SCCB protocol */
     /* Must match I2C_M_STOP|IGNORE_NAK */

    unsigned short addr;  /* chip address - NOTE: 7bit */
     /* addresses are stored in the */
     /* _LOWER_ 7 bits  */
    char name[I2C_NAME_SIZE];
    struct i2c_adapter *adapter; /* the adapter we sit on */
    struct device dev;  /* the device structure  */
    int init_irq;   /* irq set at initialization */
    int irq;   /* irq issued by device  */
    struct list_head detected;
    #if IS_ENABLED(CONFIG_I2C_SLAVE)
        i2c_slave_cb_t slave_cb; /* callback for slave mode */
    #endif
    void *devres_group_id;  /* ID of probe devres group */
};
```

结构体 ```i2c_driver``` 定义在 ```include/linux/i2c.h```，对应于一套驱动方法，如 ```probe()``` 等。

```C
struct i2c_driver {
 unsigned int class;

 /* Standard driver model interfaces */
 int (*probe)(struct i2c_client *client, const struct i2c_device_id *id);
 void (*remove)(struct i2c_client *client);

 /* New driver model interface to aid the seamless removal of the
  * current probe()'s, more commonly unused than used second parameter.
  */
 int (*probe_new)(struct i2c_client *client);

 /* driver model interfaces that don't relate to enumeration  */
 void (*shutdown)(struct i2c_client *client);

 /* Alert callback, for example for the SMBus alert protocol.
  * The format and meaning of the data value depends on the protocol.
  * For the SMBus alert protocol, there is a single bit of data passed
  * as the alert response's low bit ("event flag").
  * For the SMBus Host Notify protocol, the data corresponds to the
  * 16-bit payload data reported by the slave device acting as master.
  */
 void (*alert)(struct i2c_client *client, enum i2c_alert_protocol protocol,
        unsigned int data);

 /* a ioctl like command that can be used to perform specific functions
  * with the device.
  */
 int (*command)(struct i2c_client *client, unsigned int cmd, void *arg);

 struct device_driver driver;
 const struct i2c_device_id *id_table;

 /* Device detection callback for automatic device creation */
 int (*detect)(struct i2c_client *client, struct i2c_board_info *info);
 const unsigned short *address_list;
 struct list_head clients;

 u32 flags;
};
```

在 I2C 核心（```drivers/i2c/i2c-core-base.c```）中，有：

```C
int i2c_register_driver(struct module *owner, struct i2c_driver *driver)
void i2c_del_driver(struct i2c_driver *driver)

在 include/linux/i2c.h 中
#define i2c_add_driver(driver) \
 i2c_register_driver(THIS_MODULE, driver)
```

I2C 对应总线结构体变量为```i2c_bus_type```，定义在 ```drivers/i2c/i2c-core-base.c``` 中：

```C
struct bus_type i2c_bus_type = {
 .name  = "i2c",
 .match  = i2c_device_match,
 .probe  = i2c_device_probe,
 .remove  = i2c_device_remove,
 .shutdown = i2c_device_shutdown,
};
```

其中：

- ```i2c_device_match()```：匹配总线维护的驱动链表和设备信息链表；
- ```i2c_device_probe()```：当注册一个 ```i2c_drive``` 或者 ```i2c_client``` 结构体时，会从对应的链表中查找节点，并通过 ```i2c_device_match``` 函数比较，如果匹配成功，则调用 ```i2c_drive``` 中定义的 ```probe``` 函数；
- ```remove```：卸载 i2c_drive 或者 i2c_client 结构体;

### 1.2.3. i2c_client 的生成

```i2c_client``` 的生成是在控制器驱动 adapter 注册情况下从设备树中枚举出来。

```mermaid
graph TD
A[执行i2c_add_adapter] --> B[调用 i2c_register_adapter]
B --> C[调用of_i2c_register_devices]
C --> D[调用of_i2c_get_board_info]
C --> E[调用i2c_new_client_device]
```

```C
// drivers/i2c/i2c-core-of.c

int of_i2c_get_board_info(struct device *dev, struct device_node *node,
     struct i2c_board_info *info)
{
 u32 addr;
 int ret;

 memset(info, 0, sizeof(*info));

 // 从设备树的 compatible 属性获取 name
 if (of_modalias_node(node, info->type, sizeof(info->type)) < 0) {
  dev_err(dev, "of_i2c: modalias failure on %pOF\n", node);
  return -EINVAL;
 }

 // 从设备树 reg 属性获取地址
 ret = of_property_read_u32(node, "reg", &addr);
 if (ret) {
  dev_err(dev, "of_i2c: invalid reg on %pOF\n", node);
  return ret;
 }

 ······
 ······

 return 0;
}
```

```C
// drivers/i2c/i2c-core-base.c

struct i2c_client *
i2c_new_client_device(struct i2c_adapter *adap, struct i2c_board_info const *info)
{
 struct i2c_client *client;
 int   status;

 client = kzalloc(sizeof *client, GFP_KERNEL);
 if (!client)
  return ERR_PTR(-ENOMEM);

 client->adapter = adap;

 client->dev.platform_data = info->platform_data;
 client->flags = info->flags;
 client->addr = info->addr;

 client->init_irq = info->irq;
 if (!client->init_irq)
  client->init_irq = i2c_dev_irq_from_resources(info->resources,
        info->num_resources);

 strscpy(client->name, info->type, sizeof(client->name));

 status = i2c_check_addr_validity(client->addr, client->flags);
 if (status) {
  dev_err(&adap->dev, "Invalid %d-bit I2C address 0x%02hx\n",
   client->flags & I2C_CLIENT_TEN ? 10 : 7, client->addr);
  goto out_err_silent;
 }

 /* Check for address business */
 status = i2c_check_addr_ex(adap, i2c_encode_flags_to_addr(client));
 if (status)
  dev_err(&adap->dev,
   "%d i2c clients have been registered at 0x%02x",
   status, client->addr);

 client->dev.parent = &client->adapter->dev;
 client->dev.bus = &i2c_bus_type;
 client->dev.type = &i2c_client_type;
 client->dev.of_node = of_node_get(info->of_node);
 client->dev.fwnode = info->fwnode;

 device_enable_async_suspend(&client->dev);
 i2c_dev_set_name(adap, client, info, status);

 if (info->swnode) {
  status = device_add_software_node(&client->dev, info->swnode);
  if (status) {
   dev_err(&adap->dev,
    "Failed to add software node to client %s: %d\n",
    client->name, status);
   goto out_err_put_of_node;
  }
 }

 status = device_register(&client->dev);

 ······
 ······

}
```

### 1.2.4. i2c_driver 的注册流程

```C
#if IS_ENABLED(CONFIG_OF)
static const struct of_device_id RLC92402_of_match[] = {
 { .compatible = "rsemi,RLC92402" },
 {},
};
MODULE_DEVICE_TABLE(of, RLC92402_of_match);
#endif

static const struct i2c_device_id RLC92402_match_id[] = {
 { "rsemi,RLC92402", 0 },
 {},
};

static struct i2c_driver RLC92402_i2c_driver = {
 .driver = {
  .name = RLC92402_NAME,
  .pm = &RLC92402_pm_ops,
  .of_match_table = of_match_ptr(RLC92402_of_match),
 },
 .probe  = &RLC92402_probe,
 .remove  = &RLC92402_remove,
 .id_table = RLC92402_match_id,
};

static int __init sensor_mod_init(void)
{
 return i2c_add_driver(&RLC92402_i2c_driver);
}

static void __exit sensor_mod_exit(void)
{
 i2c_del_driver(&RLC92402_i2c_driver);
}

module_init(sensor_mod_init);
module_exit(sensor_mod_exit);
```

```mermaid
graph LR
B[执行 sensor_mod_init] 
B --> C[调用 i2c_add_driver]
C --> D{设备是否存在？}
D -- 是 --> E[执行 RLC92402_probe]
D -- 否 --> F[等待设备]
```

- 设备是否存在：会遍历已存在的 I2C 设备（```i2c_client->name```），检查是否匹配 ```i2c_drive->driver->of_match_table->compatible```

```mermaid
sequenceDiagram
    participant Developer
    participant I2C_Core
    participant I2C_Device

    Developer ->> I2C_Core: i2c_add_driver(&my_driver)
    I2C_Core ->> I2C_Core: 将 i2c_driver 加入总线驱动列表
    I2C_Core ->> I2C_Core: 遍历所有已注册的 i2c_client
    loop 对每个 i2c_client
        I2C_Core ->> I2C_Core: 调用 i2c_device_match() 匹配
        alt 匹配成功
            I2C_Core ->> I2C_Driver: 调用 i2c_device_match() -> driver->probe()
        end
    end
```
