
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
@DocumentActionInfo(name = "vsdk_docaction_change_fields__c", label="Run vSDK Change Field User Action",lifecycle="vsdk_document_lifecycle__c")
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
        String queryString = "select relationship_type__v,target__vr.version_id from relationships where source__vr.version_id = '" + version_id + "'";
        QueryResponse queryResponse = queryService.query(queryString);
        List<String> listOfNames = VaultCollections.newList();
         
        Iterator<QueryResult> queryResults = queryResponse.streamResults().iterator();
           
        while(queryResults.hasNext()) {
               QueryResult queryResult = queryResults.next();
               DocumentVersion docVersionQuery = docService.newDocumentVersion(queryResult.getValue("target__vr.version_id", ValueType.STRING));
               docVersionQuery.setValue("vsdk_external_id__c", "vSDK:" + docVersionQuery.getValue("id", ValueType.STRING));
               parentExternalId += ":" + docVersionQuery.getValue("id", ValueType.STRING);
               docVersionList.add(docVersionQuery);
        }
               
        docVersion.setValue("vsdk_external_id__c", parentExternalId);
        docVersionList.add(docVersion);
        docService.saveDocumentVersions(docVersionList);
    }

    public boolean isExecutable(DocumentActionContext documentActionContext) {
        return true;
    }
}
```