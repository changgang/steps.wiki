Before run simulation with STEPS, prepare a configuration file to set up device capacity is suggested.

In STEPS, the default device capacity is listed as follows:  
> bus: 1000  
> generator: 500  
> wtGenerator: 500  
> pvUnit: 500  
> energyStorage: 100  
> load: 500  
> fixedShunt: 500  
> line: 3000  
> transformer: 1000  
> hvdc: 100  
> area: 100  
> zone: 100  
> owner: 100  
> equivalentDevice: 100  

You can change the device capacity with APIs like:
```python
simulator.set_bus_capacity(10000)
simulator.set_line_capacity(20000)
```

However, it is strongly suggested to set up a configuration file for automatically changing capacity.

The configuration file must be named as **_steps_config.json_**, and its contents should looks like:
```
{"bus":100000,
"generator": 50000,
"wtGenerator": 50000,
"pvUnit":50000,
"load":50000,
"fixedShunt": 50000,
"switchedShunt":50000,
"line":200000,
"transformer":200000,
"hvdc":10000,
"equivalentDevice":100,
"area":10000,
"zone":10000,
"owner":10000
}
```

Once the configuration file is set up, put the configuration file to the folder where you want to run simulation with STEPS.

You can print the device capacity with the following codes to check whether proper capacity is set or not:
```python
print(simulator.get_bus_capacity())
print(simulator.get_generator_capacity())
print(simulator.get_wt_generator_capacity())
print(simulator.get_pv_unit_capacity())
print(simulator.get_energy_storage_capacity())
print(simulator.get_load_capacity())
print(simulator.get_fixed_shunt_capacity())
print(simulator.get_line_capacity())
print(simulator.get_transformer_capacity())
print(simulator.get_hvdc_capacity())
print(simulator.get_equivalent_device_capacity())
print(simulator.get_area_capacity())
print(simulator.get_zone_capacity())
print(simulator.get_owner_capacity())
```