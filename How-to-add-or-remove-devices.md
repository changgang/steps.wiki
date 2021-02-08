# Supported devices
Currently STEPS supports the following types of devices:  
1. BUS: AC bus
2. GENERATOR: Synchronous generator
3. WT_GENERATOR: Wind turbine generator
4. PV_UNIT: Photovoltaic unit
5. ENERGY_STORAGE: Energy storage
6. LOAD: Load
7. FIXED_SHUNT: Fixed shunt
8. LINE: AC transmission line, also used to represent breakers, series compensator
9. TRANSFORMER: 2-winding and 3-winding transformer
10. HVDC: Two terminal high voltage direct current transmission system
11. EQUIVALENT_DEVICE: Equivalent device  
12. AREA: Area
13. ZONE: Zone
14. OWNER: Owner

You can find definition of those devices in *code/steps/header/device* of STEPS source.

Remarks: AREA, ZONE, and OWNER are not devices but are listed here since their operations are similar to other devices.

# Bus
Buses are nodes that all devices are connected to. Buses should be prepared before other devices are prepared.

Remember: The total number of all buses should not exceeds the bus capacity, and the physical bus number should never exceeds the allowed maximum bus number.

## Add new bus
To add a new bus to the simulator, use the following codes:
```python
busnumber = 1
busname = "BUS A"
basevoltage = 110.0
simulator.add_bus(busnumber, busname, basevoltage)
busnumber = 2
busname = "BUS B"
basevoltage = 220.0
simulator.add_bus(busnumber, busname, basevoltage)
```
Remember, `busnumber`, `busname`, and `basevoltage` must be presented when building a new BUS object.

Bus paremeters should be set up with API: `set_bus_data`.

## Remove bus
To remove an existing bus, use the following codes:
```python
busnumber = 1
simulator.remove_bus(busnumber)
```

# Generator
Synchronous generators can be built with the following codes (assuming that bus 1 is already built):
```python
bus = 1
ickt = "#1"
generator = (bus, ickt)
simulator.add_generator(generator)
ickt = "#2"
generator = (bus, ickt)
simulator.add_generator(generator)
```
Multiple generators can be added to the same bus with different identifier string.

Generator paremeters should be set up with API: `set_generator_data`.

# Wind turbine generator
Wind turbine generators can be built with the following codes (assuming that bus 1 is already built):
```python
bus = 1
ickt = "#1"
wtgenerator = (bus, ickt)
simulator.add_wt_generator(wtgenerator )
ickt = "#2"
wtgenerator= (bus, ickt)
simulator.add_wt_generator(wtgenerator )
```
Multiple wind turbine generators can be added to the same bus with different identifier string. Both wind turbine generator and synchronous generators can coexist at the same bus, but are usually modeled at different buses.

Wind turbine generator paremeters should be set up with API: `set_wt_generator_data`.

# Photovoltaic unit
Photovoltaic units can be built with the following codes (assuming that bus 1 is already built):
```python
bus = 1
ickt = "#1"
pvunit = (bus, ickt)
simulator.add_pv_unit(pvunit)
ickt = "#2"
pvunit= (bus, ickt)
simulator.add_pv_unit(pvunit)
```
Multiple photovoltaic units can be added to the same bus with different identifier string. Wind turbine generator, photovoltaic units and synchronous generators can coexist at the same bus, but are usually modeled at different buses.

Photovoltaic unit paremeters should be set up with API: `set_pv_unit_data`.

# Energy storage
Energy storages can be built with the following codes (assuming that bus 1 is already built):
```python
bus = 1
ickt = "#1"
es = (bus, ickt)
simulator.add_energy_storage(es)
ickt = "#2"
es = (bus, ickt)
simulator.add_energy_storage(es)
```
Multiple energy storages can be added to the same bus with different identifier string. Wind turbine generator, photovoltaic units, energy storages and synchronous generators can coexist at the same bus, but are usually modeled at different buses.

Energy storage paremeters should be set up with API: `set_energy_storage_data`.