## How to test Amp library features on Ahead when Pagebuilder is enabled ? 
* Find the Front End URL of the Pagebuilder Publisher and get to know the Publisher ID.
* Create staging PageBuilder account using the same publisher ID on PageBuilder Black knight. 
* After creating the account, collect the account's password from Kibana logs as mentioned in Black knight Pagebuilder.
* Go to MongoDB, connect to Pagebuilder staging instance. 
* Open configuration of the same publisher Id, edit/view the configuration, save and run. 
* Run TunnelBlick. 
* Check the configuration is updated in this API https://pagebuilder.staging.quintype.com/api/v1/accounts/<-publisher-id->/config
* Deploy branch on Madrid Blackknight. 
* Open the FrontEnd URL of the same publisher ID and check for the changes. 

### Example : 
* **Front End URL :** https://ace-web.qtstage.io
* **Bold instance :** https://ace.staging.quintype.com/workspace/all
* **Publisher Id :** 97
* **Page Builder Account ID :** 97
* **Page builder Staging API for this instance :** https://pagebuilder.staging.quintype.com/api/v1/accounts/97/config
