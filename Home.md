
***
## _Global Warming_

#### Project: GW

### James, Jayr, Jeffrey and Donald

##### Info 201: Technical Foundations of Informatics
##### The Information School
##### University of Washington
##### Autumn 2019

### **1.0 Introduction**
1.1 **Problem Situation** Does global warming exist? How can we prove the existence of global warming? If global warming exists, is it really that big of an issue? The stakeholders of the issue of global warming are every one of us as we are all part of the ecosystem. We are the ones who are causing global warming and also the ones who are affected by global warming. 

1.2 **What is the problem** How has global warming affected the planet and how does affecting the planet lead to effects on us stakeholders? The problem we facing is that some of the people do not acknowledge the effects of global warming on us and we wish to address this problem by showing statistical changes that have undergone due to global warming. Other than that, we would like to remind our stakeholders of the seriousness of the issue. 

1.3 **Why does it matter** Global warming is a serious issue that requires our immediate attention.  Global warming is trapping more heat on the planet causing ice caps to melt, rising sea levels, which can pose risks to nature. This would cause a butterfly to occur, in which a chain of events would undergo that changes the ecosystem and create negative consequences to us humans. We wish the environment to be sustainable, making the world a better place for us and for our descendants.

1.4 **How will it be addressed?** We will analyze the data and figure out where most of the global warming is being caused and why.


### **2.0 Research Questions**
As discussed above, our problem mainly focuses on global warming, in which we wish to prove to people recognize the seriousness of the issue of global warming through the use of statistics. In order for our audience to realize the issue of global warming and whether or not they are the ones who are causing it, we raise the following research questions of:
1. Has global warming is becoming more apparent in recent years? 
2. Does global warming have a correlation with the advancement of humans?
The first question is used to prove under statistical evidence how global warming indeed exists and becomes more apparent in the past years. As for the second question, it is to find the main reason behind the increasing issue of global warming and discussing whether the reasons are caused by humans or natures of the world.

### **3.0 The data set(s)**
For the following project, we will be using two online accessible datasets. The first one measures the average temperature for different countries ranging from the years 1743 to 2013, which is published on Kaggle by the group Berkeley Earth. The file is originally used to investigate climate change. The variables that are mainly given in the file includes the date of recording the average temperature, the value of average temperature, the value of uncertainty for calculating average temperature and the country that the temperature is recorded. The first dataset has a total of 577,462 observations. 

The second one measures the carbon dioxide emissions for different countries ranging from the years of 1960 to 2014, which is published on Kaggle by a user named Boryana Aleksova, which uses the data to question who is responsible for global warming and investigating the impacts of countries on global warming. The variables that are given in the file includes country name & code, units & code of carbon dioxide measurement and the metric tons of carbon dioxide emitted per capita and per year. The file has a total of 264 observations because of the date of measuring carbon dioxide emission is a part of the variable.

### **4.0 Information Visualizations**
For the data visualization part, we plan to combine to process and combine the two datasets, forming a final dataset that has only the variables of year, country, average temperature and carbon dioxide emissions. We hope to form the correlation between carbon dioxide emission and the average temperature, as to present the issue of global warming. In order to present the correlation in a clear manner, we will firstly present a summary table of the data we have refined. Afterwards, we will be plotting two distinct graphs. 

One graph is an interactive map that shows the average temperature and carbon dioxide emission at each country of the map, in which a slider would be provided to adjust the year of average temperature and carbon dioxide emission value shown. As the year changes, the increase or decrease in average temperature and carbon dioxide would be represented by the colour or the size of the marker according to our given scale in order to show a clear representation of correlation across years.

One graph is an interactive graph that plots the average temperature at x-axis and the carbon dioxide emission at the y-axis, in which a line of regression would be plotted to show the correlation between the two variables as well. The interactive section would be allowing the users to make the decision of choosing which country they want to select for displaying the graph, allowing them to identify how global warming does not only apply for certain countries but happens to occur everywhere, as to show the seriousness of the issue.
### **5.0 Technical Description of Shiny Application**
Our shiny application contains a total of 6 pages, in which each page presents different sections of our project. The first page is an introduction that gives a brief insight into what our project is focusing on. The next page, we address the issue of Global Warming in more details and raise the two research questions we proposed in the 2.0 section of the report. On the third page, we show our summary table with the data visualizations as well as the data visualizing graphs. On the fourth page, we make our conclusions after the analysis of data, answering back to the research questions we proposed. On the fifth page, we address how we created this website through shiny as well as linking to this report. Lastly, the last page just gives some information about us. We load the data by using CSV files and we place the CSV files inside the data folder. The processed data file is saved separately as well, the same as for the R file for creating the shiny website. The DCF file is located in a separate folder that provides the settings for the shiny website, as well as providing the URL to accessing the shiny website.

