
## Business Requirement

When a document enters a defined state, a related object record should be created and assigned to a particular user. The user should receive a notification informing them of the new record.

## Action Logic

The [CreateRecordsDocumentEntryAction](./blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/CreateRecordsDocumentEntryAction.java) class in the sample project contains code to address this requirement.

### Key Concepts

-   This example is done via a custom [Entry Action](http://vaulthelp.vod309.com/wordpress?p=12399).
-   The _document reference field_ on the _object_ must be set as _Specific Version_; _Latest Version_ is not supported by the Vault Java SDK:

<p align="center">
    <img src="uploads/4575981057d5da97bf8a030657ac28f2/documentspecificversion.PNG"</img>
</p>

-   The _Document Version ID_ is retrieved from the document that the action was initialized from.
-   The `RecordService` is used to create the new _vSDK Document Task_ object record and assign field values to it - such as the related _Document ID_, _Assigned To_, and _Name_ fields.
-   When the record is successfully inserted, queue a notification to the current user.
    -   SDK Actions run in the system context, so standard tokens like ${docName} and ${Object.name__v} will resolve to null. You can define custom tokens, e.g., ${Custom.token_name}, and set their values with a `TokenRequest` built via `TokenService.newTokenRequestBuilder()`, then attach that request when building the `NotificationQueueMessage`.
    -   Custom token names passed to `TokenRequest.Builder.withValue` must start with `Custom.`, and the rest of the name must be lowercase letters, digits, and single underscores only (no camelCase).

## Run the action

To see the action in use, configure the [debugger](https://developer.veevavault.com/sdk/#Debug_Setup) and set breakpoints or directly run the deployed code. When ready:

1. Navigate to the  **Parent** **vSDK Document** that you created
1. Select **Change State to "Entry Action via SDK"** from the gear menu
1. A **vSDK Document Task**  record will be created and your user will be sent a notification.

Sample code is shown below:

```java
@DocumentActionInfo(name = "vsdk_docaction_create_records__c", label="Run vSDK Create Records Entry Action")
public class CreateRecordsDocumentEntryAction implements DocumentAction {

    public void execute(DocumentActionContext documentActionContext) {

    	RequestContext requestContext = RequestContext.get();
    	RecordService recordService = ServiceLocator.locate(RecordService.class);
    	DocumentService docService = ServiceLocator.locate((DocumentService.class));
    	NotificationService notificationService = ServiceLocator.locate(NotificationService.class);
    	TokenService tokenService = ServiceLocator.locate(TokenService.class);

    	DocumentVersion docVersion = documentActionContext.getDocumentVersions().get(0);

    	List<Record> recordList = VaultCollections.newList();
    	List<DocumentVersion> docVersionList = VaultCollections.newList();

    	String id = docVersion.getValue("id", ValueType.STRING) + "_" +
    				docVersion.getValue("major_version_number__v", ValueType.NUMBER).toString() + "_" +
    				docVersion.getValue("minor_version_number__v", ValueType.NUMBER).toString();


    	//Creates new vSDK Document Task object records and sets the name__v, document__c, and assigned_to__c fields.
    	//On a successful insert, the current user will be sent a notification using the "vSDK Object Notification Template"
    	Record documentTaskRecord = recordService.newRecord("vsdk_document_task__c");
    	documentTaskRecord.setValue("name__v", "vSDK Document Task " + Instant.now().toEpochMilli());
    	documentTaskRecord.setValue("document__c", id);
    	documentTaskRecord.setValue("assigned_to__c", requestContext.getInitiatingUserId());
    	recordList.add(documentTaskRecord);

    	RecordBatchSaveRequest saveRequest = recordService.newRecordBatchSaveRequestBuilder()
    	    .withRecords(recordList)
    	    .build();

    	recordService.batchSaveRecords(saveRequest)
        .onErrors(batchOperationErrors -> {
            batchOperationErrors.stream().findFirst().ifPresent(error -> {
                String errMsg = error.getError().getMessage();
                int errPosition = error.getInputPosition();
                String name = recordList.get(errPosition).getValue("name__v", ValueType.STRING);
                throw new RollbackException("OPERATION_NOT_ALLOWED", "Unable to create vSDK Document Task records: "
                        + name + " due to " + errMsg);
            });
        }).onSuccesses(successMessage -> {

        	List<String> notificationUsers = VaultCollections.newList();
        	successMessage.stream().forEach(positionalRecordId -> {

        		docVersion.setValue("title__v", "vSDK Document Task: " + positionalRecordId.getRecordId());

	    		notificationUsers.add(requestContext.getInitiatingUserId());

	            //TokenRequest - supplies the custom token value to resolve in the notification template.
	            //Token names passed to TokenRequest.Builder.withValue must start with "Custom." and
	            //use only lowercase letters, digits, and single underscores (no camelCase).
	            TokenRequest tokenRequest = tokenService.newTokenRequestBuilder()
	                .withValue("Custom.object_record_name", positionalRecordId.getRecordId())
	                .build();

	            //NotificationQueueMessage - grabs the Notification template that will be used and
	            //supplies the token request to link the new record Id to the notification.
	            NotificationQueueMessage message = notificationService.newNotificationQueueMessageBuilder()
	                .withTemplateName("vsdk_object_notification_template__c")
	                .withTokenRequest(tokenRequest)
	                .build();

	            //NotificationQueueRequest - sets the recipients, sender, and message, then queues the notification.
	            NotificationQueueRequest request = notificationService.newNotificationQueueRequestBuilder()
	                .withRecipientsByUsers(notificationUsers)
	                .withSenderId(requestContext.getInitiatingUserId())
	                .withNotificationQueueMessage(message)
	                .build();

	            //Queues the Notification to the recipient once the document action has successfully completed.
	            notificationService.queueNotification(request)
	                .onError(error -> {
	                    throw new RollbackException("OPERATION_NOT_ALLOWED", "Failed to queue notification: "
	                            + error.getErrorType());
	                })
	                .execute();
        	});
		  })
        .execute();

    	docVersionList.add(docVersion);

    	DocumentVersionBatchUpdateRequest updateRequest = docService.newDocumentVersionBatchUpdateRequestBuilder()
    	    .withDocumentVersions(docVersionList)
    	    .build();

    	docService.batchUpdateDocumentVersions(updateRequest)
    	    .onErrors(batchOperationErrors -> {
    	        batchOperationErrors.stream().findFirst().ifPresent(error -> {
    	            throw new RollbackException("OPERATION_NOT_ALLOWED", "Failed to update document task title: "
    	                    + error.getError().getMessage());
    	        });
    	    })
    	    .execute();
    }

	public boolean isExecutable(DocumentActionContext documentActionContext) {
	    return true;
	}
}
```