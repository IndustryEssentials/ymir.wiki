English | [简体中文](https://github.com/IndustryEssentials/ymir/wiki/%E6%8C%87%E6%A0%87%E8%AF%B4%E6%98%8E)

mAP (mean Averaged Precision):In the field of target detection in machine learning, mAP is very important metric to measure the performance of target detection algorithms. In general, mAP is obtained by combining the average precision (AP) of all class detection in a combined weighted average.
There exist several ways to calculate mAP in general. YMIR provides a single-point calculation, meaning mAP under a specified IOU threshold (the IOU of the prediction and groundtruth is considered a positive sample if it is greater than this threshold). YMIR provides an interpolation calculation (a common evaluation criterion for target detection algorithms, i.e., a measure on the COCO dataset) as an average of multiple IOU thresholds mAP, meaning the average of the mAP under a total of 10 IOU thresholds at progressive increments of 0.05 from 0.5 to 0.95, which is a relatively more comprehensive evaluation criterion.
![image](https://user-images.githubusercontent.com/90443348/202125880-d18acb63-8ea1-4711-8635-be2552611a11.png)

PRcurve: In a machine learning binary classification problem, for example, logistic regression, the model first outputs the probability that the current sample belongs to a positive class, and then determines whether it is a positive class according to a specified threshold, which is usually 0.5 by default. However, we can still adjust this threshold to obtain better model prediction results. Thus, the precision and recall rates for different thresholds can be calculated and plotted as a curve called the Precision-Recall Curve (PR Curve). The PR Curve allows us to clearly observe the variation of the precision and recall rates and to choose a reasonable threshold value.
In general, as the recall rate increases, then the overall precision rate may tend to decrease. Thus, PRcurve well demonstrates the balance between precision and recall for different threshold values. At the same time, the ideal situation is that as the recall rate increases, the precision rate also gradually keeps increasing or stays the same.
![image](https://user-images.githubusercontent.com/90443348/202125963-cd467bc3-706f-48e8-b6e0-a236840b896d.png)

P@R: The precision rate corresponding to the specified recall on PRcurve, expressed as a specific point on PRcurve, generally counting all values where the recall is incremented by 5% from the set range.
![image](https://user-images.githubusercontent.com/90443348/202126240-3b11c934-ee96-45ae-b368-94e54a2fdcee.png)

R@P: The recall rate corresponding to the specified precision rate on the PRcurve, which is expressed as a specific point on the PRcurve, and generally counts all values of the precision rate incremented by 5% from the set range.
![image](https://user-images.githubusercontent.com/90443348/202126348-1866c5bf-a4d1-41c8-9e53-6f82e3516b71.png)
