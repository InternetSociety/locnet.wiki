# Known Issues

## Network Scenarios with only Public Access Facilities
Many of the financial modelling calculations of the tool depend on the operating structure of a company or cooperative with staff who sell services with recurring monthly payments. Public Access Facilities like Internet cafés do not conform to this model, they expect people to pay cash for ad-hoc access for a few hours a month, when the facility is open and has capacity. A community network that includes only a Public Access Facility will show zero network adoption because a network hasn’t been built. It will show zero monthly ARPU (annual revenue per user) for all subscriber types, because there are no network charges. It will result in a negative EBIT and EBITDA as costs will always exceed revenue.

## The Impact of Competition
This tool assumes the community network is the only affordable connectivity option in the community. It is not designed to handle the impact of price competition. A network modelled with this tool funded and introduced into an area with competitive services is unlikely to have the financial sustainability predicted by the tool.

## Territories with Poor or Unusual Data
Smaller markets or those undergoing economic crises may have default data that’s either unavailable or falls out the normal ranges accepted by the model. In these cases, the application will ask users to verify any unusual data. It will flag the data by changing the colour of the input box to red. The box won’t change until the user enters the box with their cursor. It’s the intention that the user will correct the values as proceeding without correcting the data may lead to results that are not useful.