**Precision and Recall**

Suppose in a village of 100 people, 30 people got infested with a rare virus, which starts showing visible signs in a month. You are a clinician and you decided to use a detector to identify infested people before it’s too late. Your device detected that 40 out of 100 people were infested with virus (Detected Positive). Your findings now mapped with actual cases as follows:

![recall_precision_matrix](https://github.com/shvmshukla/technical_articles/blob/master/matrix%20recall.png)

Precision and Recall of your detector can be understood by answering following questions.

**Recall:** _What percentage of people actually infested with virus were detected correctly using your device? = 20/ 30 or 66.67%_

**Precision:** _What percentage of people detected positive using your device were actually infested with virus? = 20/ 40 or 50.00%_

----------------------------------------------------------------------------------------------------------------

Precision is to measure the quality of our predictions only based on what our predictor claims to be positive (regardless of all it might miss):

`(All we predicted correctly)/(All we predicted, correctly or wrongly)`

However, Recall is to measure such quality with respect to the mistakes we did (what should have been predicted as positive but we flagged as negative ):

`(All we predicted correctly)/(All we should have predicted)`

**Example. (Why Recall is important)** Suppose we have a weather forecasting device; to predict rainy days. If this device has a high precision, it means when it says “it is going to rain”, we can trust it. But this doesn’t give us any information about all the times it says “it is not going to rain”! If the false claims is going to be costly for our business, then we might want to ask about the number of times this device misses a rainy day.

**Why precision is important then?** Imagine our device is so stupid that it ALWAYS claims that “tomorrow is going to rain”! Then, surprisingly, it is not going to mis-predict one single rainy day! That means: Recall = 100%! Should I conclude that this is a perfect device? No, I should ask for precision now.

----------------------------------------------------------------------------------------------------------------
**F-Measure** = Harmonic mean of Precision and Recall
              
               = 2*(precision * recall)/(precision + recall)