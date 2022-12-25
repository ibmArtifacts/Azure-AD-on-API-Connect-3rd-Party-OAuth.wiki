

This article will showcase:  
1.	[Setting up a test app on Azure and getting an Azure AD JWT](https://github.com/ibmArtifacts/Azure-AD-on-API-Connect-3rd-Party-OAuth/wiki/Register-an-App-on-Azure-AD-and-getting-an-Access-Token)  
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

