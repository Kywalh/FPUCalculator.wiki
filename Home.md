
[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=GAPU99RTXJ6EW)

# Welcome to the FPUCalculator wiki!


This calculator aims to help Diabetic Type 1 (**DT1**) to manage their diabetes in a better way when having high fat and high protein meals.
Indeed, for DT1 having these types of meals, an increase of Blood Glucose (**BG**) is seen several hours after the meal and this raise comes from the decay of fat and proteins.

Based on the WPTS methodology developped by the "Warsaw Pump Therapy School" (WPTS), the calculator transforms the fat and protein into equivalent carbs and defines a duration for which they will act.
The WPTS publication can be find here : https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2901033/

The overall principle is based on the transformation of fat and protein quantities into equivalent carbs quantities with the statement that each 10kcal gives an equivalent of 1g of carbs. The contribution is different between fat and protein since 1g of fat gives 9kcal and 1g of protein gives 4kcal.

As a consequence, the equivalent carbs is given by : 

**FPU = ( 9 x FAT[g] + 4 x PROTEIN[g] ) / 10**

Once calculated, the FPU (equivalent carbs coming from Fat and Proteins) can be taken into account for the insulin dosing introducing the Carb Ratio (CR) that defines how much insulin per g a DT1 person needs to inject.
This insulin shall be injected as a Square Wave bolus (or equivalent additional basal rate) over a period of time defined by the following table:

* FPU < 1  : 3 hours
* FPU < 2  : 4 hours
* FPU < 3  : 5 hours
* FPU >= 3 : 8 hours

On top of the FPU, the normal carbs shall be taken into account also using a normal bolus shape.

As a consequence, the result of normal carbs and FPU is a Dual Wave bolus with a normal bolus (N-W) for Carbs and a S-W bolus for FPU.

![https://www.sciencedirect.com/science/article/pii/S0095454307000656](https://github.com/Kywalh/FPUCalculator/blob/master/Bolus-types.jpg)


Below is the main screen of the application:

![FPU Calculator main screen](https://github.com/Kywalh/FPUCalculator/blob/master/FPU_mainscreen.png)


**Important notes:**
* If CR is left empty, the default value will be 255 for safety reasons
* This methodology has been established and published for kids and teenagers

