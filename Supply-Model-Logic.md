# Supply Model Logic
## Total Potential Users
The model users limit the number of potential users of the system in multiple ways. First it determines  how many households are present in the study area. Out of those households it limits the users to household members above 10 years and below 80 years of age. Household users are then added to Service Provider users and Business users to determine the total potential users of the network. This treatment can result in an over-estimation of peak hour demand, as peak hour use profiles differ between service providers and business users. It may be corrected in the future.

## Number of Users Supported by the Solution
Access network capacity in the peak hour of the final year of network operation limits the number of users supported. Sometimes more capacity is built than users are covered, or more capacity is built than the total potential users available in the study area. The users supported by a solution is limited so that the number of users supported is the smallest of:

* Total potential users of the model area
* Users covered by the access network
* Users supported by the access network

## Backhaul Cost Calculations
For each location, the model looks at provisioned backhaul and builds a dictionary of backhaul details for later analysis and calculation.

In examining the backhaul per location, it first finds how many users each backhaul will support in the network’s final year of operation. Then it creates a list that will hold details of the OpEx charges per Mbps that that will accrue for each user assigned to the backhaul. This is calculated based on the  average monthly use of a user during the peak hour over each year of service operation.

The dictionary is then dumped into a pandas dataframe which is analysed to determine if enough backhaul has been provided to meet the number of users supported by the access network. If backhaul is underprovisioned, more of the cheapest available solution is added. Then users are distributed across the backhauls proportionally to capacity and a blended cost of backhaul OpEx per user is derived. From the sum of all backhauls installed a new backhaul CapEx figure is calculated. Then a new Backhaul OpEx figure is derived from the sum of the fixed monthly cost of the aggregate backhaul, and the blended cost of backhaul per user times the number of users supported.

## Access Technology Selection / User Assignment
When a service provider offers multiple technologies, we assume users choose the least expensive technology available. When a service provider builds more capacity than is required, we assign users to available technology capacity by filling the least expensive sectors first. The cost of sector capacity is calculated on a per-person basis, taking into account CapEx, its power utilisation over the period of operation given the local economy’s cost per kWh, and the cost of a CPE if required. As technologies with CPEs serve an entire household, that cost is split across household members for the purposes of this calculation.

## Customer Premises Equipment (CPE) Cost Assignment
When household-level connectivity is provided via fibre or fixed wireless, the cost of the user terminal needs to be added to the Capital Expenditure of the project. It’s not possible to do that accurately until after users are assigned to an Access technology. Once that assignment is made, the number of end users per sector is divided by the average number of users per household, then the cost of the required cpe is multiplied by the number of households covered. That figure is added to the location’s technology CapEx.

## Public Access Facility (PAF) Use
When a user selects PAF as a technology for use in the model, they’re prompted to enter the amount of use by each of three user profiles: non-subscribers, subscribers, and deterred users. The supply model can’t know the percent of users that will be assigned to each category, as these figures are calculated after the total solution cost is determined and its affordability assessed against the demand curve. Absent the exact breakdown the supply model takes the highest predicted use in hours of the three categories, and uses this to determine the loading on the PAF. The model  estimates that seats will be open 10 hours per day, six days per week, but occupied 50% of the time, allowing for 129 hours of PAF use per seat per month. For the demand model this figure is doubled to show true availability of seats.