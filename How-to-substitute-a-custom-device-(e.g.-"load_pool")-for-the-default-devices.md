The following 6x Solar Analytics channels are the assumed default **solar_analytics.yaml** and **solar_analytics_advanced.yaml** files. 

Implemented in all configurations including 3-phase and battery:
* **sa_todays_energy_consumed_total**
* **sa_todays_energy_generated_total**

Only included in solar_analytics.yaml and solar_analytics_advanced.yaml
* **sa_todays_stove_oven_total**
* **sa_todays_hot_water_total**
* **sa_todays_air_conditioner_total**
* **sa_todays_electric_vehicle_total**

For those using the non 3-phase and battery configurations, there are a range of other potential Solar Analytics API defined load types including **load_lighting**, **load_tenant**, **load_pool** and **load_garage** just to name a few. Implementing these load types is a matter of substituting an unused load type for an alternative load type.
 
For example, if users wish to change the **EV Charger** to a **Pool**, firstly copy and then edit the **solar_analytics.yaml** or **solar_analytics_advanced.yaml** file by completing a find and replace-all of the following:

* "electric_vehicle" with "pool"
* "Electric Vehicle" with "Pool"
* "load_ev_charger" with "load_pool"
* "mdi:car-electric" with "mdi:pool"
* "ev_energy" with "pool_energy"
* "ev_imported" with "pool_imported"
* "ev_generated" with "pool_generated"

If working correctly then all the generated and imported energy should sum up correctly as per the following view. The yaml code is below, just make the subsitute of the requisite EV charger sensors for the pool.

<img width="402" height="882" alt="image" src="https://github.com/user-attachments/assets/5c4e3d1b-fad2-461f-bc23-605bc5ae8070" />

```
title: Today's Energy Totals kWh
type: entities
entities:
  - entity: sensor.sa_data_by_5min_time_stamp
    icon: mdi:clock-end
    secondary_info: last-updated
    name: Time Stamp
  - entity: sensor.sa_todays_energy_consumed_total
    icon: mdi:home-lightning-bolt-outline
    name: CONSUMED
  - entity: sensor.sa_todays_energy_imported
    name: "> Imported"
  - entity: sensor.sa_todays_energy_consumed_solar
    name: "> Generated"
  - entity: sensor.sa_todays_energy_generated_total
    icon: mdi:solar-power
    name: GENERATED
  - entity: sensor.sa_todays_energy_generated_expected_total
    name: "> Expected"
    secondary_info: none
  - entity: sensor.sa_todays_energy_exported
    name: "> Exported"
  - entity: sensor.sa_todays_energy_consumed_solar
    name: "> Consumed"
  - entity: sensor.sa_todays_electric_vehicle_total
    icon: mdi:car-electric
    name: EV Charging
  - entity: sensor.sa_todays_electric_vehicle_imported
    name: "> Imported"
  - entity: sensor.sa_todays_electric_vehicle_generated
    name: "> Generated"
  - entity: sensor.sa_todays_air_conditioner_total
    icon: mdi:hvac
    name: Heating Cooling
  - entity: sensor.sa_todays_heating_cooling_imported
    name: "> Imported"
  - entity: sensor.sa_todays_heating_cooling_generated
    secondary_info: none
    name: "> Generated"
  - entity: sensor.sa_todays_hot_water_total
    icon: mdi:shower-head
    name: Hot Water
  - entity: sensor.sa_todays_hot_water_imported
    name: "> Imported"
  - entity: sensor.sa_todays_hot_water_generated
    name: "> Generated"
  - entity: sensor.sa_todays_stove_oven_total
    icon: mdi:stove
    name: Stove-Oven
  - entity: sensor.sa_todays_stove_oven_imported
    name: "> Imported"
  - entity: sensor.sa_todays_stove_oven_generated
    name: "> Generated"
  - entity: sensor.sa_todays_energy_other_total
    name: Other
```

**Note:**
The challenge to include greater than 6 sensors in the one config file is how the generated kWhs are apportioned on a per load basis for each 5 minute update. Some would do this based on total generated kWh apportioned based on per load kWh (e.g. if heating-cooling is consuming 50% of total load, then it gets apportioned 50% of the generated energy). This SA implementation rather has a stack priority order where generated energy is allocated first to all-other energy, then stove-oven, then hot-water, then heating-cooling and then lastly what's left to EV charging (or pool in the example). This order is based on level of discretion where the need to have lights on, power your IT/network and cook has less time flexibility (smaller loads with least discretion), versus when you heat/cool hour house, or charge your EV (larger loads with greatest discretion). Hot water sits in the middle where there is some discretion, but you don't want to be giving your family cold showers. This is used as a measure of "load shiftability" to periods of greatest PV generation and lowest grid energy cost, and use those loads less when there's no generation and grid prices are high (e.g. as per 5 min pricing updates from Amber Electric).

Thank you to @Arnie26 for reaching out for help with this requirement.

If you find my work useful, please buy me a coffee ... thank you!
https://www.buymeacoffee.com/peter24x7
