# Overview

This article will showcase:  
1.	[Registering an app on Azure and getting an Azure AD JWT](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Using-Azure-AD-Oauth-JWTs-to-protect-IBM-API-Connect-(APIC)-APIs#register-an-app-on-azure-ad-and-getting-an-access-token)  
2.	Developing the introspection api:  
a.	retrieve the JWT and decode it,  
b.	invoke the MS Azure key store to obtain the list of keys to get the public jwk to verify the JWT signature, and  
c.	set the introspection response for the APIC 3rd Party OAuth provider to validate the token and scopes.  
3.	Create the APIC 3rd Party OAuth Provider.  
4.	Use the APIC 3rd Party OAuth Provider on an APIC business API to protect the API.  

The complete flow is as follows:  
![AzureAD-OAuth-JWT-on-APIC](https://user-images.githubusercontent.com/66093865/209460305-dc7bf85b-6564-49da-901a-cff6e2d112f2.jpg)  

Azure AD OAuth/OIDC uses JWT and not opaque tokens, therefore it is self-contained, which signature is validated on the APIC end (or any resource server) to verify that the data received from the consumer is valid.  
Since Azure AD OAuth does not provide an introspection URL, the “introspection” validation will be taking place on APIC, with a process from calling the Azure key store to validate matching RSA keys to validate the consumers JWT signature.  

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



















