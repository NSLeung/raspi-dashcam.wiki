# Overview
The Raspberry Pi Dashcam project consists of 2 camera systems - one in the front of the car and one in the rear.

I am choosing to use an existing RPi 3b+ in the front system to avoid buying a new Pi Zero W, but future iterations may utilize the Pi Zero W in the front. The rear system will use a RPi Zero 2 W.

# Requirements
## Mechanical and Electrical Requirements
1. The front dashcam shall be powered by an existing Car DC 12V power supply hooked up to the 12V Power Outlet. This means the front dashcam will be on only when the car is on.
2. The front dashcam shall be strategically held by an assembly casing to avoid obstruction of the driver. The assembly shall point the dashcam forward to capture a wide angle video of the front of the car.
3. The rear dashcam shall be powered by a 42800mAh solar-powered battery pack with 5V 3A output. A USB-A to micro-USB cable shall be used to power the rear dashcam.
4. The rear dashcam assembly shall angle the system appropriately so that the solar-powered battery pack can be trickle-charged by the sun during the day. Ideally, the assembly should also be somewhat easy to stow away temporarily between uses. If there is some way to hide the battery pack, that would also be suitable.
5. Both dashcams shall be operational during the day and the nighttime.

## Software Requirements
1. The front and rear dashcams shall start recording video as soon as it is powered on by the car. Both dashcam softwares shall stream a window each to the dashcam iPhone app showing the video stream, date, and time.
2. [TODO after calculating estimates for storage capacity] The dashcams shall store a rotating window of 2 week's worth of footage. If the videos approach X threshold, then the oldest video record will be truncated to make space for newly captured footage. The dashcam app will report current storage capacity and relevant warnings to the user.
3. [TODO see if this is feasible] The rear dashcam software will report battery capacity to the dashcam app to display to the user.