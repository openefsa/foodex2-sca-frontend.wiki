![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The home page of the FoodEx2 Smart Coding Application allows you to interact with the main components of the tool (check the related [page](https://github.com/openefsa/foodex2-sca-frontend#web-components) for further information on the various components).

<kbd>
   <img src="images/home/home.png">
</kbd>

More specifically in the Home page it is possible to write down the description, in English, of the food/feed that the user would like to encode during the sampling phase. Once the description has been inserted, in the _input-component_, click on the **GET CODE** button situated just aside it. 

<kbd>
   <img src="images/home/insert-free-text.png">
</kbd>
   
This, will make a call to the backend passing the description given in input and hence the models will return the terms which are more related with it. The FoodEx2 terms, returned, are than used on the home page to fill in the _baseterm-component_ and the _facet-component_.

Each term contains the following attributes:
* English name,
* FoodEx2 Code,
* Percentage of accuracy (over all terms),
* Category of apprtenence (only for facets).

The attributes of each term can be seen by overlaying the mouse on the specific term of interest.

<kbd>
   <img src="images/home/tag-hover.png">
</kbd>

_Please note that in order to see the term's attributes a compatible browser needs to be used. Check the [requirements](Requirements) page for further details._

Now it is possible to select/unselect the terms available on the list in order to get the most appropriate FoodEx2 final code. 

_Please note that the suggested codes may change over time after updating the data used for training the models on backend; therefore, the tool, has the sole purpose of simplifying and speeding up the coding process but is not able, at this stage, to make a correctness assessment of the final FoodEx2 code. In addition, it is the user's responsibility to provide an accurate description in order to obtain the most appropriate terms (a misspelled or a poorly/too accurate description may suggest terms not inherent to the context)._

When you select a base term, a _blue_ background color is applied to the tag. Instead, when you select a facet, a _green_ background color is chosen. Please note that, unlike facets, only a single base term can be selected. Each time an interaction with the base term and the facet components is performed, the underlying component, called _overview-component_, is updated showing the selections made. 

<kbd>
   <img src="images/home/overview-and-code-viewer.png">
</kbd>

_Please note that this component is very useful especially when making multiple facet selections through the various categories; this because to each facet tag it is also specified the category to which is applied._

Once you are satisfied with your selections, copy the final generated FoodEx2 code that can be submitted.

_Please note that, since the application is at an early stages of development, it is **strongly recommended** to check the terms generated with FoodEx2 SCA by using the [Interpreting and checking tool](https://github.com/openefsa/Interpreting-and-Checking-Tool/wiki)._

<p align="right">
   <a href="Settings-Page">Next</a>
</p>
<p align="right">
   <a href="How-to-use">Previous</a>
</p>