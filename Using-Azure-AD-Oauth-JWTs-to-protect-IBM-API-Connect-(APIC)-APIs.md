```diff 
- THIS ARTICLE IS STILL UNDER DEVELOPMENT. PLEASE CHECK BACK LATER.  
```

# Overview  
This article walks through building out a demo of the API Connect 3rd Party OAuth Provider using Azure AD.  
  

You may skip all the build out instructions to go directly to the artifacts to build out the demo and read through the code, which you will need the following setup:  
* Register a test app on [Azure AD](https://portal.azure.com/).  
* Import the [azure-jwt-introspection_1.0.0.yaml](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/blob/main/azure-jwt-introspection_1.0.0.yaml) API.  
* [Create the 3rd Party OAuth Provider on APIC](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#create-the-apic-3rd-party-oauth-provider) and add it to the Sandbox catalog.  
* Import the [azure-protected-api.yaml](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/blob/main/azure-protected-api.yaml).  

This article will showcase:  
1.	[Register an app on Azure and getting an Azure AD JWT](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#register-an-app-on-azure-ad-and-getting-an-access-token)  
2.	[Developing the introspection api: azure-jwt-introspection](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#developing-the-introspection-api-on-apic):  
a.	[retrieve the JWT and decode it](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#1-gatewayscript-policy-jwt-retrieve-and-decode),  
b.	[invoke the MS Azure key store to obtain the list of keys](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#2-invoke-policy-invoke-azure-key-store) to [get the public jwk to verify the JWT signature](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#3-gatewayscript-policy-introspect-ms-key-store),  
c. [validate to jwt signature with the public jwk](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#4-jwt-validate-policy), and  
d.	[set the introspection response for the APIC 3rd Party OAuth provider to validate the scopes](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#5-gatewayscript-policy-introspection-response).  
3.	[Create the APIC 3rd Party OAuth Provider.](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#create-the-apic-3rd-party-oauth-provider)  
4.	[Use the APIC 3rd Party OAuth Provider on an APIC business API to protect it.](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#use-the-apic-3rd-party-oauth-provider-on-an-apic-business-api-to-protect-it)  

The complete flow is as follows:  
![AzureAD-OAuth-JWT-on-APIC](https://user-images.githubusercontent.com/66093865/209460305-dc7bf85b-6564-49da-901a-cff6e2d112f2.jpg)  

Azure AD OAuth/OIDC uses JWT and not opaque tokens, therefore it is self-contained, which signature is validated on the APIC end (or any resource server) to verify that the data received from the consumer is valid.  
Since Azure AD OAuth does not provide an introspection URL, the “introspection” validation will be taking place on APIC, with a process of calling the Azure key store to validate matching RSA keys to validate the consumers JWT signature. This article will showcase all the steps required to achieve using Azure AD OAuth to protect APIC APIs.  

NOTE: Code developed on the APIC API are only for the Native-API-Gateway types and not for the v5c-gateway types. The GatewayScript will be required to be re-formatted for v5c-Gateway types.

# Register an App on Azure AD and getting an Access Token  
This section will walk through setting up an Application on Azure and configure the scope for a sample API that will be used later on APIC.  

## Prerequisite  
* Access to [Microsoft Azure](https://azure.microsoft.com/en-us/). If you do not have access to Azure, you can [sign up for a trial account](https://portal.azure.com/#blade/Microsoft_Azure_Billing/FreeServicesBlade).  
* Postman.

## Set up an App on Azure  

1. Once signed up, and logged onto the home screen, navigate to the **Azure Active Directory** service.  
![image](https://user-images.githubusercontent.com/66093865/209461137-32fd2942-3b37-4b41-a6c1-bc1a59c6d0c4.png)  

2. In the Azure Active Directory screen, click on **App registrations** on the left nav.  
![image](https://user-images.githubusercontent.com/66093865/209461179-55eb0a0c-f759-4a97-96ea-01a3b864a1c0.png)  

3. In the App registrations, click on **New Registration**. Then **name the app** (e.g. testApp), and for the redirect, use **Web** with the redirect url as **`https://localhost/`** as shown in the diagram. Click **Register** after.  
![image](https://user-images.githubusercontent.com/66093865/209461208-583860d6-cdd8-400d-acfd-adac7d6f9911.png)  

4. Create a secret by navigating to the **Certificates & secrets** on the left nav. Click on **New client** secret, and click **Add** to accept the default. NOTE: Copy this value to a notepad, you will be using it later.   
![image](https://user-images.githubusercontent.com/66093865/209461220-e41ea4e6-7378-428f-975c-1cd4bffbb83c.png)  

5. Click on **Expose an API** from the left nav, then click **Set** on the Application ID URI section to replace the ID from something like api://xxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx to **api://consumer1**.  
![image](https://user-images.githubusercontent.com/66093865/209461228-df6c51b7-b7cd-46ca-afdc-e57e5617836e.png)  

6. Add a scope by clicking **Add a scope**. Define the scope as **resource-read** and enter all the details as shown in the diagram below. Click **Add scope** once complete.  
![image](https://user-images.githubusercontent.com/66093865/209461093-00d97796-4d97-4034-b0e8-6bc82fe7b2d0.png)  

7. Add another scope named **resource-write** using the same instructions as step 6 above. Once complete, you should have the following two scopes.  
![image](https://user-images.githubusercontent.com/66093865/209461448-52b3909c-9b70-4ed8-ad33-5d1029f3fe3d.png)  

8. Assign the scopes to the client application by 
a. first going to the **Overview** section to copy the **client ID**,  
b. then navigating back to the **Expose an API** section,  
c. and clicking on the **Add a client application** to paste it into the **Client ID** section and checking the 2 **Authorized scopes** as shown in the diagram. Click **Add application** afterwards. 
![image](https://user-images.githubusercontent.com/66093865/209461660-9ddfbf27-c5f0-4cf6-932d-6dcfa673a928.png)  

## Get a token
9. Open Postman and create a new request. 
In the **Authorization** tab, drop down the type as **OAuth 2.0**, then in the main screen, scroll down until you see the Configure New Token section as shown in the diagram.  
![image](https://user-images.githubusercontent.com/66093865/209461718-77bbeba6-9ad6-47ae-a647-75e03f4cc42e.png)  

10. File in the following inputs:     
a. Grant Type: Authorization Code  
b. Callback URL: `https://localhost`  
c. Auth URL, and Access Token URL: Navigate to the **Overview** section and click on **Endpoints** in the main window.  
You will see your Auth URL and Access Token URL.  
![image](https://user-images.githubusercontent.com/66093865/209462789-2d7958ed-6e44-4a37-9a0b-39d622eb390f.png)  
d. Client ID: located in the main Overview section.  
![image](https://user-images.githubusercontent.com/66093865/209462837-6148996f-8c10-4a36-91a9-b567f4e32e42.png)  
e. Client Secret: located in Certificates & secrets section, but you should have copied it from a previous step. If you did not copy it, then create a new secret.  
![image](https://user-images.githubusercontent.com/66093865/209463074-3257ea41-df42-4854-a2b3-0e90d0f26276.png)  
f. Scope: `api://consumer1/resource-read`  
  
Your inputs should look something like the following:  
![image](https://user-images.githubusercontent.com/66093865/209463154-46f87ea6-6ffc-4d38-ba2e-1c2106cdba5c.png)  

11. Click the **Get New Access Token** button to generate the token from Azure.  
![image](https://user-images.githubusercontent.com/66093865/209463729-65dd3907-8b83-47a7-975c-944f3bad7bb7.png)  
  
Now, you can use this token to call the APIC API.  

# Developing the Introspection API on APIC  
Since Azure OAuth does not provide an introspection URL, the “introspection” validation will be taking place on APIC.
The "introspection" process is validating the Azure JWT (access_token) signature to ensure that the content within the JWT has not be tampered with by verifying the signature of the token with the Azure public key.  
  
You may download the azure-jwt-introspection API from [here](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/blob/main/azure-jwt-introspection_1.0.0.yaml), and import into your own APIC environment to use.  

## Prerequisites  
* Access to the API Manager of APIC to be able to develop APIs and publish them.  

## Create the azure-jwt-introspection API  
1. Create a new API (Develop > Add > API (from REST, GraphQL or SOAP) > New OpenAPI) titled azure-jwt-introspection, and uncheck the "Secure using Client ID". You can also import the API that is provided in this article: [azure-jwt-introspection API](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/blob/main/azure-jwt-introspection_1.0.0.yaml)   
![image](https://user-images.githubusercontent.com/66093865/209511571-4a3187ae-c4f4-4e44-aad9-b616ac6f979b.png)  

2. Once in the API design section, click on the Gateway tab, and the next sections will go over all the APIC policies.  

## Azure JWT Introspection API Flow  
![image](https://user-images.githubusercontent.com/66093865/209468043-606a9103-1384-4cae-8381-dc1a22bb30ee.png)  

### 1. GatewayScript Policy: jwt-retrieve-and-decode  
The GatewayScript: jwt-retrieve-and-decode  
1. retrieves the JWT (aka bearer token, or access_token) either from the Authorization header or the query parameter "token",  
2. base64 decodes the Header and Payload sections of the JWT,  
3. sets the decoded JWT values to the 'decodedjwt' variable to be used in the "Introspect MS-Key-Store" policy downstream,  
4. sets the Authorization Header to a context variable to be used in the jwt-validate policy downstream, and  
5. removes the Authorization Header itself so caching will work on the Invoke policy: DataPower doesn't cache responses when it sees an authorization header.  

```  
console.log('**** Running jwt-retrieve-and-decode ****');

/* For APIC 3rd party OAuth, the token is sent to this introspection api via a query parameter named token, 
therefore we retrieve the token from the query param, and set it as the authorization header.
Although, if the authorization header contains the token without it being in the query param, it would still work.*/
var vTokenParameter = JSON.stringify(context.get('request.parameters.token.values[0]'));
if (vTokenParameter != null){
    var vToken = 'Bearer ' + JSON.stringify(context.get('request.parameters.token.values[0]')).replace (/"/g,'');
    console.log('****request.parameters.token: ' + vToken);
    context.set('message.headers.authorization', vToken);
}

// Get the Authorizaation header.
var vAuthHeader = context.get('message.headers.authorization');

// If Authorization header is not there, throw error.
if (vAuthHeader == null) {
    context.reject('MissingAuthorizationHeader', 'Authorization header is not found or is empty.');
    context.message.statusCode = '401 Unauthorized';
}

// Remove Bearer prefix from Auth header.
var vBase64TokenWithoutBearer = (context.get('message.headers.authorization').split(' ').pop());
console.log('****message.headers.Authorization (bearer removed): ' + vBase64TokenWithoutBearer);

// Function to decode the JWT.
function decodeJwt(token) {
    // JWT Header section
    var vBase64JWTHeader = token.split(".")[0];
    console.log('****vJWTHeader: ' + Buffer.from(vBase64JWTHeader, "base64"));
  
    // JWT Payload section
    var vBase64JWTPayload = token.split(".")[1];
    console.log('****vJWTPayload: ' + Buffer.from(vBase64JWTPayload, "base64"));
 
    var vJWTHeader = Buffer.from(vBase64JWTHeader, "base64");
    var vJWTPayload = Buffer.from(vBase64JWTPayload, "base64");
    
    var vJWTDecoded = '{"Header":[' + vJWTHeader + '], "Payload": [' + vJWTPayload + ']}';
    
    return JSON.parse(vJWTDecoded.toString());
}

// Set the decoded JWT from the function output to APIC context var to be used downstream.
var vDecodedJWT = decodeJwt(vBase64TokenWithoutBearer);
context.set('decodedjwt', vDecodedJWT);

// Set the Authorization header to the context varaible vAuthHeader to be used later in the jwt-validate policy.
context.set('vAuthHeader', vAuthHeader);

// Remove authorization header before the Invoke Policy for caching to work: DataPower doesn't cache responses when it sees an authorization header.
context.clear('message.headers.authorization');

console.log('****Completed jwt-retrieve-and-decode. Next invoking MS Key Store: ' + context.get('api.properties.ms-key-store-url') + ' ****');  
```  

### 2. Invoke Policy: invoke-azure-key-store  
This Invoke policy will be calling the Azure AD key store endpoint, which may be found in the Azure Endpoints section of the registered app (Azure Active Directory > App registrations > testApp > Overview > endpoints > OpenID Connect metadata document > jwks_uri).  
NOTE: There is a common endpoint to retrieve the list of jwks and you may not have to go to your Azure portal: https://login.microsoftonline.com/common/discovery/v2.0/keys  
![image](https://user-images.githubusercontent.com/66093865/209466664-595f2d90-b05c-4993-921e-794b0749ba0f.png)  

After the call is completed, the response from the jwks will be stored and set to the variable `ms-keyids`.  
NOTICE: 
* The URL is set to the property `$(ms-key-store-url)`, which is mapped to `https://login.microsoftonline.com/common/discovery/v2.0/keys` in the properties.  
* The HTTP Method: GET  
* Cache Type: Time to Live  
* Time to Live: 43200  --> Setting the cache type to time-to-live for 12 hours since the MS Key Store cache-control is set at 24 hours.  
* Stop on error: {select all errors}  
* Response object variable: ms-keyids  

![image](https://user-images.githubusercontent.com/66093865/209742609-7eab5981-ba8e-40d8-b6bb-ea04a5fede9f.png)  

### 3. GatewayScript Policy: Introspect MS-Key-Store  
The GatewayScript: Introspect MS-Key-Store will iterate through all the Azure keys from the `https://login.microsoftonline.com/common/discovery/v2.0/keys` response with the matching 'kid' value, which, when matched, will be the public jwk to verify the JWT signature in the jwt-validation policy downstream. Thus, this gatewayscript will take the matched jwk and set it to the variable `vJWK`, as shown in the code below, for the jwt-validate policy to use.  

```  
console.log('**** Running Introspect-MS-Key-Store ****')

// Get the KID from the token.
var vDecodedJWT = context.get('decodedjwt');
var vKIDinToken = vDecodedJWT.Header[0].kid;
console.log('****vKIDinToken: ' + vKIDinToken);

// Get the MS Azure key list from the previous invoke policy.
var vMSKeyIDs = JSON.parse(context.get('ms-keyids.body'));
console.log('****vMSKeyIDs: ' + JSON.stringify(vMSKeyIDs));

// Iterate through all the keys to find matching kid.
var vJWK;
for (var i=0; i < vMSKeyIDs.keys.length; i++){
    if(vKIDinToken == vMSKeyIDs.keys[i].kid){
        vJWK = vMSKeyIDs.keys[i];
        break;
    }
}
console.log('****vJWK: ' + JSON.stringify(vJWK))

// Set the public jwk which list of keys matched the kid, to be used to validate the JWT in the jwt-validate policy downstream.
context.set('vJWK', JSON.stringify(vJWK));

```  
### 4. jwt-validate Policy  
The jwt-validate policy will use the `vAuthHeader` context variable set from GatewayScript: _jwt-retrieve-and-decode_ policy to retrieve the JWT, and will use the `vJWK` context variable set from the the GatewayScript: _Introspect MS-Key-Store_ policy, which contains the public jwk to validate the JWT signature.   
If the signature is validated, then the next policy Introspection-Response will be processed, otherwise a 401 error will occur.
![image](https://user-images.githubusercontent.com/66093865/209743838-cb8907e7-b5f2-4435-a493-aa688ff68dda.png)  

### 5. GatewayScript Policy: Introspection-Response  
The GatewayScript: Introspection-Response builds the response payload that the APIC 3rd Party OAuth Provider would require to accept the JWT and validate the scopes used to call the APIC business API. This gatewayscript will
1. Take the decoded.claims variable set from the jwt-validate policy if signature validation succeeded,  
2. append `"active":true` to the json payload,  
3. replace the syntax `scp` to `scope` in the json payload, and  
4. set it to the message.body as the final response payload.  
  
```  
// Get and set the decoded claims from jwt-validate.
var vDecodedClaim =  context.get('decoded.claims');
console.log('****OriginalDecodedClaim: ' + JSON.stringify(vDecodedClaim));

// Add {"active":true} element in payload for oauth introspection.
vDecodedClaim['active'] = true;

// Replace the 'scp' syntax to 'scope' in payload for the APIC 3rd Party OAuth to introspect.
var vDecodedClaim = JSON.stringify(vDecodedClaim).replace(/scp/g, 'scope');


// Log response going back to the APIC 3rd Party OAuth Provider.
console.log('****vDecodedClaimFinal: ' + vDecodedClaim);
context.set('message.body', vDecodedClaim);
context.message.header.set('content-type', 'application/json');
```  
  
### 6. GatewayScript Policy: JWT-Error-Response  
If the JWT signature fails to validate, the API will throw an error, and this gatewayscript will return the error description, rather than throwing a generic 500 error.  
NOTE: The gatewayscipt JWT-Error-Response is set to the **RuntimeError** catch rule.
```  
var vJwtError = JSON.stringify(context.get('error'));

// There could be other errors other than JWT related failures, therefore, when there is JWT failure, then set JWT errors, otherwise pass the other errors through as they are.
if (vJwtError.includes('JWT validation failed'))
{
    console.log('****jwt-validate.error-message: ' + JSON.stringify(context.get('jwt-validate')));
    console.log('****error-message: ' + JSON.stringify(context.get('error')));
    context.set('message.status.code', 401);
    context.set('message.body', context.get('jwt-validate.error-message'));
    context.set('message.status.reason', context.get('jwt-validate.error-message'));
}
context.message.header.set('content-type', 'application/json');
```  
  
   
**REMEMBER**: **Set the API online so you can test it in the sandbox catalog**.  
![image](https://user-images.githubusercontent.com/66093865/209530206-692b2b2f-6f8c-4fa0-8fb5-9958a0c5007a.png)  
  
  
### Test the azure-jwt-introspection api  
* Use the [generate a token](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#get-a-token) section to get a token and navigate to the azure-jwt-introspection api test section to test it.  
![image](https://user-images.githubusercontent.com/66093865/209861318-674fae71-409a-4def-b0f4-2919fdb859ea.png)  



# Create the APIC 3rd Party OAuth Provider  
This section will go over creating the APIC 3rd Party OAuth Provider for APIs to use to protect APIC business APIs with the Azure AD OAuth Provider.  

## Prerequisites  
* Access to the API Manager of APIC to be able to develop APIs and publish them.  

## Add the APIC 3rd Party OAuth Provider to the APIM Resources  
1. Log into the API Manager on APIC and navigate to the OAuth providers under the Resources section. Then click Add > Third party OAuth provider.  
![image](https://user-images.githubusercontent.com/66093865/209503176-375b7642-a901-4737-a32d-6ce2b926575a.png)  

2. In the _Create third party OAuth provider_ window, enter the title **Azure AD**, select **Access code** for the grant type, and select the **DataPower API Gateway** as the Gateway type. Click **Next**.   
![image](https://user-images.githubusercontent.com/66093865/209505411-fd5ef528-42bf-4215-8d45-47154c3435f1.png)  

3. In the **Endpoints** section, input the **Azure AD Authorization URL**, **Token URL**, and the **Introspection URL**. The Introspection URL is the azure-jwt-introspection API url, which can be set with variables (e.g. for api-native-gateway: `https://127.0.0.1/$(api.org.name)/$(api.catalog.name)/azure-jwt-introspection)`. Also set the Security drop-down to **None**. Click **Next**.  
NOTE: The Auth URL and Token URL are not functional therefore does not have to be exact, but will appear in the APIC developer portal displaying the endpoints for your consumers to use. Although, the Introspect URL is important.  
![image](https://user-images.githubusercontent.com/66093865/209528149-0640ccbc-1e43-4dff-81ab-03172064d254.png)  

4. In the scopes section, **add** the follow two scopes, and then click **Next**:  
* **resource-read**  
* **resource-write**  

![image](https://user-images.githubusercontent.com/66093865/209528425-f0a6a164-c308-45ec-898f-e8ce52e32c8f.png)  

5. After the Azure AD 3rd Party OAuth Provider is created, navigate to the **Manage catalogs > Sandbox** catalog and add it to the **OAuth providers** list under the **Catalog settings**.  
![image](https://user-images.githubusercontent.com/66093865/209873281-91451aad-0706-411b-a861-b2efd4618feb.png)  



Now, the Azure AD OAuth Provider can be used to secure APIC APIs in the Sandbox catalog.  

# Use the APIC 3rd Party OAuth Provider on an APIC business API to protect it  
This section will use the APIC 3rd Party OAuth Provider on a sample API so the API is protected.  

You may follow along setting up the 3rd Party OAuth scheme and configurations on the API, or download the [azure-protect-api.yaml](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/blob/main/azure-protected-api.yaml). This will be used as the business API which a consumer application will be calling with the Azure OAuth JWT. Go to [Testing the Azure OAuth JWT on a protected API](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#testing-the-azure-oauth-jwt-on-a-protected-api) to test the API with an Azure JWT.  

## Set the AzureAD 3rd Party OAuth Provider scheme and configurations on a business API  

### Prerequisite  
* Completed [Create the APIC 3rd Party OAuth Provider](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#create-the-apic-3rd-party-oauth-provider).  
* [Developing the Introspection API on APIC](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#developing-the-introspection-api-on-apic) completed and set to **online**.  


1. Create a new API without the Client ID set titled something like "azure-protected-api".  
![image](https://user-images.githubusercontent.com/66093865/209748042-774f42f4-2821-495f-8d27-044398832cc8.png)  

2. Once in the new azure-protected-api API, navigate to the **Security Schemas** section under the **Design** tab. This sets up the schema of the Azure 3rd Party OAuth Provider, which describes the authorization and token urls a consumer need to use to get a token.  
a. In the _Security Schemes_ screen, click **Add**.  
b. When the _Add object_ pops up, enter the as shown in the diagram and click **Create** afterwards:  
![image](https://user-images.githubusercontent.com/66093865/209748142-248680b9-f485-4251-a037-7c55736fdaee.png)  

3. Then navigate to the **Schemes List > Security** section and **Create a Security Requirement**. This will set up the api to use the Azure OAuth Provider.  
![image](https://user-images.githubusercontent.com/66093865/209748350-2a3b4a6d-e4e5-4770-ac1a-d04f7f26d088.png)  

4. In the _Add object_ section select the **Azure AD OAuth**, and select both the read and write scopes as shown in the diagram and click **Create**.  
![image](https://user-images.githubusercontent.com/66093865/209748505-c5f351b7-a77f-496a-a177-dd5c8914f2ef.png)  

5. Set the OAuth to be used for the POST operation with the scope **resource-write**.  
a. Navigate to the **Paths > Operations > POST > Responses > Security > Create a Security Requirement**.  
![image](https://user-images.githubusercontent.com/66093865/209752653-a961674b-5507-4eb5-aeb3-68de094782fd.png)  
b. Choose the **Azure AD OAuth**, choose **resource-write** for the scopes drop-down, and click **Create**.  
![image](https://user-images.githubusercontent.com/66093865/209752757-f7ca1f18-6401-427f-ac50-797992aab0cd.png)  

6. Click **Save** and set the api **online**.  
![image](https://user-images.githubusercontent.com/66093865/209753748-05d70219-b0ab-4063-a668-65de4fb191f1.png)  


Now, the POST operation is protected with the Azure AD 3rd Party OAuth Provider with the scope resource-write.  

## Testing the Azure OAuth JWT on a protected API
### Test 401 Error  
7. Go to the Test tab of the API, select the POST operation, and click Send.  
![image](https://user-images.githubusercontent.com/66093865/209755404-b9bd41e6-b13c-4c67-86bb-6cb02de17db3.png)  
![image](https://user-images.githubusercontent.com/66093865/209755504-e5d10b0a-b847-4301-8d3e-9a4cecb714a1.png)  

Now, there will be a 401 error because no token was used to call the API.  

### Test 200 Success  
8. [Generate a token](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#get-a-token) to input into the **Authorization header**, ensure the **POST** operation is still selected, and click **Send** to test the API. You should notice a successful call.  
![image](https://user-images.githubusercontent.com/66093865/209756107-98b37602-2af1-4f06-8c85-d3701198fe33.png)  


The call is successful because the **resource-read** and **resource-write** scopes were set to the Azure AD JWT.  

### Test Scope Error  
To test out a scope error, we will remove the resource-write scope from the JWT, to test the POST call again to expect a 401 error.  
As a remind, this API is set with the resource-write scope for the POST operation.  
![image](https://user-images.githubusercontent.com/66093865/209758184-45e653b0-f337-40e9-aada-0f52615c36b3.png)  
  
1. To update the scope permissions of the App, go back to the [Azure portal](https://portal.azure.com/) where the scopes were added to the API (**Azure Active Directory > App registrations > testApp > Expose an API > Choose the client ID** with the scopes). Then unselect the **api://consumer1/resource-write**, and click **Save**.  
![image](https://user-images.githubusercontent.com/66093865/209758770-e8a59883-9fe4-4d0b-a5b6-2a17fc809775.png)  

2. After [generating a new token](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#get-a-token) you will notice that there will only be one scope as shown in the diagram, whereas previously was _api://consumer1/resource-read api://consumer1/resource-write_.  
![image](https://user-images.githubusercontent.com/66093865/209759431-5a5ac50e-af5a-44b9-b892-b8611b3ecbf6.png)  

3. Use the new token and you will get a 401 error. Check the trace debug logs and you will see the "Failed to match the scope" message.  
![image](https://user-images.githubusercontent.com/66093865/209760509-ee15c2b3-85c1-407a-9595-033bbc5b2e64.png)  



















