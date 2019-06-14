# CAN Identifier decode  

From CANAPI.cpp  
_static int32_t CreateCANId(CANStorage* storage, int32_t apiId) {  _
  _int32_t createdId = 0;  _
  _createdId |= (static_cast<int32_t>(storage->deviceType) & 0x1F) << 24;  _
  _createdId |= (static_cast<int32_t>(storage->manufacturer) & 0xFF) << 16;  _
  _createdId |= (apiId & 0x3FF) << 6;  _
  _createdId |= (storage->deviceId & 0x3F);  _
  _return createdId;_
_}_

|3222 2222|2222 1111|1111 1000|0000 0000|  
|1098 7654|3210 9876|5432 1098|7654 3210|  
|---- ----|---- ----|---- ----|---- ----|  
|   t tttt mmmm mmmm aaaa aaaa aaii iiii|   

t=Device Type
m=Device Manufacturer
a=ApiID
i=Device ID

## Globals in WPILIB CAN Driver
wpilibj/src/main/java/edu/wpi/first/wpilibj/CAN.java:  public static final int kTeamManufacturer = 8;  
wpilibj/src/main/java/edu/wpi/first/wpilibj/CAN.java:  public static final int kTeamDeviceType = 10;

## Priorities  
Lowest number has highest priority  
**Device Types**  
RoboRIO = 0x0A  
PDP = 0x08  
