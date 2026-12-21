# CAN bus and module communication fault codes (U codes)

What each code means and what to test first, for generic U codes and Volkswagen Group (VW, Audi, Skoda, Seat) bus codes. It also covers 29 common engine, ABS and airbag codes. Click a code for the full test procedure.

The same list is in [`data/fault-codes.csv`](data/fault-codes.csv) and [`data/fault-codes.json`](data/fault-codes.json).

## Read this before you replace a module

1. **The module that stores the code is usually not the faulty one.** U0100 in the ABS module means the ABS stopped hearing the engine computer.
2. **Scan every module and write down who answers.** A module that does not answer, or a group of modules missing together, shows you where to look.
3. **Test the battery first.** Low voltage makes many modules drop off the bus at once.
4. **Test power and ground at the silent module under load**, not only with a meter on an unplugged connector.
5. **Then test the bus.** See the values below.

## Healthy high speed CAN values

| Test | Where | Expected |
|---|---|---|
| Resistance, battery disconnected | CAN high to CAN low (OBD2 pins 6 and 14 on most cars) | about 60 ohms |
| Only one terminator connected | same | about 120 ohms |
| CAN high shorted to CAN low | same | close to 0 ohms |
| Average voltage, bus active | CAN high to ground | about 2.5 to 3.5 V |
| Average voltage, bus active | CAN low to ground | about 1.5 to 2.5 V |

Many newer cars have a gateway behind the OBD2 port, so pins 6 and 14 show only the diagnostic bus. Test the affected bus at the module or the gateway instead.

## Generic network codes

