gm/Id method was used to get initial values of W,L for all FETS after which fine tuning was done on the basis of values simulated in LTSpice to optimise specs



### Setup:



First, the an NMOS and a PMOS was connected in a simple circuit with Vds maintained at Vdd/2, while Vgs was swept from 0 to Vdd. For this, we chose unit W = 1u while L was chosen with foresight, i.e. close to the final required value. Here, L = 5Lmin = 1u was set.



Id was recorded and tables of gm/Id and Id/W vs Vgs are recorded and were stored as lookup tables.



The architecture chosen was the standard NMOS differential input in the first stage and a PMOS common source amplifier in the second stage.



The reference current was set using a resistor and Diode connected MOSFET so this is ideal only for a simulation as its not PVT independent.



After this, operating points(gm/Id) of all MOSFETS was chosen. Note that initially gm/Id for M6 was chosen to be 10 but that did not converge so 15 was chosen instead.



### Operating Points:



The input differential pair (M1, M2) was biased in moderate inversion (gm/ID​≈10) to balance transconductance efficiency with bandwidth, ensuring adequate gm​ or the target unity gain frequency while maintaining noise and linearity performance.



The PMOS active load devices (M3, M4) were set to slightly higher gm/ID (\~12) to increase output resistance and improve first-stage voltage gain, as they primarily serve as high-impedance loads.



The second-stage common-source amplifier (M5) was biased at lower gm​/ID(\~8) to increase current density, improving drive strength and slew rate, and aiding in maintaining phase margin by pushing the non-dominant pole higher.



Current source and biasing devices (M0, M6, M7) were operated in high gm/ID region (\~15) to maximize output resistance, improving current source ideality and reducing channel-length modulation effects for better gain accuracy and bias stability.



### Design:



gm1 was calculated from Cc, GBW relations. Cc was calculated from CL, note that this was a design approximation.



Now Id1 as calculated as gm1/ (gm/id)1 and W1 as calculated as Id1 / (Id/W)1 where Id/W was the value corresponding to (gm/id)1 in the lookup table.



Itail was then just 2\*Id1 and a similar process followed for the sizing of M0. W7 was W0/10 such that I0/I7 = 10 by current mirror principle as L as same for both.



Current in M3,M4 was same as M1,M2 then similar process followed.



gm5 was chosen to be 4\*gm1 so that non dominant pole was sufficiently far from UGB. Similar sizing process followed for M5, M6.



Then the circuit was simulated in LTSpice, and simulated gm/id was compared to expected values to make sure circuit was operating as intended. A check was also done to make sure all devices were in saturation at operating point. Values of W and L were then fine tuned to achieve maximum performance.



### Testing:



First, Open Loop circuit was built. The OTA was setup with a Common Mode Voltage source which was swept from 0 to 1.8V, and the value of Input Voltage at which devices fell out of saturation was recorded to obtain ICMR. Similarly, Output Swing was also obtained.



AC analysis of Open Loop Circuit gave the Bode Plot which showed the DC Gain, Unity Gain Frequency(GBW) and the Phase Margin.



Closed Loop circuit was built next. The OTA was setup as a unity gain uffer and AC analysis of the circuit yielded the -3dB Frequency.



Transient Analysis was done next. The OTA was setup as a unity gain buffer and the non inverting input received a large signal step input(while being in the ICMR). The maximum rate of change of output voltage with time was recorded as the Slew Rate.

