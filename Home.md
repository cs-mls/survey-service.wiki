# Survey Service Case Study

Survey service developed as backend Service consists of API's for creating survey, submitting survey and analyzing survey.

This service is developed following micro service architecture. with following services :

* Survey Service :
  * **Link** : [Survey Service Repo](https://github.com/MLS-CS/survey-service)
  * **Function** : provides API's to create/update survey, and also to add/remove/update questions and answers.
  * **Note** : Survey service will be primarily used by users/customers who want to create surveys. Hence this service can be isolated from submission and analysis operation.
  
* Survey Submission Service :
  * **Link** : [Survey Submission Service Repo](https://github.com/MLS-CS/survey-submission-service)
  * **Function** : provides API's to submit the survey.
  * **Note** : Survey submission service will be consumed by users to provide answers to the surveys. It can be dependent on survey service for fetching survey information, but works independent of analysis service.

* Survey Analysis Service :
  * **Link** : [Survey Analysis Service Repo](https://github.com/MLS-CS/survey-analysis-service)
  * **Function** : provides API's to analyse the survey.
  * **Note** : Survey analysis service will be consumed by admins/customers to analyse the submitted surveys. It can be dependent on survey service for fetching/validating survey information , but works independent of submission service.

* Survey Service Diagram

![](https://www.plantuml.com/plantuml/img/TP312i8m38RlUOgymF3UWsmCV86oatYeQv12MoLD1qDyTxiL1Glcaf3l__D3-YI69GSF84uyeSwyq8gQU74p0J3DOkAja1CPoKm9du2bpYEN1U41fuVTXkgyLAZpDJZvtGtH-3LzXGWl03Nc9FT0h41DQM-33IugW0_1hZl-JzjCLT54xcSgQOARootjAThoa3S0)