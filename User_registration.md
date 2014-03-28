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
        <td> /registration </td>
        <td> GET </td>
        <td> - </td>
        <td> - </td>
        <td> - </td>
        <td> Will provide a HTML form with the required fields for registration including validation.
         The request will be submitted to the URL configured in the 'osiam.html.register.url' parameter. </td>
    </tr>
    <tr>
        <td> /registration </td>
        <td> POST </td>
        <td> - </td>
        <td> - </td>
        <td> registration-*.html, registration.html, registration-default-*.html, registration-default.html </td>
        <td> Will create the user with activation token. After the User is created he will be send to the  
         registrationSuccess.html page. The user will be disabled until email confirmation and he is not able 
         to login yet. Also a email will be send to the user with the link pointing to the  
        'osiam.mail.register.linkprefix' config parameter</td>
    </tr>
    <tr>
        <td> /registration/activation </td>
        <td> GET </td>
        <td> - </td>
        <td> 'userId', 'activationToken' from the email's confirmation link. </td>
        <td> - </td>
        <td> The activation token will be validated and the user will be enabled for login if the validation 
         was successful. After the User is activated he will be send to the activationSuccess.html page.
 </td>
    </tr>
</table>