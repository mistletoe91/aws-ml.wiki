Integrating AWS Machine Learning with Retail Website
This assignment is developed to demonstrate how Amazon AI can be used to predict customer behavior and can be integrated in any typical retail based CMS system to display most appropriate marketing campaign based on probability and predictions.

Background 
An ABC Corporation (Retail Company) has a CMS system implemented which is used by their customers to buy products. Customers are often prompted with different marketing campaigns through banners, slideshow, carousel, related items etc. while they are browsing the website. However, the click-through-rate and conversation rate from these campaigns (on company`s website) is pretty low even though customer are very loyal and have registered account (means the CMS system “know” customer quite well before making purchase). 
Since the conversation rate is very low from the marketing banners shown on the website, business acknowledge the fact that different targeted ads should be shown to different set of customers. Example, A mechanic is more likely to buy car related products, a student is more likely to get school related stuff etc. 
Problem

Even though CMS system has capability to show targeted advertising and banners based on customer profile, the system is not “intelligent” enough considering amount of data (large amount of data in GBs), algorithms it need to evaluate and predict customer behavior. Business feel the need to use industry best practices when it comes to AI and thus want to use marketing leading tech e.g. Amazon machine learning (ML) to find out whether customer will be interested in particular campaign or not.

Requirements 
The overall requirements are very clear and simple. Business wants to feed customer profiles to Amazon AI machine learning system and use Amazon ML model to generate predictions. Following is a list of main requirements  

Requirements
* Create a batch process to export customer profiles to Amazon S3 (storage) periodically (Nightly)
* Business create UL model to define thresholds, false negative and other prediction parameters 
* When customer logs in retail website, a prediction is made real time through Amazon machine learning module
* Based on prediction, appropriate marketing campaign should be picked up from database and shown to customer
 
Future State Architecture
Following diagram shows overall architecture of the integration project between Amazon Machine Learning Module (AI) and retail website. 
 
•	Customer profile data is being sent from Main CMS system to Amazon S3 through SFTP by nightly cron jobs
•	Business create business rules by configuring Amazon AI ML model (Machine Learning Module)
•	Once user (registered end user) login retail website, CMS system create a AJAX call (real time call) to Amazon ML to find out which of the stored marketing campaign best suit logged in user and display the appropriate banner/ads to end user. 

Completion Criteria
The end solution should fulfill its obligations to the requirements and following completion criteria
•	All the above business and technical requirements should be implemented
•	Nightly batch jobs should be “delta load” instead of full load to avoid lengthy upload time.
•	Marketing campaigns and business rules (ML configuration) should be fully defined to avoid any “gaps”. i.e. 

Marketing campaign data should be synced with amazon AI ML on regular bases.
•	Response time for Ajax Calls should be low according to industry standards to provide best customer experience
