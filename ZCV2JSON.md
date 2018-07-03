# zc-api

## Service URL's and Input-Output Json's.
### DATASET

***
* Service 	   : **Create DataSet**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/application/module/dataset/<moduleUid> `
* URL     	   : /application/module/dataset/{moduleUid}
* Method  	   : POST
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/dataset-creation-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/dataset-creation-response.json)
***

* Service 	   : **Update DataSet**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/application/module/dataset/<moduleUid>` 
* URL     	   : /application/module/dataset/{moduleUid}
* Method  	   : PUT
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/dataset-update-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/dataset-update-response.json)
***

* Service 	   : **List DataSet**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/application/module/dataset/<moduleUid> `
* URL     	   : /application/module/dataset/{moduleUid}
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/dataset-list-response.json)
***

* Service 	 : **Single DataSet**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/application/module/dataset/<moduleUid>` 
* URL     	 : /application/module/dataset/{moduleUid}/{uid}
* Method  	 : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/single-dataset-response.json)
***

* Service 	   : **Status update DataSet**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/application/module/dataset/<moduleUid>/status` 
* URL     	   : /application/module/dataset/{moduleUid}/status
* Method  	   : PUT
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/dataset-status-update-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/dataset-status-update-response.json)
***

* Service 	 : **Soft Delete DataSet**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/application/module/dataset/<moduleUid>/<ids> `
* URL     	 : /application/module/dataset/{moduleUid}/?ids
* Method  	 : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/soft-delete-dataset-response.json)
***

* Service 	   : **Undo Delete DataSet**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/application/module/dataset/<moduleUid>/<id>` 
* URL     	   : /application/module/dataset/{moduleUid}/undoDelete?id
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/undo-soft-delete-dataset-response.json)
***

* Service 	   : **Hard Delete DataSet**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/application/module/dataset/<moduleUid>/hardDelete/<id>`
* URL     	   : /application/module/dataset/{moduleUid}/hardDelete?id
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/apps/dataset/hard-delete-dataset-response.json)
***						

### CURRENCY

***

* Service 	   : **Create Currency**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/currecny`
* URL     	   : /currency
* Method  	   : POST
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-creation-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-creation-response.json)
***

* Service 	   : **Update Currency**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/currency`
* URL     	   : /currency
* Method  	   : PUT
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-updation-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-updation-response.json)
***

* Service 	   : **List Currency**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/currency`
* URL     	   : /currency
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-list-response.json)
***

* Service 	   : **Single Currency**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/currency/<uid>`
* URL     	   : /currency/{uid}
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/single-currency-response.json)
***

* Service 	   : **Currency Status Update**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/currency/status`
* URL     	   : /currency/status
* Method  	   : PUT
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-status-update-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-status-update-response.json)
***

* Service 	   : **Soft Delete Currency**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/currency/delete?<ids>`
* URL     	   : /currency/delete?ids=
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-soft-delete-response.json)
***

* Service 	   : **Undo Soft Delete Currency**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/currency/undoDelete?<id>`
* URL     	   : /currency/undoDelete?id=
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-undo-soft-delete-response.json)
***

* Service 	   : **Undo Soft Delete Currency**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/currency/hardDelete?<id>`
* URL     	   : /currency/hardDelete?id=
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/currency/currency-hard-delte-response.json)
***

### COUNTRY

***

* Service 	   : **Create Country**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/country`
* URL     	   : /country
* Method  	   : POST
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/country/country-creation-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/country/country-creation-response.json)
***

* Service 	   : **Update Country**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/country`
* URL     	   : /country
* Method  	   : PUT
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/country/country-updation-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/country/country-updation-response.json)
***

* Service 	   : **List Country**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/country`
* URL     	   : /country
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/country/country-list-response.json)
***

* Service 	   : **Get Single Country**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/country/<uid>`
* URL     	   : /country/{uid}
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/country/country-list-response.json)
***

* Service 	   : **Soft Delete Country**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/country/?<ids>`
* URL     	   : /country/?ids=
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/country/country-soft-delete-response.json)
***

* Service 	   : **Undo Soft Delete Country**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/country/undoDelete?<id>`
* URL     	   : /country/undoDelete?id=
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/country/country-undo-soft-delete-response.json)
***

* Service 	   : **Hard Delete Country**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/country/hardDelete?<id>`
* URL     	   : /country/hardDelete?id=
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop/src/resources/zc/admin/master/country/country-hard-delete-response.json)

***
### Pick List

***

* Service 	   : **Create Pick List**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist `
* URL     	   : /picklist
* Method  	   : POST
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-creation-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-creation-response.json)
***

* Service 	   : **Update Pick List**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist `
* URL     	   : /picklist
* Method  	   : PUT
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-updation-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-updation-response.json)
***

* Service 	   : **List of Pick List**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist `
* URL     	   : /picklist
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-list-response.json)
***
																				
* Service 	   : **Single Pick List**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist/<uid>`
* URL     	   : /picklist/{uid}
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/single-pick-list-response.json)
***

* Service 	   : **Pick List Status Update**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist/status `
* URL     	   : /picklist/status
* Method  	   : PUT
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-status-update-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-status-update-response.json)
***
																		
* Service 	   : **Pick List Soft Delete**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist/delete?<ids>`
* URL     	   : /picklist/delete
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-soft-delete-response.json)
***
																				
* Service 	   : **Undo Delete Pick List** 
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist/undoDelete?<id>`
* URL     	   : /picklist/undoDelete?id=
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/undo-soft-delete-pick-list-response.json)
***		

### Pick List Value

***

* Service 	   : **Create Pick List Value**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklistvalue/<picklistId>`
* URL     	   : /picklist/{picklistId}
* Method  	   : POST
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/picklist-value/pick-list-value-creation-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/picklist-value/pick-list-value-creation-response.json)
***

* Service 	   : **Update Pick List Value**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist/<picklistId>`
* URL     	   : /picklist/{picklistId}
* Method  	   : PUT
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/picklist-value/pick-list-value-updation-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-updation-response.json)
***

* Service 	   : **List of Pick List**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist `
* URL     	   : /picklist
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-list-response.json)
***
																				
* Service 	   : **Single Pick List**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist/<uid>`
* URL     	   : /picklist/{uid}
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/single-pick-list-response.json)
***

* Service 	   : **Pick List Status Update**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist/status `
* URL     	   : /picklist/status
* Method  	   : PUT
* Input Json   : [InputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-status-update-request.json)
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-status-update-response.json)
***
																		
* Service 	   : **Pick List Soft Delete**
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist/delete?<ids>`
* URL     	   : /picklist/delete
* Method  	   : DELETE
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/pick-list-soft-delete-response.json)
***
																				
* Service 	   : **Undo Delete Pick List** 
* Skeleton URl : `http(s)://<ip-address>:<port>:<api>/picklist/undoDelete?<id>`
* URL     	   : /picklist/undoDelete?id=
* Method  	   : GET
* Output Json  : [OutputJson](https://github.com/thresholdsoft/zc-api-test/blob/develop//src/resources/zc/admin/master/picklist/undo-soft-delete-pick-list-response.json)
***		