| Code | Applies to | Meaning | Check first |
|---|---|---|---|
| [U0001](https://ocsaly.com/u0001-code/) | Generic | High speed CAN communication bus | Measure CAN high to CAN low with the battery disconnected: about 60 ohms is healthy |
| [U0073](https://ocsaly.com/u0073-control-module-communication-bus-off/) | Generic | Control module communication bus A off | Check both CAN wires for a short to each other, to ground and to 12 V |
| [U0100](https://ocsaly.com/u0100-code/) | Generic | Lost communication with ECM/PCM A | Try to talk to the engine computer with a scan tool, then test its power, ground and relay |
| [U0101](https://ocsaly.com/u0101-lost-communication-with-tcm/) | Generic | Lost communication with TCM | Test the power and ground of the transmission module under load |
| [U0103](https://ocsaly.com/u0103-code/) | Generic | Lost communication with gear shift control module | Check the selector module fuse and plug, then the bus at that plug |
| [U0104](https://ocsaly.com/u0104-code/) | Generic | Lost communication with cruise control module | Inspect the front radar plug and wiring behind the bumper |
| [U0121](https://ocsaly.com/u0121-code/) | Generic | Lost communication with ABS control module | Check the ABS fuses and ground, then its plug for water |
| [U0126](https://ocsaly.com/u0126-code/) | Generic | Lost communication with steering angle sensor module | Test power, ground and CAN at the steering column |
| [U0131](https://ocsaly.com/u0131-code/) | Generic | Lost communication with power steering control module | Do a voltage drop test on the steering supply while turning the wheel |
| [U0140](https://ocsaly.com/u0140-code/) | Generic | Lost communication with body control module | Find which bus the BCM sits on, then test its fuses and grounds |
| [U0151](https://ocsaly.com/u0151-code/) | Generic | Lost communication with restraints control module | Follow the airbag safety procedure first, then test fuse, ground and plug |
| [U0155](https://ocsaly.com/u0155-code/) | Generic | Lost communication with instrument panel cluster | See if the cluster is dead or only missing from the bus |
| [U0164](https://ocsaly.com/u0164-code/) | Generic | Lost communication with HVAC control module | Test power, ground and bus at the climate control plug |
| [U0401](https://ocsaly.com/u0401-code/) | Generic | Invalid data received from ECM/PCM A | Read the engine computer first: the real fault is usually stored there |
| [U0415](https://ocsaly.com/u0415-code/) | Generic | Invalid data received from ABS control module | Compare the four wheel speeds in live data while driving straight |

## VW, Audi, Skoda and Seat network codes

| Code | Applies to | Meaning | Check first |
|---|---|---|---|
| [U101100](https://ocsaly.com/u101100-vw-audi-supply-voltage-too-low/) | VW Group | Supply voltage: voltage too low | Test the battery and charging system before any single module |
| [U101400](https://ocsaly.com/u101400-control-module-incorrectly-coded/) | VW Group | Control module incorrectly coded | Compare the coding with the equipment fitted, above all after a part swap |
| [U111100](https://ocsaly.com/u111100-audi-vw-fault-code/) | VW Group | Function restricted due to missing message | Scan every module and find the one that does not answer |
| [U111200](https://ocsaly.com/u111200-audi-vw-fault-code/) | VW Group | Function restricted due to implausible message | Find the module that sends the data and read its own faults |
| [U111300](https://ocsaly.com/u111300-audi-vw-fault-code/) | VW Group | Function restriction due to faults in other modules | Repair the faults in the other modules first, then clear and rescan |
| [U112100](https://ocsaly.com/u112100-data-bus-missing-message/) | VW Group | Data bus missing message | Work out which message is missing and which module should send it |
| [U112200](https://ocsaly.com/u112200-audi-vw-fault-code/) | VW Group | Data bus implausible message | Check the sending module, not the one that stored the code |
| [U112300](https://ocsaly.com/u112300-vw-audi-fault-code/) | VW Group | Data bus received error value | Read the faults of the module that sent the error value |
| [00778](https://ocsaly.com/vw-fault-code-00778/) | VW Group | Steering angle sensor G85 | Check the zero point and run the basic setting before replacing G85 |
| [01299](https://ocsaly.com/vw-fault-code-01299/) | VW Group | Diagnostic interface for data bus J533: check fault memory | Open address 19 and read the gateway faults |
| [01314](https://ocsaly.com/vw-fault-code-01314/) | VW Group | Engine control module: no communication | See if the fault is present or intermittent, then test the engine ECU supply |
| [01316](https://ocsaly.com/vw-fault-code-01316/) | VW Group | ABS control module: no communication | Check the fuses, earth and plug of J104 |

## Other common codes

| Code | Applies to | Meaning | Check first |
|---|---|---|---|
| [C0035](https://ocsaly.com/c0035-code/) | Generic | Left front wheel speed sensor circuit | Inspect the sensor lead and plug near the wheel |
| [C0040](https://ocsaly.com/c0040-code/) | Generic | Right front wheel speed sensor circuit | Record the signal on a road test and flex the harness |
| [P0010](https://ocsaly.com/p0010-code/) | Generic | Intake camshaft actuator circuit, bank 1 | Measure the resistance of the oil control valve |
| [P0012](https://ocsaly.com/toyota-p0012/) | Toyota | Camshaft position A timing over-retarded, bank 1 | Check oil level and grade before any part |
| [P0014](https://ocsaly.com/toyota-p0014/) | Toyota | Camshaft position B timing over-advanced, bank 1 | Check the oil, then the exhaust oil control valve |
| [P0016](https://ocsaly.com/p0016-mercedes-crankshaft-camshaft-correlation/) | Mercedes-Benz | Crankshaft and camshaft position correlation, bank 1 sensor A | Compare cam and crank position in live data |
| [P0101](https://ocsaly.com/p0101-mercedes-maf/) | Mercedes-Benz | Mass air flow sensor range/performance | Look for air leaks after the sensor before replacing it |
| [P0113](https://ocsaly.com/p0113-code/) | Generic | Intake air temperature sensor 1 circuit high | Read the sensor: -40 °C means an open circuit |
| [P0171](https://ocsaly.com/p0171-code/) | Generic | System too lean, bank 1 | Compare fuel trims at idle and at 2,500 rpm |
| [P0229](https://ocsaly.com/p0229-code/) | Generic | Throttle/pedal position sensor C circuit high | Watch all pedal and throttle signals together in live data |
| [P0299](https://ocsaly.com/p0299-vw-audi-tdi/) | VW Group | Turbocharger underboost | Log requested and actual boost |
| [P0300](https://ocsaly.com/p0300-code/) | Generic | Random/multiple cylinder misfire | Look for what all cylinders share: air leak, fuel pressure, ignition supply |
| [P0335](https://ocsaly.com/toyota-p0335/) | Toyota | Crankshaft position sensor A circuit | Watch the rpm reading while cranking |
| [P0336](https://ocsaly.com/p0336-code/) | Generic | Crankshaft position sensor A circuit range/performance | Check the sensor gap and the tone ring with a scope |
| [P0340](https://ocsaly.com/p0340-camshaft-position-sensor-circuit/) | Generic | Camshaft position sensor A circuit | Test the sensor supply, ground and signal at the plug |
| [P0420](https://ocsaly.com/p0420-code/) | Generic | Catalyst system efficiency below threshold, bank 1 | Rule out exhaust leaks and a bad rear oxygen sensor first |
| [P0505](https://ocsaly.com/p0505-code/) | Generic | Idle air control system | Clean the throttle and run the idle relearn |
| [P0562](https://ocsaly.com/p0562-system-voltage-low/) | Generic | System voltage low | Measure battery voltage with the engine off and running |
| [P2002](https://ocsaly.com/p2002-audi-vw/) | VW Group | Particulate filter efficiency below threshold, bank 1 | Check the differential pressure sensor and its two hoses |
| [P2015](https://ocsaly.com/vw-p2015-intake-manifold-runner/) | VW Group | Intake manifold flap position sensor range/performance | Compare the requested and actual flap position |
| [P2099](https://ocsaly.com/p2099-code/) | Generic | Post catalyst fuel trim too rich, bank 2 | Check the rear oxygen sensor on bank 2 |
| [P2187](https://ocsaly.com/vw-p2187-p2188-lean-rich-idle/) | VW Group | System too lean at idle, bank 1 | Look for an air leak that matters only at idle, such as the PCV valve |
| [P2188](https://ocsaly.com/vw-p2187-p2188-lean-rich-idle/) | VW Group | System too rich at idle, bank 1 | Check the N80 purge valve and the injectors |
| [P229F](https://ocsaly.com/p229f-mercedes-nox-sensor/) | Mercedes-Benz | NOx sensor circuit range/performance, bank 1 sensor 2 | Compare both NOx sensors in live data |
| [P2563](https://ocsaly.com/vw-p2563-turbo-position-sensor/) | VW Group | Turbo vane position sensor G581 implausible | Move the vanes with a hand vacuum pump and watch G581 |
| [P00AF00](https://ocsaly.com/vw-p00af00-turbo-actuator/) | VW Group | Turbocharger actuator stuck | Check that the vanes move freely through their full travel |
| [00532](https://ocsaly.com/vw-fault-code-00532/) | VW Group | Supply voltage B+ | Read whether it says too low or too high, then test charging |
| [01217](https://ocsaly.com/vw-airbag-fault-codes-01217-01218/) | VW Group | Driver side airbag igniter N199 | Check the seat plug, with the airbag safety procedure followed |
| [01218](https://ocsaly.com/vw-airbag-fault-codes-01217-01218/) | VW Group | Passenger side airbag igniter N200 | Check the seat plug, with the airbag safety procedure followed |

"Applies to" is the car make the linked guide was written for. Generic P codes keep the same basic meaning on other makes.

## Related

- [UDS and OBD2 reference](https://github.com/typhoniks/uds-obd2-reference): negative response codes, services, DIDs and PIDs, with a Python decoder
- [Free UDS and OBD2 decoder](https://ocsaly.com/tools/uds-obd2-decoder/): paste a CAN log and see every byte explained
- [DTC failure type bytes](https://ocsaly.com/dtc-failure-type-byte/): what the last two digits of a code such as U112100 mean

## Notes

"Check first" is a starting point, not a full diagnosis. Use the wiring diagram and test values for your car. Airbag circuits can fire: disconnect the battery, wait as the manufacturer tells you and never use a normal ohmmeter on an igniter.

Found a mistake or want a code added? Open an issue with the code and the car.

MIT licence. Maintained by Taifun Mamedov, [Ocsaly Academy](https://ocsaly.com/).
