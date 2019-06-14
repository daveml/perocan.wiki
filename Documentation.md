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
PWM OUT - 8-bit ???  

# Messaging  
C2H_Status_REQ  
H2C_Status_RSP  

C2H_Analog_Config_REQ  
H2C_Analog_Config_RSP  

H2C_Analog_REQ  
H2C_Analog_RSP  
H2C_Analog_IND  

C2H_Digital_Config_REQ  
H2C_Digital_Config_RSP  

C2H_Digital_REQ  
C2H_Digital_RSP  
C2H_Digital_IND  

