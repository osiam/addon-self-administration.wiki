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

**org.osiam.auth.client.id=**

The id of the self administration client.

For the standard example installation it will 'example-client'

**org.osiam.auth.client.secret**

The secret of the self administration client:

For the standard example installation it will 'secret'

**org.osiam.auth.client.scope=**

The needed scopes of the self administration client:

For the standard example installation you can put in 'GET,POST,PUT,PATCH,DELETE'

**org.osiam.html.form.usernameEqualsEmail=**

Configures if the email address of the user is taken as username or if he can type in a separate user name.
The value can be true of false. The default value is true.

**org.osiam.html.form.password.length=**

Describes the min length of the password of the user. The default is 8.

**org.osiam.html.form.fields=**

To be sure that only fields of an User will be saved in the database the wanted fields can be configured here.

There are some standard fields that don't need (and can't) be configured.

The email and the password are always part of the selfadministration. If the value org.osiam.html.form.usernameEqualsEmail is set to false the username is also part of the selfadministration.
 
If you are using the standard registration.html template these fields also configure which fields will be shown in the web browser.

A list of all possible fields is:

org.osiam.html.form.fields=formattedName\
,familyName\
,givenName\
,middleName\
,givenName\
,honorificPrefix\
,honorificSuffix\
,displayName\
,nickName\
,profileUrl\
,title\
,preferredLanguage\
,locale\
,timezone\
,confirmPassword\
,email\
,phoneNumber\
,im\
,photo\
,formattedAddress\
,streetAddress\
,locality\
,region\
,postalCode\
,country

You can also use your own extension fields in the self administration.
org.osiam.html.form.fields=extensions['urn:client:extension'].fields['age']
