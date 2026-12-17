# Island 1 of TSET-As-1: Coulomb diamonds

21/10/26 - Island1_function.ipynb defines the model of island 1 of the arsenic three-way SET (TSET-As-1): units, parameters, the Island class (Beenakker's constant-interaction model with a ladder of energy levels) and the function blockade_map, which finds where the island is Coulomb blockaded. 
Island1_outputs.ipynb loads those functions and uses them to plot the energy levels, the addition energies and the Coulomb diamonds at T = 0.

27/10/26 - Now the code can output Coulomb diamonds for T>0 and calculate the main current passing through the device (with no stray dopants or oxide defects modelled yet).

05/11/26 - Now the code can output Coulomb diamonds with one stray dopant interfering in the systems current flow. This can be extended to an ensemble of stray dopants.

12/11/26 - Now the code is extended to N interacting stray dopants in the device which can couple to the source or the drain. The Coulomb diamonds are plotted and attempts are made to tune the dopants to their maximum noise.

19/11/26 - Now the code is extended to plot the noise spectra for the initial 5 dopant set in the device, and then extended to plot the averaged noise spectra using 400 sets of 5 randomly placed dopants in the device.

26/11/26 - How beta changes over distance and affects the noise spectra is studied. Two strongly correlated dopants' noise spectra are studied. The code also adds electrostatic potential screening from a in-plane electrode gate by modelling it as a 50nm radius oblate spheroidal conductor disc, reducing the noise by a factor of 1/3

03/12/26 - The code is extended to add electrostatic potential screening from the source and drain by modelling them as prolate spheroids, reducing the noise at 1Hz further. The code also includes stray dopants in the oxide plane to model oxide defects and includes surface mirror charge effects from a silicon-air interface and extends how much the noise is reduced if the dopants are placed further out in the device plane.

07/12/26 - The code is updated to investigate the following things: the noise spectra for the 5 planar dopants and 5 oxide dopants with interactions on and off, 
how the noise spectra changes with the silicon overgrowth thickness, how increasing the number of dopants in the plane affects the noise one by one and how changing the range of chosen voltages that the dopants switch at affects the noise spectra.

17/12/26 - The model is developed further to obtain a more accurate value of the dopant-gate lever arm and the tunnelling rates between the dopant and the lead (source, drain and gate (NEW)). The way the noise spectra is obtained from the dopant is also changed, including the placement of the dopants switching voltage (from empty to full) and the way the record is measured.

Keep both notebooks in the same folder and run Island1_output.ipynb. 
