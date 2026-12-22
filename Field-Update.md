
## Business Requirement

A user wants to manually update a field(s) on a document and all of its related documents based on the document metadata in vault.

## Action Logic

The [ChangeFieldsDocumentUserAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/ChangeFieldsDocumentUserAction.java) class in the sample project contains code to address this requirement.

### Key Concepts

-   This example is done via a custom [User Action](http://vaulthelp.vod309.com/wordpress?p=12339).
-   The _Document Version ID_ is retrieved from the document that the action has initialized from.
-   The `QueryService` then uses this version ID to find the documents related to the parent document with a relationship query.
-   The query results are iterated over and each related document has it's `vsdk_external_id__c` field updated.
-   Finally, the parent document's `vsdk_external_id__c` field is updated with a string of the related documents.

## Run the action

To see the action in use, configure the [debugger](https://developer.veevavault.com/sdk/#Debug_Setup) and set breakpoints or directly run the deployed code. When ready:

1. Navigate to the  **Parent** **vSDK Document** that you created
1. Select **Run vSDK Change Field User Action** from the gear menu
1. The  **vSDK External Id** on the parent document and it's related document will be updated

Sample code is shown below:

```java
@DocumentActionInfo(name = "vsdk_docaction_change_fields__c", label="Run vSDK Change Field User Action")
public class ChangeFieldsDocumentUserAction implements DocumentAction {

    public void execute(DocumentActionContext documentActionContext) {

    	DocumentService docService = ServiceLocator.locate((DocumentService.class));
    	DocumentVersion docVersion = documentActionContext.getDocumentVersions().get(0);
    	String parentExternalId = "vSDK:" + docVersion.getValue("id", ValueType.STRING) + ":relatedDocIds";

    	List<DocumentVersion> docVersionList = VaultCollections.newList();

    	String version_id = docVersion.getValue("id", ValueType.STRING) + "_" +
    				docVersion.getValue("major_version_number__v", ValueType.NUMBER).toString() + "_" +
    				docVersion.getValue("minor_version_number__v", ValueType.NUMBER).toString();

    	//Query the related documents and construct a custom "vsdk_external_id__c" value to assign the parent and related documents.
    	QueryService queryService = ServiceLocator.locate(QueryService.class);

    	//Supply the source version ID through a TokenRequest and build the query with newQueryBuilder().
    	TokenService tokenService = ServiceLocator.locate(TokenService.class);
    	TokenRequest tokenRequest = tokenService.newTokenRequestBuilder()
    	    .withValue("Custom.source_version_id", version_id)
    	    .build();

    	List<String> relatedIds = VaultCollections.newList();

    	Query query = queryService.newQueryBuilder()
    	    .withSelect(VaultCollections.asList("relationship_type__v", "target__vr.version_id"))
    	    .withFrom("relationships")
    	    .withWhere("source__vr.version_id = ${Custom.source_version_id}")
    	    .build();

    	QueryExecutionRequest queryRequest = queryService.newQueryExecutionRequestBuilder()
    	    .withQuery(query)
    	    .withTokenRequest(tokenRequest)
    	    .build();

    	//The related document query is parsed through where the "vsdk_external_id__c" field is set equal to "SDK:<doc_id>". The parent external ID
    	//is built as a string with all the IDs of the related documents.
    	queryService.query(queryRequest)
    	    .onSuccess(queryExecutionResponse -> {
    	        queryExecutionResponse.streamResults().forEach(queryExecutionResult -> {
    	            DocumentVersion docVersionQuery = docService.newVersionWithId(
    	                queryExecutionResult.getValue("target__vr.version_id", ValueType.STRING));
    	            docVersionQuery.setValue("vsdk_external_id__c", "vSDK:" + docVersionQuery.getValue("id", ValueType.STRING));
    	            relatedIds.add(docVersionQuery.getValue("id", ValueType.STRING));
    	            docVersionList.add(docVersionQuery);
    	        });
    	    })
    	    .onError(queryOperationError -> {
    	        throw new RollbackException("OPERATION_NOT_ALLOWED", "Failed to query related documents: "
    	                + queryOperationError.getMessage());
    	    })
    	    .execute();

    	for (String relatedId : relatedIds) {
    	    parentExternalId += ":" + relatedId;
    	}

    	docVersion.setValue("vsdk_external_id__c", parentExternalId);
    	docVersionList.add(docVersion);

    	DocumentVersionBatchUpdateRequest updateRequest = docService.newDocumentVersionBatchUpdateRequestBuilder()
    	    .withDocumentVersions(docVersionList)
    	    .build();

    	docService.batchUpdateDocumentVersions(updateRequest)
    	    .onErrors(batchOperationErrors -> {
    	        batchOperationErrors.stream().findFirst().ifPresent(error -> {
    	            throw new RollbackException("OPERATION_NOT_ALLOWED", "Failed to update related documents: "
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