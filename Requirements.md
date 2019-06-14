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
(Direction is with respect to Host device)  
PWM Output
Analog Input  
Digital Input  
Digital Output  
I2C - Input 
RS-232 - IO
 
- Data Transported  
Analog IN - 8-bit ADC (down converted from 10-bit)  
Digital IN/OUT - Digital IO   
I2C - Read Only Metadata  
Status - Inline and global  
PWM OUT - 8-bit ???  

- Accept external 12vDC and 5vDC power
(Teensy natively can accept 3.6-6.0vDC)
