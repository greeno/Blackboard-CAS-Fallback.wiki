# Introduction

This authentication module supports the ability to use CAS as the login source. Because of things like Announcements and other content that is on the existing Blackboard login page, the decision to authenticate via CAS is an optional one. The procedure is to write a link on the login page to send the user to CAS. Then the user can see whats on the login page before being authenticated. Once snag to this is deep linking and other applications. There is a new_loc query string parameter that is used to send you other places once authenticated. Because the link on the login page is just that, a standard link, this new_loc is lost. This sample login page includes some JavaScript to update the link to include the new_loc query string parameter. This allows things like the BB Mobile Learn iPad app to work with CAS.

# Details

The guts of the modification to this login page is as follows: 
``` Login Here

This will set the casRedirect query string param so the module creates the redirect string to CAS and adds the new\_loc param if its needed. Just add this to any BB Learn login page to use CAS! Below is the sample login page from Blackboard with this code, ready to run anywhere.

block. The JSP comment markers surrounding the element must be removed before the changes will take effect. --%>
/* Custom styles go here */

loginForm{

display: none;
} .center{ text-align: center; }

Once loaded, this phrase can be referenced as a JSTL variable: --%> elements used below can safely be rearranged to suit your needs. If you change the structure significantly, you may need to update the inline styles above. --%> ${productName} Login Here or
Guest Login
```