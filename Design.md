# Message Structure  
 Total of 8 bytes available  

The 8 bytes of the data payload are treated as a contiguous number that is 64-bits long. API's normally index the first bytes as "0" and the last as "7".

Bit position numbering is as follows:
```
Byte #  |    0    |
        |---- ----|
Bit pos |7654 3210|
```

Byte lane numbering is as follows:
```
|    0    |    1    |    2    |    3    |    4    |    5    |    6    |    7    |
|---- ----|---- ----|---- ----|---- ----|---- ----|---- ----|---- ----|---- ----|  
```

Example structure
```
|    0    |    1    |    2    |    3    |    4    |    5    |    6    |    7    |
|---- ----|---- ----|---- ----|---- ----|---- ----|---- ----|---- ----|---- ----|  
                     < Analog 3 >< Analog 2 > < Analog 1 >< Analog 0 > <Dig I/O> 
```


Teensy Pin Assignments  

| Pin # | Fcn #1 | Fcn #2 | Fcn #3 | Fcn #4|
| --- | --- | --- | --- | --- |
| 0  | UART Rx |
| 1  | UART Tx |
| 3  | CAN Tx | 
| 4  | CAN Rx | 
| 5  | DIO | PWM |
| 6  | DIO | PWM | 
| 9  | DIO | PWM |
| 10 | DIO | PWM | SPI CS |
| 11 | DIO | SPI DO |
| 12 | DIO | SPI DI |
| 13 | SPI SCK |
| 16 | DIO | ANLG |
| 17 | DIO | ANLG |
| 18 | ANLG | I2C SDA |
| 19 | ANLG | I2C SCL |
| 20 | ANLG |
| 21 | ANLG |






| Syntax      | Description |
| ----------- | ----------- |
| Header      | Title       |
| Paragraph   | Text        |