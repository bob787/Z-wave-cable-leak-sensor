# Z-wave-cable-leak-sensor
Create a Z-wave cable leak sensor by combining the Aeotec Water Sensor 8 with a Shelly Flood Leak detection cable

This is a zero code and completely reversible project. This is the process to construct an adapter to connect a Shelly leak sensor cable to a Aeotec z-wave leak detector. You will need:

## Parts List

| Item | Link | Comment |
|------|------|---------|
| Aeotec Water sensor 8 | https://aeotec.com/products/water-sensor-8/ | Other leak sensors will work, but they will require different modifications |
| Shelly leak sensor cable | https://us.shelly.com/products/leak-sensor-cable | All other leak detector cables will work, but they will require irreversible modification |
| Male 2.5mm 2 wire audio jack | https://www.amazon.com/dp/B0F373YH99 | If you are who I think you are, you likely have these cables already |
| Female 3.5mm 3 wire audio jack | https://www.amazon.com/dp/B082VVWND3 | |

The trick is that you also cannot use a commercial 3.5mm stereo to 2.5mm mono adapter, like this one, because they do not connect the ring terminal to anything. 

<img width="447" height="447" alt="Wont-work" src="https://github.com/user-attachments/assets/d58984d4-eb58-4a47-bfb1-793ccd769a39" />

The workaround is to make a bespoke adapter, connecting the tip and ring wires from a 3 wire female 3.5mm TRS jack to the tip and sleeve wires of a 2 wire 2.5mm TS male plug. The leak sensor is triggered by a connection between the Tip and the Ring of the jack as shown below. The sleeve wire of the 3.5mm jack is not needed.

<img width="2720" height="1200" alt="Wiring-Diagram" src="https://github.com/user-attachments/assets/bd343693-50cc-46c8-a6da-19fd0b320b93" />

Here are some photos of the building process and final install

<img width="1280" height="960" alt="Adapter-Wiring" src="https://github.com/user-attachments/assets/1b203638-1b19-464e-8099-9cbf5b650e3e" />
<img width="1280" height="960" alt="Disconnected" src="https://github.com/user-attachments/assets/4308f097-0c3e-4eba-9c61-b7a727ce014c" />
<img width="1280" height="960" alt="Under-Sink" src="https://github.com/user-attachments/assets/54103b4a-b855-432f-ad9c-3155ac6750b4" />

 
