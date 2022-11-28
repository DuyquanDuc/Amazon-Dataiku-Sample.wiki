# Phase 1: Business and Data Understanding


<br />

 
  **Business and Data Understanding** 
 -Within the first week, our mission is to understand the given data and do Exploratory Data Analysis in order to gain more actionable insight into phase  .After conducting statistical tests and drawing conclusion based on multiple graphs we found:
 
**1. Univariate, Bivariate analysis**
 
  _How data within each columns distributed, basic stats description like min, max, median, quantile table, etc...
  ---> Finding out outliers, NaN, Empty data, and decoding decoded column._ 
  
 How each column related to targeted predicting variable ---> Recognizing patterns in order to manipulate algorithm parameter later in modelling phase_ 
 ![Uni](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/311289922_805284987215300_5962042893079642993_n.png?_nc_cat=104&ccb=1-7&_nc_sid=ae9488&_nc_ohc=CTKtRnoXjVsAX-QTBFo&_nc_ht=scontent-nrt1-1.xx&oh=03_AdQ6mjlS7ZDJNYu_JoFENaFn0YQyD9x5-8UpUSPnDSaaEw&oe=63983689)
 As we can see: Age, Vehicle conditions, Weather, Order type, and Distance are quite equally distribute. While ratings, vehicles type, time taken, Road traffic is quite skewed. We should pay particular attention to the skewed features. It may profoundly affect the model result later.
  
 **2 .Fit Distribution on Targeted Predicting variable( **Time taken** )**
 
  _What kind of distribution data column Time taken belongs to, in this case Weibull and Lognormal Distribution are better fit than the normal distribution. ---> which mean data prediction will have a higher probability to be skewed to the left._ 
  ![Fit](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/314734827_645739710379111_473220374110475634_n.png?_nc_cat=110&ccb=1-7&_nc_sid=ae9488&_nc_ohc=7iRO8OMw8ekAX_6ZYMt&_nc_ht=scontent-nrt1-1.xx&oh=03_AdR2NiCZqBcWjopgSDp18lXMlEWXoc6mPbFXshcEzW8b0A&oe=63983681)
 
 **3 .Pearson Correlation Matrix**
 
  _How strong each collumns in the dataset correlate with each others._    _---> Which features have a stronger correlation to the target variable_ 
  ![Pearson Cormax](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/312087300_430259462609482_2653209395833086402_n.png?_nc_cat=101&ccb=1-7&_nc_sid=ae9488&_nc_ohc=_exXGXCsVEYAX9GLyYk&_nc_ht=scontent-nrt1-1.xx&oh=03_AdQdtzVghSN84LY2W7x0s3OTvceXv45YJ-RmFrVRNc9gwg&oe=6398356D)
  As we see, each features have a low correlation with each others which is good because that prove these features are useful in their own way. On the other hand, they all have a weak correlation with the targeted variables.
  
 ** 4. Visualization between 3 and more features.**
  
   -Visualization show that there are some weird distribution in the distance variable. They should be continuous but when visualized they looked like that of categorical.
   
   -On a different note, Feature like Festival, Multiple Delivery, Ratings, and  Age have distinct characteristics that can be important in the next phase. For example, If Example is YES then time taken gonna be likely higher than 40, if  multiple delivery is 3 then time taken is highly gonna be around 50. Rating  over 4.5 performed much better when the lower rating perform quite similarly. The higher the age the longer time it take to complete an order, however with only a small margin.
   
  -One surprise is that Traffic Density seems to have less affect that we anticipated. They are quite similarly distributed with the only exception of when traffic equals HIGH.
   
![Visual](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/310464619_873746510293940_2021114280177600093_n.png?_nc_cat=102&ccb=1-7&_nc_sid=ae9488&_nc_ohc=L8dDF2PDyYoAX8Z2ZGc&_nc_ht=scontent-nrt1-1.xx&oh=03_AdR9oeIifC2afEx2yXNlXE70vGVDKQxeQ7IbvfXR7Mo3Fw&oe=639ABC9E)
 
# Phase 2: Data Preparation


<br />


 
  **Data Preparation** 
 -Data understanding involves accessing the data and exploring it using tables and graphics that can be organized in Dataiku. After determining the quality of the data. The results of these steps in the project documentation are:
 
 **1. Select and clean data**
 
  _From the result of the 1st phase, Identify the required cleaning action that includes<br />
  ---> Separating out outliers (1)<br />
  ---> Deleting NaN, Empty data<br />
  ---> Decoding multiple decoded columns<br />
  ---> Reformat time recorded inconsistency
