In this topic will talk about how temperature sensor attached to thermal zone, thermal zone created with trips(alert, critical) and heater/fan used to control the system temperature (hardware monitoring).

Refer hardware monitor and thermal zones 
- https://www.kernel.org/doc/Documentation/hwmon/sysfs-interface 
- https://www.kernel.org/doc/Documentation/thermal/sysfs-api.txt

Basically our requirement was to control a display bridge(dsi2hdmi-adv7535) chip on/off in a platform(APQ8016) according to the specification.
APQ8016 CPU temperature range is up-to -30 degree Centigrade, But adv7535 temperature range is -10 to +85 deg C. So bridge chip should be OFF when temperature goes below -10, though the whole system can be working until -30.

To handle the above scenario, temperature sensor TMP102 used with a heater to heat the system when temperature drops down and bridge is handled.

tmp102 attached to thermal zone 

temp_sensor_u49: tmp@49 {
	status = "okay";
	reg = <0x49>;
	#thermal-sensor-cells = <0>;

	compatible = "ti,tmp102";
	pinctrl-names = "default";
	pinctrl-0 = <&tmp102_sns2_alert>;
};

&thermal_zones {
	hdmi-thermal {
		polling-delay-passive = <250>;
		polling-delay = <1000>;

		thermal-sensors = <&temp_sensor_u49 0>;

		trips {
			hdmi_alert: trip0 {
				temperature = <50000>;
				hysteresis = <30000>;
				type = "passive";
			};
			hdmi_crit: trip1 {
				temperature = <65000>;
				hysteresis = <20000>;
				type = "critical";
			};
		};
	};
};

gpio-heater used to on/off the heater based on ( temperature < hysteresis || temperature > trip_temp) of thermal zone hdmi-thermal.
Bridge chip changed from DRM_CONNECTOR_POLL_HPD to DRM_CONNECTOR_POLL_CONNECT | DRM_CONNECTOR_POLL_DISCONNECT in _detect of the drm framework.

Refer this for src details 
-https://github.com/vinaysimhabn/kernel-msm/commits/kernel-19.01-itr63b0-thermal
-https://github.com/vinaysimhabn/kernel-msm/commit/039d07f6e12558b8ef358f4e335d0b4ca2186450