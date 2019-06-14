# **Requirements**  
- Use Client / Host architecture  
Host = Hardware device containing input/output peripherals (i.e Teensy)  
Client = Device consuming data from input peripherals or sending data to output peripherals  

- Device Compatibility  
Arduino  
RoboRIO  

- Communication  
CAN 2.0B with Extended ID's  
Max data length = 8 bytes  

- Supported I/O interfaces Phase 1  
PWM  
Analog Input  
Digital Input  
Digital Output  
I2C

- Data Transported  
Analog IN - 8-bit ADC (down converted from 10-bit)
Digital IN/OUT - Digital IO  
I2C - Read Only Metadata  
Status - Inline and global

