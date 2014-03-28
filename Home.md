At the Moment the add on self administration is not ready to be deployed and to be used as single project. If you like to use the self administration anyway please use earlier version integrated in the OSIAM server. The needed information can be found at https://github.com/osiam/server/wiki/OSIAM-Registration-Module-until-version-0.17.1

This addon for the [OSIAM server](https://github.com/osiam/server/wiki) contains the OSIAM self adminsitration functionality.


* [Deployment](https://github.com/osiam/addon-self-administration/wiki/Deployment)
* [Configuration](https://github.com/osiam/addon-self-administration/wiki/Configuration)
* [Email templating](https://github.com/osiam/addon-self-administration/wiki/Email_templating)
* [Integration](https://github.com/osiam/addon-self-administration/wiki/Integration)
* [User Registration](https://github.com/osiam/addon-self-administration/wiki/User_registration)
* [Password change](https://github.com/osiam/addon-self-administration/wiki/Password_change)
* [change of primary email adress](https://github.com/osiam/addon-self-administration/wiki/Configuration)


# Integration
For the integration in your app you need to define a client side mechanism for calling the registration module's HTTP API and to receive the user requests. The user agent will not directly speak with the registration module.

You need also to enhance the request with the authorization header and a valid access token before sending to the registration modules HTTP endpoint.

The base URI for the module is: **http://HOST:PORT/osiam-addon-self-administration**

# The three self administration mechanisms

# User registration
The registration will be done via a double opt in mechanism.

In the first step the user will register at osiam via the client application.
Then an email will be send to the address provided in the first step. The content of that email will
include a registration link with an activation token.
The second step for the user will be to confirm his email address by going to that url.
The client application will then send the activation request to osiam and the user will be activated if the
activation token validation will be correct and the user is able to login.

There are three HTTP endpoints:

<table>
    <tr>
        <th> URI </th>
        <th> HTTP-Method </th>
        <th> Access </th>
        <th> Params </th>
        <th> Email Template File Names </th>
        <th> Description </th>
    </tr>
    <tr>
        <td> /register </td>
        <td> GET </td>
        <td> no access token needed </td>
        <td> - </td>
        <td> - </td>
        <td> Will provide a HTML form with the required fields for registration including validation.
         The request will be submitted to the URL configured in the 'osiam.html.register.url' parameter. </td>
    </tr>
    <tr>
        <td> /register/create </td>
        <td> POST </td>
        <td> access token in the Authorization header as HTTP Bearer authorization </td>
        <td> - </td>
        <td> registration-*.html, registration.html, registration-default-*.html, registration-default.html </td>
        <td> Will create the user with activation token and will send you the HTTP status code as response.
         The user will be disabled until email confirmation and he is not able to login yet.
         Also a email will be send to the user with the link pointing to the 'osiam.mail.register.linkprefix' config parameter</td>
    </tr>
    <tr>
        <td> /register/activate </td>
        <td> POST </td>
        <td> access token in the Authorization header as HTTP Bearer authorization.</td>
        <td> 'userId', 'activationToken' from the email's confirmation link. </td>
        <td> - </td>
        <td> The activation token will be validated and the user will be enabled for login if the validation was successful.
         You get the HTTP status code as response. </td>
    </tr>
</table>

# Change password mechanism
The change password mechanism has also multiple steps.

First of all the user has to indicate on client side that he lost his password. Then the client will send a request to the registration module. Osiam will now generate a one time password and will send the user an email with a link in the content, including the one time password. This url will also be hosted on client side and will point to the 'osiam.mail.passwordlost.linkprefix' config property.
The user need to go to the url from the email's content and has to enter his new password.
Then the request must be submitted to the registration module where the one time password verification will be triggered and if this was successful the new password will be saved and the user is able to login with the new password.

There are three HTTP endpoint:

<table>
    <tr>
        <th> URI </th>
        <th> HTTP-Method </th>
        <th> Access </th>
        <th> Params </th>
        <th> Email Template File Names </th>
        <th> Description </th>
    </tr>
    <tr>
        <td> /password/lostForm </td>
        <td> GET </td>
        <td> no access token needed </td>
        <td> 'oneTimePassword', 'userId' </td>
        <td> - </td>
        <td> Will provide a HTML form with the required fields for change password including validation.
         The request will be submitted to the URL configured in the 'osiam.html.password.url' parameter. </td>
    </tr>
    <tr>
        <td> /password/lost/{userId} </td>
        <td> POST </td>
        <td> access token in the Authorization header as HTTP Bearer authorization</td>
        <td> - </td>
        <td> lostpassword-*.html, lostpassword.html, lostpassword-default-*.html, lostpassword-default.html </td>
        <td> This will generate a one time password an sending the user an email with a confirmation link
         pointing to the 'osiam.mail.passwordlost.linkprefix' config parameter including his one time password.
         The response will be the HTTP status code. </td>
    </tr>
    <tr>
        <td> /password/change </td>
        <td> POST </td>
        <td> access token in the Authorization header as HTTP Bearer authorization</td>
        <td> 'oneTimePassword', 'newPassword' </td>
        <td> - </td>
        <td> This will validate the one time password and save the new password if the validation will be successful.
          The response will be the HTTP status code and the previously updated user if successful. </td>
    </tr>
</table>

# Change email mechanism
The change e-mail mechanism has also multiple steps.

First of all the user has to indicate on client side that he want to change his e-mail address.
Then the client will send a request including the new e-mail to the registration module.
Osiam will now generate a confirmation token and will send the user an email with a link in the content,
including the confirmation token. This url will also be hosted on client side and will point
to the 'osiam.mail.emailchange.linkprefix' config property.

The user need confirm his e-mail address by going to the url from the email's content.
Then the request must be submitted to the registration module where the confirmation token verification will be triggered and if this was successful the new e-mail address will be stored. Finally an information e-mail will be send to the user's old e-mail address.

There are three HTTP endpoints:

<table>
 <tr>
     <th> URI </th>
     <th> HTTP-Method </th>
     <th> Access </th>
     <th> Params </th>
     <th> Email Template File Names </th>
     <th> Description </th>
 </tr>
 <tr>
     <td> /email </td>
     <td> GET </td>
     <td> no access token needed </td>
     <td> - </td>
     <td> - </td>
     <td> Will provide a HTML form with the required fields for change e-mail including validation.
      The request will be submitted to the URL configured in the 'osiam.web.email.url' parameter. </td>
 </tr>
 <tr>
     <td> /email/change </td>
     <td> POST </td>
     <td> access token in the Authorization header as HTTP Bearer authorization</td>
     <td> 'newEmailValue' the new user's e-mail address. </td>
     <td> changeemail-*.html, changeemail.html, changeemail-default-*.html, changeemail-default.html </td>
     <td> This will generate a confirmation token an sending the user an email with a confirmation link
      pointing to the 'osiam.web.emailchange.linkprefix' config parameter including the confirmation token.
      The response will be the HTTP status code. </td>
 </tr>
 <tr>
     <td> /email/confirm </td>
     <td> POST </td>
     <td> access token in the Authorization header as HTTP Bearer authorization</td>
     <td> 'userId', 'confirmToken' </td>
     <td> changeemailinfo-*.html, changeemailinfo.html, changeemailinfo-default-*.html, changeemailinfo-default.html </td>
     <td> This will validate the confirmToken and save the new e-mail if the validation will be successful.
       The response will be the HTTP status code and the previously updated user if successful. </td>
 </tr>
</table>

