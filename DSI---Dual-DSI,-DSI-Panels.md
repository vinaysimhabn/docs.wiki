Display Serial Interface (DSI) is specification by Mobile Industry Processor Interface (MIPI)
-----------------------------

DSI 1.01 - 1Gbps/lane 

D-PHY 1.01 (1.0Gbps/lane)

D-PHY 1.1  (1.5Gbps/lane)

D-PHY 1.2  (2.5Gbps/lane)

D-PHY 2.0  (4.5Gbps/lane)

-----------------------------

DSI Controller - DSI PHY

DSI Pinouts: 

DSI_CLK_P, DSI_CLK_N

DSI_LANE0_P, DSI_LANE0_N 

DSI_LANE1_P, DSI_LANE1_N 

DSI_LANE2_P, DSI_LANE2_N 

DSI_LANE3_P, DSI_LANE3_N   

In some platforms will have Dual DSI controllers (DSI0-DSI1), usually DSI0 will be the master

DSI0+DSI1 can divide the frames into half and have big screen resolution (split)

DSI0+DSI1 can have independent contents

-----------------------------
**Clock calculations**

H-total = HorizontalActive + HorizontalFrontPorch + HorizontalBackPorch + HorizontalSyncPulse + HorizontalSyncSkew

V-total = VerticalActive + VerticalFrontPorch + VerticalBackPorch + VerticalSyncPulse + VerticalSyncSkew

Total pixel = H-total x V-total x RefreshRate (Hz)

Total Data Rate (Bandwidth) = Pixel Clock Frequency * Pixel Size (in bits)

Data Rate per Lane = Total Data Rate (Bandwidth) / Number of Data Lane

Bit Clock Frequency = Data Rate per Lane / 2

                   | active | front|  pulse|  back | refresh

                              porch   width   porch| clockfq

        horizontal | 3840   | 176  |  88   | 296   | 30

        vertical   | 2160   | 8    |  10   | 72    | 297000000

4k@30 pixelfrequency = 297 MHz

TotalBandwidth = 297*24 = 7.128 Gbps

MIPIDataRate -bitclk(dsi) = 7.128 / 4 = 1.782 Gbps or 1782 MHz

Line Rate (Data Rate per Lane) = 1.782 / 4 = 0.4455 Gbps = 445.5 Mbps

MIPI Bit Clock Frequency(byteclk) = 445.5 / 2 = 222.75 MHz - (DSI_CLK_P/N)

                   | active | front|  pulse|  back | refresh

                              porch   width   porch| clockfq

        horizontal | 3840   | 176  |  88   | 296   | 60

        vertical   | 2160   | 8    |  10   | 72    | 594000000

4k@60 pixelfrequency = 594 MHz

TotalBandwidth = 594*24 = 14.256 Gbps

MIPIDataRate -bitclk(dsi) = 14.256 / 4 = 3.564 Gbps or 3564 MHz

Line Rate (Data Rate per Lane) = 3.564 / 4 = 0.891 Gbps = 891 Mbps

MIPI Bit Clock Frequency(byteclk) = 891 / 2 = 445.5 MHz - (DSI_CLK_P/N)

DSI will have esc_clk ((DSI_CLK_P)), It can be 19.2MHz or 27MHz, This clock will be used for DSI Read/Write commands for the panel/bridge.
LANE0 used for DSI R/Wcommunication.

-----------------------------

**DSI Panels - Command Mode and Video Mode Panels**

Command Mode Panels - Smart, Bi-directional communication, External RAM, self refresh, save more power, costs higher, This can be converted to video mode panel based on the settings of the panel.

Video Mode Panels - Dumb, Uni-Direction communication, costs less.

-----------------------------

DSI Panel pinouts in general will have 

- LCD power supply
- LCD IDs
- RESET Pin
- LED EN
- LED Backlight Power supply
- PWM
- MIPI DATA +/- [0,1,2,3], CLK +/-
- GND
- NC

-----------------------------
Touchscreen related pins if touchinterface available

- Touch Power supply
- RESET
- IRQ
- I2C SCL, SDA

Panels will have Driver IC, We need to configure this IC for panel bring-up

-----------------------------
To bring-up the DSI panel try the below procedure

- Enable the power supply voltage regulators for LCD and backlight
- Configure the pwm or configure as gpio and enable it
- configure the gpio for RESET pin , Polarity can be set Active Low/High , refer the spec and reset accordingly for the reset sequence
- configure the gpio for LED_EN if avaialble for the DSI panel
- configure the porch values for the panel
- Get the panel on/off commands to configure the panel, usually this will be the "DRIVER IC" configuration, configure in the driver

- configure the lanes 0-3, format - RGB888, traffic_mode - burst/sync_pulse, clk_continuous/clk_non_continuous, low-power mode, bllp_power mode, dsi-phy-timings, clk_pre, clk_post.

- Try to readback from the panel - 

RDID1 (DAH) : READ ID1

RDID2 (DBH) : READ ID2

RDID3 (DCH) : READ ID3


***

panel_init()

{

...

u8 cmd, val;

cmd = 0xDA;

ret = mipi_dsi_dcs_read(dsi, cmd, &val, sizeof(val));

if (ret < 0) {

	printk(KERN_ERR "error %d reading dcs seq(%#x)\n", ret, cmd);

	return ret;

}

printk(KERN_ERR "%s : %02x : %02x*********", __func__, cmd, val);
...

}
***
- Few panels backlight can be controller by dsi commands rather than pwm control

MIPI_DCS_GET_DISPLAY_BRIGHTNESS, MIPI_DCS_SET_DISPLAY_BRIGHTNESS

https://github.com/vinaysimhabn/msm/commit/e2bde4d46cca1d95354bf8348f155195d9058075

-----------------------------
Reference panel drivers

1. drivers/gpu/drm/panel/panel-jdi-lt070me05000.c

2. https://github.com/vinaysimhabn/kernel-msm/blob/qcomlt-sda845-5.4.41-dcsRead/drivers/gpu/drm/panel/panel-auo-at-t070d61-39ta-b1.c

   https://github.com/vinaysimhabn/kernel-msm/blob/qcomlt-4.9-ifc6401_dsi1_2/drivers/gpu/drm/panel/panel-otm8018b.c

3. https://android.googlesource.com/kernel/msm/+/android-msm-seed-3.10-n-preview-4/arch/arm/boot/dts/qcom/dsi-panel-otm8018b-fwvga-video.dtsi

4. https://github.com/vinaysimhabn/kernel-msm/blob/qcomlt-4.9-ifc6401_dsi1_2/drivers/gpu/drm/panel/panel-jdi-acx450akm-7.c