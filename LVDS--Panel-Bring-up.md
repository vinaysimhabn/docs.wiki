**Low-voltage differential signaling (LVDS) Panel bring-up**
----------------------------------------
In general LVDS panels will have 40 pins.

Pin 1 - GND/Manufacturer specific

Pins ( 5, 34, 37 ) No Connection - NC

**LCD module/Driver Circuit(VDD)**
----------------------------------------

Pin 2,3 - VDD

Pin 4. VEDID(DDC 3.3V),

Pin 6. clk EEDID (DDC Clock), 7. DATA EEDID(DDC Data)

**LVDS differential Data Inputs**
----------------------------------------

Pins (odd -, odd +) 0-(8,9) 1-(11, 12) 2-(14,15) clk input -(17,18) , GND-(10,13,16,19)
For 8-bits LVDS input - Pins odd pixels 3-(20,21), GND-22

Pins (Even -, Even +) 0-(20,21) 1-(23, 24) 2-(26,27) clk input -(29,30) , GND-(22,25,28,31)

Even pixels will be used only in the case of Dual lane LVDS

Pin 32, 33 - GND

**LED Backlight system (VLED)**
----------------------------------------

35 VLED_EN - LED enable pin/ Backlight Enable

36 PWM - For Back-light control

38.39.40 - VDDLED (LED POWER supply ~12V)

In the driver with any architecture/platform, try the below procedure to bring-up the panel

- Enable the LED enable pin and pwm/gpio connected to PWM.

- Enable the voltage regulators for VDDLEDs(typical 7-12V) and VDD (typical 3.3V)

- Read the EDID of the panel if available at address 0xA0 or configure the panel timing values, active display area based on the specification

- Configure the data driver : RGB 6-bits or 8-bits

- Configure the LVDS Input Data Format either JEIDA/VESA

----------------------------------------
References:
kernel documentation - Documentation/devicetree/bindings

display/panel/panel-simple.yaml

display/panel/lvds.yaml

display/panel/advantech,idk-1110wr.yaml

display/panel/panel-simple.yaml

display/panel/panel-common.yaml