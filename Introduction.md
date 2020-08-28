![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

<h2>The FoodEx2 system</h2>
EFSA has developed a standardised food classification and description system called FoodEx2 (version 2 of the EFSA Food classification and description system for exposure assessment).

The system consists of descriptions of a large number of individual food items aggregated into food groups and broader food categories in a hierarchical parent-child relationship.

Central to the system is a core list of food items or generic food descriptions that represent the minimum level of detail needed for intake or exposure assessments. More detailed terms can be found on the "extended list". A parent-child relationship exists between a core list food item and its related extended list food items. The terms of the core and extended list may be aggregated in different ways according to the needs of the different food safety domains.

The current version has seven hierarchies: five domain-specific and a general purpose one available for the users, and a service hierarchy for the management of the terminology. Facets are used to add further detail to the information provided by the food list term. Facets are collections of additional terms describing properties and aspects of foods from various perspectives.

EFSA has established a collaboration for the use of FoodeEx2 with several institutions. Among these, the Food and Agriculture Organisation (FAO) of the United Nations and the Friedman School of Nutrition Science and Policy at Tufts University.

Fur further information check the [EFSA data standardisation](https://www.efsa.europa.eu/en/data/data-standardisation) page.

<h2>Why FoodEx2 Smart Coding Application?</h2>
The FoodEx2 system, as briefly described above, contains a series of information and complications that requires some familiarity with it. This requires, most of the time, a certain amount of user experience in order to be able to code terms correctly. It is for this reason that EFSA, more specifically Data Unit, thought to create FoodEx2 Smart Coding Application (SCA). This new web platform aims to help data providers, especially the less experienced ones, to code in FoodEx2 according to a more user friendly approach. In fact, FoodEx2 SCA make use of artificial intelligence, more precisely Natural Language Processing (NLP) techniques, to analyze and then suggest the FoodEx2 codes that best fit a certain description of food and/or feed. This is possible thanks to the large amount of historical data, sent by the data providers and collected by EFSA. These data have been used to train the convolutional neural network [SpaCy]() models that are able, to create a probabilistic logic based on the description, in English, and through the similarity understand and hence suggest the most appropriate terms for the description given in input. In addition, since all the training dataset have been corrected by EFSA, all the models makes a generalisation on how the data providers usually submit data to efsa, implying that the code suggested are, implicitly, following the business rules (note that this is mostly valid for single term and not combination of baseterm and facets since this depends on the user's interaction). 

<p align="right">
   <a href="Requirements">Next</a>
</p>