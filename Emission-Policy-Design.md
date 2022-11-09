## Summary 
This assignment involves students calculating the required emissions reduction to achieve a stated goal, performing forecasting tasks to determine the vehicle mix needed to achieve that goal, and designing an evidence-based incentive program.
## Description
The students are given tasks in a sequential, problem-solving manner to aid them in designing an incentive policy. Students are expected to complete the following tasks:
1.	Using the multinomial logit model specification, determine the current vehicle mix
2.	Calculate the total emissions from new car sales under the current vehicle mix
3.	Determine the total emissions goal needed to reduce CO<sub>2</sub> emissions by 10%
4.	Determine the market share of new electric vehicles needed to achieve this emission goal
5.	Design an incentive policy to achieve this goal 
	Hint: Use the MNL model to assist in the design
## Task 1: 
Recommended model:

U<sub>EV</sub>  = - 2.10 - 0.701 * _Price<sub>EV</sub>_ + 0.668 * _Range<sub>EV</sub>_   
U<sub>Gas</sub> = - 2.29 - 0.701 * _Price<sub>Gas</sub>_ + 0.054 * _MPG<sub>Gas</sub>_  

Assumed a single vehicle per powertrain type fleet:


Vehicle | Vehicle Price ($10000) | Fuel Economy (mpg) | Vehicle Range (100mi)
-- | -- | -- | --
Gasoline   Vehicle | 4 | 25 | 0
Electric   Vehicle | 6 | -- | 1.1



## Task 2:
For each vehicle type, students must calculate the expected annual emissions. The following are suggested assumptions:  
* 	Annual mileage: 12000 miles  
* 	Average fuel economy: 25 mpg (gasoline), 100 mpge (electric)  
* 	Emission rate: 8,887 CO<sub>2</sub>/gal (gasoline)  

The emission rate for electric vehicles will vary depending on the expected electricity emissions mix. Information on the emissions by state and segment can be found via the EIA website:  
* 	Access state-specific data from https://www.eia.gov/environment/emissions/state/. Find the state’s Electricity Profile and use the entry for Emissions – Carbon Dioxide. This will be the emission rate estimate for electric vehicles.  
Calculate the total emissions per vehicle by vehicle type in a manner similar to the following:

![image](https://user-images.githubusercontent.com/115498634/200948847-eeafc8b5-8387-4fa8-a482-003267a1dabc.png)
