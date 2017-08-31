# Overview    

 The dashboard is a newly implemented feature in the BAM application. The idea behind the dashboard is the user, upon login, will have a modularized view of what is happening in the their current batch or batches. In addition to providing the user with the name of his or her current batch and the start and end date, the dashboard also displays the duration of the current batch in many different ways, such as progression bars and the list of missed subtopics.   

# Dashboard per Role  

 The view of the dashboard will be slightly unique for each user based on his or her role. If the user is a trainer, the dashboard will additionally show a list of missed subtopics, as well as the list of associates in his or her's current batch. If the user was signed as an associate, he or she would see the trainer in the current batch as opposed to seeing the associates in the batch.   

# Potential Fixes   

 As of right now, if the trainer currently has zero missed subtopics, there is an angular ng-hide to hide the list of missed subtopics component; as well as an ng-hide to hide the 'associates in batch' component if there are no associates in the batch. Something to consider, instead of hiding the components, they could be kept on the screen and a 'N/A' can appear in those fields instead. Also the dashboard's endpoint, as you will see in the URL will be '/home'. This is something to keep in mind when you are looking through the 'ngRoute' Javascript file.  

# References  
 [[https://github.com/RevatureBAM/BAMPhoenix/blob/master/BAM/src/main/webapp/static/controller/dashboardController.js]]
 [[https://github.com/RevatureBAM/BAMPhoenix/blob/master/BAM/src/main/webapp/static/pages/dashboard.html]]
 [[https://github.com/RevatureBAM/BAMPhoenix/blob/master/BAM/src/main/webapp/static/css/dashboard.css]]