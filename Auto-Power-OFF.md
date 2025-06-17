# Overview of Auto Power OFF (APO)

Auto Power OFF (APO) helps conserve energy by automatically turning off the device after a user-defined period (from 3 minutes to 1 day).

The APO is set to 10 minutes by the mobile application if the APO value is out of the range [3 min, 1 day].

# Conditions That Automatically Disable APO
APO is automatically disabled when any of the following conditions are active:
* The device is connected via Bluetooth
* The device is connected via USB and charging
* An autonomous activity is running (e.g., RX for Marauder, BF for Rogue Gov)

# Conditions That Automatically Re-enable APO
APO is automatically re-enabled when:
* The device is not connected via USB
* The device is not connected via Bluetooth
* No autonomous activity is running
If APO was disabled due to one or more conditions, it will re-activate automatically once all conditions are cleared.

# Manual APO Override by User
Additionally, APO can be manually disabled by the user. In this case, it will remain off until the user manually reactivates it.