### **6.0 Conclusion**
The strength of our project is data visualization. We believe the data visualization shows in a clear manner and answers to our research question, how the issue of global warming is getting more apparent as shown from the rising carbon dioxide emissions as well as the rising temperatures across all the countries. The weakness of our project is the limited datasets that we have. As most countries has its own four seasons across the year, some countries might have a drastic change in temperature while some might remain to have a similar temperature, in which this may affect the outcome as we only use one average temperature throughout the whole year, in which is calculated by finding the average for all the values. More importantly, by only using carbon dioxide emissions and average temperature as the two main variables for our data analysis, we believe it is not convincing enough as well. Instead of only focusing on carbon dioxide emissions and temperature, other variables such as sea level, other greenhouse gases can also be added as a variable to identify the seriousness of the global warming issue. 

Nonetheless, from this group project, we learned how to divide our roles. How one works on the technical report, the other works on shiny, data processing and other roles. Future projects that we can do would be extensions to this project by investigating sea levels, greenhouse gases and determine whether or not there is a correlation with global warming. A further extension to this project can be how global warming impacts the economy, which would directly alert the audience to make a change to improve the issue as affecting the economy has a direct impact on the audience.

### **Acknowledgements**
We would like to thank our teaching assistant Saurav Sawansukha for his assistance throughout our project.

### **References**
https://www.kaggle.com/berkeleyearth/climate-change-earth-surface-temperature-data
https://www.kaggle.com/catamount11/who-is-resposible-for-global-warming
### **Appendix 1: Data Dictionary**

### **Appendix 2: Reflections**
Donald: I learned in deeper depth on how to use shiny, leaflet, ggplot as well as data processing. I find it satisfying to see the data converted into the graphs that give clear representations, showing the correlations between data in the table. I am frustrated with some groupmates who do not do their work. If I am doing a similar project in the future, I would attempt to find datasets that can be more easily merged together and processed together as well as has more content. I believe the project has helped develop my identity for both a coder and a thinker, as I get to practice more with the language of R, having greater knowledge about each package, no matter it is creating websites for data, processing the data or graphing out the data. My thinking gets more sophisticated from analysing the data and explaining the correlations of data. Other than that, I believe training myself with these projects helps me to become an innovator in the future by practising how to write reports and analysing data.

### **Appendix 3: Use of Envisioning Cards**
The cards give me inspirations throughout the projects, such as the card of Environmental Sustainability led us to come up with the final topic of Global Warming. More importantly, the cards helped us with coming up a simplistic and sophisticated research question. The nice aesthetics of the cards also influenced us to design the data visualizations of graphs as well as the shiny website to have nice aesthetics as well.




### **Possible Data Sets**
1. [Global Land Temperatures](https://www.kaggle.com/berkeleyearth/climate-change-earth-surface-temperature-data#GlobalLandTemperaturesByCountry.csv)
2. [CO2 Emissions](https://www.kaggle.com/catamount11/who-is-resposible-for-global-warming#API_EN.ATM.CO2E.PC_DS2_en_csv_v2_10576797.csv)
### **Information Visualizations**
1. A plot of a scatter graph with sea level against time, then plotting a line of regression to show the relationship between the sea level against time. The trend in sea level would represent the issue of melting ice, which is a symptom of global warming.
2. [Image from Skeptical Science](https://skepticalscience.com/The-correlation-between-CO2-and-temperature.html)
![CO2 & Temperature](https://github.com/jamesswartwood/data-science-project-info-201/blob/master/images/CO2_Temp.png "CO2 & Temperature")

### **Teamwork Commitments**
a) Meet up at least once a week, preferably more. (i.e. Tuesday at 2:30-4:30)

b.1) Jeff: **_insert role here_**

b.2) Jayr: **_insert role here_**

b.3) James: **_insert role here_**

b.4) Donald: **_insert role here_**

c) We will communicate via Microsoft Teams if not available in person.

d) We will look over each other's work while communicating what is being changed and give each other feedback if possible.

### **Questions for Teaching Teams**

### **References**
***


