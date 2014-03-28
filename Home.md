At the Moment the add on self administration is not ready to be deployed and to be used as single project. If you like to use the self administration anyway please use earlier version integrated in the OSIAM server. The needed information can be found at https://github.com/osiam/server/wiki/OSIAM-Registration-Module-until-version-0.17.1

This addon for the [OSIAM server](https://github.com/osiam/server/wiki) contains the OSIAM self adminsitration functionality.


* [Deployment](https://github.com/osiam/addon-self-administration/wiki/deployment)
* [Configuration](https://github.com/osiam/addon-self-administration/wiki/configuration)
* [User Registration](https://github.com/osiam/addon-self-administration/wiki/user_registration)
* [Password change](https://github.com/osiam/addon-self-administration/wiki/password_change)
* [change of primary email adress](https://github.com/osiam/addon-self-administration/wiki/configuration)

The functionality consists of three parts:

* user registration
* change user password
* change user primary email address

# Deployment and configuration

## Preconditions
This module needs a pre-installed mail server on the current System. The configuration is up to the operator, apart from the important parts for this module. These are the SMTP-port and the hostname. More information on the configuration in the following chapters.

## The operating system

Please install at least version 0.19 of the [OSIAM server](https://github.com/osiam/server/wiki/detailed_reference_installation).

**TODO installing addon-self-administration needs to be rewritten after the release location is known**

```
We recommend to choose the latest OSIAM release version.
 * Release Repository: http://maven-repo.evolvis.org/releases/org/osiam/
 * GitHub Release Tags: https://github.com/osiam/server/releases

Download the OSIAM .war file for the registration-module

`$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-registration-module/<VERSION>/osiam-registration-module-<VERSION>.war`

and the OSIAM sources

`$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-registration-module/<VERSION>/osiam-registration-module-<VERSION>-sources.jar`

and unpack the sources

`$ unzip osiam-registration-module-<VERSION>-sources.jar`
```

## Database setup

For the registration you need to add some extension fields into the database otherwise it will not work.

The extension is configured with it's own namespace and will not conflict user defined extensions.

Start the database commandline:

`$ sudo -u postgres psql`

Now insert it as user osiam by calling

`$ psql -f ./sql/registration_extension.sql -U osiam`

while being in the directory where you unpacked the sources.


## Configuring OSIAM

For the registration module OSIAM needs some configuration values. Create the file

`/etc/osiam/osiam-self-administration.properties`

with content based on this [example](https://github.com/osiam/addon-self-administration/blob/master/example/osiam-self-administration.properties)

### Configuration values

#### Explanation

**org.osiam.mail.from**

The sender address from where the emails will be send to the user.

**org.osiam.mail.*.linkprefix**
(*register, *changeemail, *lostpassword)

The controller action URL on the client side where the link will point to.
This must be on client side and should not point directly to the osiam registration module due to security issues.
The URL must end with either a '?' or a '&' character. This depends on whether you already have some parameters or not.
If you don't have any url parameters add the '?' character otherwise the '&' character.

Here some examples:
 * http://localhost:1234/client/action?
 * http://localhost:1234/client/action?someParameter=value&

**org.osiam.html.*.url**
(*register, *changeemail, *lostpassword)

The controller action URL on the client side where the call arrives, submitted by the HTML from.
This must be a URL on client side and should not point directly to the osiam registration module due to security issues.

**org.osiam.scim.extension.urn**

The urn which should used e.g. urn:scim:schemas:osiam:1.0:Registration

**org.osiam.scim.extension.field.***

The name of the extension field for the specific field.
* *activationtoken
* *onetimepassword
* *emailconfirmtoken
* *tempemail: This extension field used for temporally save the new email until this email is confirmed

**org.osiam.mail.server.***
* *.smtp.port=25
* *.host.name=http://www.example.org
* *.username
* *.password
* *.smtp.starttls.enable=true
* *.smtp.auth=true
* *.transport.protocol=smtp

## Deployment into the application server
To deploy the addon-self-administration into Tomcat server the downloaded .war files need to be renamed and moved into Tomcat's webapp directory:

`$ sudo mv osiam-auth-server-<VERSION>.war /var/lib/tomcat7/webapps/osiam-auth-server.war`

For further information on Tomcat's configuration and how to add the /etc/osiam folder to the classpath, [read this section](https://github.com/osiam/server/wiki/detailed_reference_installation#wiki-deployment-into-the-application-server):

## Email templating
We integrated [thymeleaf](http://www.thymeleaf.org) template engine for
creating email templates. Thymeleaf has a great integration with the actual version 4.0 of the Spring Framework which we use.

### Template resolving

For the three mechanisms mentioned below, we created default templates in english and german as HTML files. The default template language is english. You can have a look to the templates in the [resources folder](https://github.com/osiam/server/tree/5eab9fc54e2327b58f4a15673a79d66419bea511/registration-module/src/main/resources/registration-module/template/mail).

The template file retrieving will be explained by the example of the registration email. First we check the classpath for template files resolved by the following order:
 * **registration-*.html**: Your registration email template with a specified language. You have to set the language code in the locale of the SCIM User Object and choose a standard language code (e.g. 'en') which is listed here: [Supported Locales](http://www.oracle.com/technetwork/java/javase/javase7locales-334809.html) e.g. registration-en.html
 * **registration.html**: Your registration email template which will be taken, if the locale of the user is not set or the file with the language code not found. Could be your default language template, so you have to care only about one language file.
 * **registration-default-de.html**: The default template provided by OSIAM in german. Make sure you don't name your file like this since it can't be predicted which file will be taken from the container.
 * **registration-default.html**: The default template provided by OSIAM in english, this file should also not be overriden.

If you like to change also the other three email templates, you have to create files with the same concept mentioned above, but with the specific file name:

 * **changeemail.html** and **changeemail-*.html**
 * **changeemailinfo.html** and **changeemailinfo-*.html**
 * **lostpassword.html** and **lostpassword-*.html**

You have to copy all your template files with the folder: ```addon-self-administration/template/mail``` which you have to add to /etc/osiam or your the osiam-self-administration.properties file. You have to configure your container like mentioned above, we recommend to take the /etc/osiam folder.

### Template engine
Thymeleaf provides a wide range of functionality, which is explained in the [documentation](http://www.thymeleaf.org/doc/html/Using-Thymeleaf.html). So we just explain a few things, so you can handle your own templates.

Thymeleaf is a engine that render your java objects which referenced in your templates into readable text and also provide a wide range of logical functionality. You write standard HTML, but with some extensions of the thymeleaf engine. With thymeleaf you add th:* attributes to HTML elements and have access to the java object attributes by the ${object.attribute}-expression. This will just be rendered, if this expression is in an th:*-tag ([short introduction](http://www.thymeleaf.org/standarddialect5minutes.html) to the tags).
To show you an example, we will have a look at the [userinfos template file](https://github.com/osiam/addon-self-administration/blob/server/src/main/resources/registration-module/template/mail/userinfos-en.html) There we have access to the attributes of an object or in this example to the SCIM user object:

`<span id="greeting" th:remove="tag" th:text="${user.name} ? (${user.name.formatted}?: 'Sir or Madam') : 'Sir or Madam'"></span>`

You have access to all attributes of the user which have a getter and also with an infinity depth of object graph (e.g. (java)user.getName().getFormatted() >> (thymeleaf)user.name.formatted). In the above example, the complex name object attribute of the SCIM user will be null checked and also the formatted attribute of the name with [elvis operator](http://www.thymeleaf.org/doc/html/Using-Thymeleaf.html#default-expressions-elvis-operator)

Actually we provide access in the template to the SCIM user, so all attributes of the user could be used to extract in your own template. You also could access the specific [link](https://github.com/osiam/addon-self-administration/wiki#wiki-explanation) for the email e.g. osiam.mail.register.linkprefix which you can set in the osiam-registration.properties. Just add this thymeleaf magic in your template file:

`<a th:href="@{${registerlink}}" th:text="@{${registerlink}}"></a>`

For the other mechanisms and their emails, you have access to the following links:
* [activatelink](https://github.com/osiam/addon-self-administration/blob/master/src/main/resources/addon-self-administration/template/mail/changeemail-default.html): Change email
* [lostpasswordlink](https://github.com/osiam/addon-self-administration/blob/master/src/main/resources/addon-self-administration/template/mail/lostpassword-default-de.html): Password lost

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

