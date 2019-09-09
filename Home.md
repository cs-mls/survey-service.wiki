# Survey Service Case Study

Survey service developed as backend Service consists of API's for creating survey, submitting survey and analyzing survey.

This service is developed following micro service architecture. with following services
* Survey Service :
** Function : provides API's to create/update survey, and also to add/remove/update questions and answers.
** Note: Survey service will be primarily used by users/customers who want to create surveys. hence this service can be isolated from submission and analysis operation