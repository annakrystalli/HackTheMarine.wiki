## Project origins and background

This project was started at the [**#HackTheMarine**]() hack and is planned to continue over the Sheffield R User group Biodiversity hack series. The JNCC [generate predicted habitat type maps]() using spatially extensive data on a limited number of physical characteristics. We want to try and incorporate the increasing number of available open biological marine UK data and modern species distribution modelling approaches to predictive habitat type models. We'll call it habitat distribution modelling (HDM).

***

### Habitat type Distribution Model

 We aim to bring together more data, particularly focussing on openDEFRA and NBN data, including biological data. The spatial coverage of biological will be the greater challenge to the spatial extent of model prediction. 

#### Data

##### Response:

JNCC habitat type maps

##### Predictors:

###### Habitat type species composition

We have a dataset detailing the average abundances of each species associated with each habitat type. We want to consider the best data and method to summarise the biological information across habitat types and even explore for structure and clustering of species across habitats. Ultimately we want to develop a method for incorporating habitat type community composition in the HDM.

We hope to use this to develop a new classifier of habitat type using machine learning techniques (most likely random forest).

***

### Probability Mapper

The output of the random forest will for each predicted pixel, a probability for each possible habitat type. So  we also want to build a visualisation tool to overlay the spatial distribution of ***probability*** of individual habitat types and explore the patterns of habitat type overlap.