<br/>

  ![Uni1](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/312204298_1298718974221041_6830505191855202880_n.png?_nc_cat=103&ccb=1-7&_nc_sid=ae9488&_nc_ohc=VQPGQS-JJdUAX_0Vh2_&_nc_ht=scontent-nrt1-1.xx&oh=03_AdTPYIlShVWzyp1jgImb0VwbsAPhLZLQ-FyMXw9iPTsLDg&oe=639E7549)
  (1)From separating outlier and examining these data my finding is that: Most of the outlier resides in columns Age and Distance. With Distance being the most noticeable as these outlier can surpass thousands of kilometer delivery in just within an hour, which does not make sense and served to be deleted. Age column outlier mostly is 0, so the most logical assumption is that they dont have the info on that person age, and my solution is to also delete that. Overall, total rows deleted was 336.
 
**2. Features Engineering**

  _From the result of the 1st phase, Identify the required features engineering acts that include:<br />
  ---> Converting Longitude, Latitude into Geo point data ---> According to the visualized map there are 21 cities in total, so use clustering algorithm to classify them then handpick error data<br />
  ---> Calculating the distance between Restaurants and Delivery point<br />
  ---> Calculate Time Duration, how long does it take from when the order was placed till the order picked up<br />
  ---> Normalizing the time taken to the scale of 5 for later use<br />

  ![Uni2](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/313478389_1146335466088478_922141079523269372_n.png?_nc_cat=103&ccb=1-7&_nc_sid=ae9488&_nc_ohc=vLDMOcTporwAX-pxtZw&_nc_ht=scontent-nrt1-1.xx&oh=03_AdSLKCiz-Km9NRC0zzz5qevTyBAfxvwvDnAsxgx52atsIA&oe=639E588E)
<br />
 **3 . Reformatting the test set**
<br />
  _Applied the same process into the test set to synchronize for scoring later
 <br />
**4. Revisiting all the first phase steps for the new cleaned set of data**
![Viz2](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/313919652_685178979641635_2942568277849960409_n.png?_nc_cat=107&ccb=1-7&_nc_sid=ae9488&_nc_ohc=lPE8KFqpTrkAX_3Mmvn&_nc_ht=scontent-nrt1-1.xx&oh=03_AdSqH4x7RL5ko6shMXt2GR8ripKCtGqDmA7-YxoEU5H7RQ&oe=63A2AFAC)
<br />
 _From the result of the clustering using k-mean interactive clustering algorithm, the Geolocation is divided into 22 clusters with little to no errors.
<br />
_From the Histogram we also can see clearly that the pick up time are not normally distributed, this is later discovered that there is an error in the time format.<br />
  ---> The result after fixing the wrong format time duration can be seen in the EDA2 slides.
<br />
 ![scatterplot 1](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/313200258_839337953782502_7085234677163622321_n.png?_nc_cat=101&ccb=1-7&_nc_sid=ae9488&_nc_ohc=Oe3-opuBv_sAX82kbus&_nc_ht=scontent-nrt1-1.xx&oh=03_AdQOOXlqgf3JvEfGb7nWLd0nSsH6gmrRNf-kNW31DMgY5g&oe=63A2AF58)
<br />
_From the Scatter plot we can see the data is now normally distributed and valid, this suggested that all the cities may have the same patterns.<br />


# Phase 3: Modelling

**I. Overview modelling - Baseline model**


**1. I tried to run multiple baseline models using XG boost, Random Forest, Ridge Regression etc…**
   -----> 	Result: Highest R2 Score is 0.76
After that I tried digging deeper by looking at the partial independence of the predicted data and found out some abnormalities:
- Multiple Delivery is 3 should make the delivery time longer but the correlation is -0.228. (This is the reason why lots of instances predicted wrong because if it is 2 the correlation is positive 7)
- Delivery Person Rating correlation peaked at 4.5 then drastically drop ( What is the reason behind this, Im investigating).
Individual Explanation also gave unlikely answers. With the less suspicious feature being the most influencing on prediction


**2. I try tuning difference algorithm parameter:**
- Increased number of tree to 10000
- Increased max depth to 50
- Tried out different learning rates: 0.01, 0.1, 0.5
- Tried out different combinations of parameter
<br />

**3. Analyzing errors**

<br />
- I split the error belong to the 3th standard deviation, which is > 2.5, and < 2.75
- I visualize the relationship among features and the errors
- I tried to learn the error pattern using another algorithm<br />
------> Almost no Pattern
<br />
------> I came to a conclusion that:
<br />
- There are no pattern on the error set
- Have to go back with the feature engineering and feature selection to improve the model.<br />
- Try ensembles with different models with different combinations of features.<br />

# Phase 4: Evaluating

[Experiments Documentation](https://docs.google.com/document/d/1-uZoOAvxE9xRnk48K0W5kSgSl6faMrdaZpA4Ty2i8fA/edit?usp=sharing)
 
 
 
 

 
 
