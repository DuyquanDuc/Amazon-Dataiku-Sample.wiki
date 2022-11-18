# Phase 1: Business and Data Understanding


<br />


 **Project Goal** 

 _ The goal of the project is to predict the time consumption of each orders received by Amazon. The original data is from more than 40 Indian order sites_ .

<marquee direction="right">&lt;&gt;&lt;&nbsp;&hellip;</marquee>



 **Timeline** <br />
 [<iframe src="https://docs.google.com/spreadsheets/d/e/2PACX-1vSFFQnve7bOFshpKcuaRNXi-VYmKFjdaQEF3TzCNAIX_ofCLHYWco78GqHA-8AneU3-UAo5EMbmVy3A/pubhtml?widget=true&amp;headers=false"></iframe>](https://docs.google.com/spreadsheets/d/e/2PACX-1vSFFQnve7bOFshpKcuaRNXi-VYmKFjdaQEF3TzCNAIX_ofCLHYWco78GqHA-8AneU3-UAo5EMbmVy3A/pubhtml)
 
 <marquee direction="right">&lt;&gt;&lt;&nbsp;&hellip;</marquee>
 
  **Task 1: Business and Data Understanding.** 
 -Within the first week, our mission is to understand the given data and do Exploratory Data Analysis in order to gain more actionable insight into phase 2. After conducting statistical tests and drawing conclusion based on multiple graphs we found:
 
 1. Univariate, Bivariate analysis
 
  _How data within each columns distributed, basic stats description like min, max, meadian, quantile table, etc...
  ---> Finding out outliers, NaN, Empty data, and decoding decoded column._ 
  
 How each column related to targeted predicting variable ---> Recognizing patterns in order to manipulate algorithm parameter later in modelling phase_ 
 ![Uni](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/311289922_805284987215300_5962042893079642993_n.png?_nc_cat=104&ccb=1-7&_nc_sid=ae9488&_nc_ohc=CTKtRnoXjVsAX-QTBFo&_nc_ht=scontent-nrt1-1.xx&oh=03_AdQ6mjlS7ZDJNYu_JoFENaFn0YQyD9x5-8UpUSPnDSaaEw&oe=63983689)
 As we can see: Age, Vehicle conditions, Weather, Order type, and Distance are quite equally distribute. While ratings, vehicles type, time taken, Road traffic is quite skewed. We should pay particular attention to the skewed features. It may profoundly affect the model result later.
  
 2 .Fit Distribution on Targeted Predicting variable( **Time taken** )
 
  _What kind of distribution data column Time taken belongs to, in this case Weibull and Lognormal Distribution are better fit than the normal distribution. ---> which mean data prediction will have a higher probability to be skewed to the left._ 
  ![Fit](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/314734827_645739710379111_473220374110475634_n.png?_nc_cat=110&ccb=1-7&_nc_sid=ae9488&_nc_ohc=7iRO8OMw8ekAX_6ZYMt&_nc_ht=scontent-nrt1-1.xx&oh=03_AdR2NiCZqBcWjopgSDp18lXMlEWXoc6mPbFXshcEzW8b0A&oe=63983681)
 
 3 .Pearson Correlation Matrix
 
  _How strong each collumns in the dataset correlate with each others._    _---> Which features have a stronger correlation to the target variable_ 
  ![Pearson Cormax](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/312087300_430259462609482_2653209395833086402_n.png?_nc_cat=101&ccb=1-7&_nc_sid=ae9488&_nc_ohc=_exXGXCsVEYAX9GLyYk&_nc_ht=scontent-nrt1-1.xx&oh=03_AdQdtzVghSN84LY2W7x0s3OTvceXv45YJ-RmFrVRNc9gwg&oe=6398356D)
  As we see, each features have a low correlation with each others which is good because that prove these features are useful in their own way. On the other hand, they all have a weak correlation with the targeted variables.
  
  4. Visualization between 3 and more features.
  
   -Visualization show that there are some weird distribution in the distance variable. They should be continuous but when visualized they looked like that of categorical.
   
   -On a different note, Feature like Festival, Multiple Delivery, Ratings, and  Age have distinct characteristics that can be important in the next phase. For example, If Example is YES then time taken gonna be likely higher than 40, if  multiple delivery is 3 then time taken is highly gonna be around 50. Rating  over 4.5 performed much better when the lower rating perform quite similarly. The higher the age the longer time it take to complete an order, however with only a small margin.
   
  -One suprise is that Traffic Density seems to have less affect that we anticipated. They are quite similarly distributed with the only exception of when traffic equals HIGH.
   
![Visual](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/310464619_873746510293940_2021114280177600093_n.png?_nc_cat=102&ccb=1-7&_nc_sid=ae9488&_nc_ohc=L8dDF2PDyYoAX8Z2ZGc&_nc_ht=scontent-nrt1-1.xx&oh=03_AdR9oeIifC2afEx2yXNlXE70vGVDKQxeQ7IbvfXR7Mo3Fw&oe=639ABC9E)
 
# Phase 2: Data Preparation


<br />


 **Project Goal** 
 _ The goal of the project is to predict the time consumption of each orders received by Amazon. The original data is from more than 40 Indian order sites_ .

<marquee direction="right">&lt;&gt;&lt;&nbsp;&hellip;</marquee>



 **Timeline** 
 ![Plan](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/311938306_878286946498833_2312207955826182651_n.png?_nc_cat=107&ccb=1-7&_nc_sid=ae9488&_nc_ohc=auZQDBKNtrsAX-j5hLe&_nc_ht=scontent-nrt1-1.xx&oh=03_AdSMWxHSeVQW8FKkDcAlLI5KygjsnUwGfYd10ANppFkDAg&oe=63982385)
 
 <marquee direction="right">&lt;&gt;&lt;&nbsp;&hellip;</marquee>
 
  **Task 1: Business and Data Understanding.** 
 -Within the first week, our mission is to understand the given data and do Exploratory Data Analysis in order to gain more actionable insight into phase 2. After conducting statistical tests and drawing conclusion based on multiple graphs we found:
 
 1. Univariate, Bivariate analysis
 
  _How data within each columns distributed, basic stats description like min, max, meadian, quantile table, etc...
  ---> Finding out outliers, NaN, Empty data, and decoding decoded column._ 
  
 How each column related to targeted predicting variable ---> Recognizing patterns in order to manipulate algorithm parameter later in modelling phase_ 
 ![Uni](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/311289922_805284987215300_5962042893079642993_n.png?_nc_cat=104&ccb=1-7&_nc_sid=ae9488&_nc_ohc=CTKtRnoXjVsAX-QTBFo&_nc_ht=scontent-nrt1-1.xx&oh=03_AdQ6mjlS7ZDJNYu_JoFENaFn0YQyD9x5-8UpUSPnDSaaEw&oe=63983689)
 As we can see: Age, Vehicle conditions, Weather, Order type, and Distance are quite equally distribute. While ratings, vehicles type, time taken, Road traffic is quite skewed. We should pay particular attention to the skewed features. It may profoundly affect the model result later.
  
 2 .Fit Distribution on Targeted Predicting variable( **Time taken** )
 
  _What kind of distribution data column Time taken belongs to, in this case Weibull and Lognormal Distribution are better fit than the normal distribution. ---> which mean data prediction will have a higher probability to be skewed to the left._ 
  ![Fit](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/314734827_645739710379111_473220374110475634_n.png?_nc_cat=110&ccb=1-7&_nc_sid=ae9488&_nc_ohc=7iRO8OMw8ekAX_6ZYMt&_nc_ht=scontent-nrt1-1.xx&oh=03_AdR2NiCZqBcWjopgSDp18lXMlEWXoc6mPbFXshcEzW8b0A&oe=63983681)
 
 3 .Pearson Correlation Matrix
 
  _How strong each collumns in the dataset correlate with each others._    _---> Which features have a stronger correlation to the target variable_ 
  ![Pearson Cormax](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/312087300_430259462609482_2653209395833086402_n.png?_nc_cat=101&ccb=1-7&_nc_sid=ae9488&_nc_ohc=_exXGXCsVEYAX9GLyYk&_nc_ht=scontent-nrt1-1.xx&oh=03_AdQdtzVghSN84LY2W7x0s3OTvceXv45YJ-RmFrVRNc9gwg&oe=6398356D)
  As we see, each features have a low correlation with each others which is good because that prove these features are useful in their own way. On the other hand, they all have a weak correlation with the targeted variables.
  
  4. Visualization between 3 and more features.
  
   -Visualization show that there are some weird distribution in the distance variable. They should be continuous but when visualized they looked like that of categorical.
   
   -On a different note, Feature like Festival, Multiple Delivery, Ratings, and  Age have distinct characteristics that can be important in the next phase. For example, If Example is YES then time taken gonna be likely higher than 40, if  multiple delivery is 3 then time taken is highly gonna be around 50. Rating  over 4.5 performed much better when the lower rating perform quite similarly. The higher the age the longer time it take to complete an order, however with only a small margin.
   
  -One suprise is that Traffic Density seems to have less affect that we anticipated. They are quite similarly distributed with the only exception of when traffic equals HIGH.
   
![Visual](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.15752-9/310464619_873746510293940_2021114280177600093_n.png?_nc_cat=102&ccb=1-7&_nc_sid=ae9488&_nc_ohc=L8dDF2PDyYoAX8Z2ZGc&_nc_ht=scontent-nrt1-1.xx&oh=03_AdR9oeIifC2afEx2yXNlXE70vGVDKQxeQ7IbvfXR7Mo3Fw&oe=639ABC9E)
 
 
 
 

 
 
