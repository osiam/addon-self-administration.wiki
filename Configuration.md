- [Database setup](https://github.com/osiam/addon-self-administration/wiki/Configuration#database-setup)
- [Configuring OSIAM](https://github.com/osiam/addon-self-administration/wiki/Configuration#configuring-osiam)
 - [Configuration values](https://github.com/osiam/addon-self-administration/wiki/Configuration#configuration-values)
    - [org.osiam.mail.from](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiammailfrom)
    - [org.osiam.mail.*.linkprefix](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiammaillinkprefix)
    - [org.osiam.html.*.url](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamhtmlurl)
    - [org.osiam.scim.extension.urn](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamscimextensionurn)
    - [org.osiam.scim.extension.field.*](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamscimextensionfield)
    - [org.osiam.mail.server.*](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiammailserver)
    - [org.osiam.auth.client.id](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamauthclientid)
    - [org.osiam.auth.client.secret](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamauthclientsecret)
    - [org.osiam.auth.client.scope](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamauthclientscope)
    - [org.osiam.html.form.usernameEqualsEmail](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamhtmlformusernameequalsemail)
    - [org.osiam.html.form.password.length](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamhtmlformpasswordlength)
    - [org.osiam.html.form.fields](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamhtmlformfields)
    - [org.osiam.html.form.extensions](https://github.com/osiam/addon-self-administration/wiki/Configuration#orgosiamhtmlformextensions)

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

####org.osiam.mail.from

The sender address from where the emails will be send to the user.

####org.osiam.mail.*.linkprefix####
(*register, *changeemail, *lostpassword)

The controller action URL on the client side where the link will point to.
This must be on client side and should not point directly to the osiam registration module due to security issues.
The URL must end with either a '?' or a '&' character. This depends on whether you already have some parameters or not.
If you don't have any url parameters add the '?' character otherwise the '&' character.

Here some examples:
 * http://localhost:1234/client/action?
 * http://localhost:1234/client/action?someParameter=value&

####org.osiam.html.*.url
(*register, *changeemail, *lostpassword)

The controller action URL on the client side where the call arrives, submitted by the HTML from.
This must be a URL on client side and should not point directly to the osiam registration module due to security issues.

####org.osiam.scim.extension.urn

The urn which should used e.g. urn:scim:schemas:osiam:1.0:Registration

####org.osiam.scim.extension.field.*

The name of the extension field for the specific field.
* *activationtoken
* *onetimepassword
* *emailconfirmtoken
* *tempemail: This extension field used for temporally save the new email until this email is confirmed

####org.osiam.mail.server.*
* *.smtp.port=25
* *.host.name=http://www.example.org
* *.username
* *.password
* *.smtp.starttls.enable=true
* *.smtp.auth=true
* *.transport.protocol=smtp

####org.osiam.auth.client.id

The id of the self administration client.

For the standard example installation it will 'example-client'

####org.osiam.auth.client.secret

The secret of the self administration client:

For the standard example installation it will 'secret'

####org.osiam.auth.client.scope

The needed scopes of the self administration client:

For the standard example installation you can put in 'GET,POST,PUT,PATCH,DELETE'

####org.osiam.html.form.usernameEqualsEmail

Configures if the email address of the user is taken as username or if he can type in a separate user name.
The value can be true of false. The default value is true.

####org.osiam.html.form.password.length

Describes the min length of the password of the user. The default is 8.

####org.osiam.html.form.fields

To be sure that only fields of an User will be saved in the database the wanted fields can be configured here.

There are some standard fields that don't need (and can't) be configured.

The email and the password are always part of the selfadministration. If the value org.osiam.html.form.usernameEqualsEmail is set to false the username is also part of the selfadministration.
 
If you are using the standard registration.html template these fields also configure which fields will be shown in the web browser.

A list of all possible fields are:

```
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
```

So for example if your configuration looks like this:

org.osiam.html.form.fields=nickName

The String fields email, password and nickName will be shown. The field userName will not be shown becauce the default value of org.osiam.html.form.usernameEqualsEmail is true and so the email will be taken as userName.

Since you can configure the shown fields in the webbrowser with this property you don't have to delete the fields in the index.html page.

####org.osiam.html.form.extensions

I you wan't to show own extension fields in the self administration you have to do 3 things (besides from [registering](https://github.com/osiam/server/wiki/detailed_reference_installation#configuring-scim-extension) them in the database)

First you have to add them to the register.html file

To make this as easy as possible we have added a profile in the htmlfield.html file.
Like this you can add the extension field in a similar way like a standard field.

```
 <div th:replace="htmlfield :: extensioninput('<urn>', '<field>', '<type>', <required>)"></div>
```

Second to have to register the extension in the osiam-self-administration.properties file by adding them to the field org.osiam.html.form.extensions like the following

 extensions['<urn>'].fields['<field>']

third you have to add the placeholder in the language files. like the following
registration.<urn>.<field>=<placeholder>

Example:

We have the extension: urn:client:extension

This extension has the fields age and gender

We wan't to add these fields under the country field in the registration.html file.

```
<div th:replace="htmlfield :: input('country', 'text', false)"></div>
<div th:replace="htmlfield :: extensioninput('urn:client:extension', 'age', 'text', false)"></div>
<div th:replace="htmlfield :: extensioninput('urn:client:extension', 'gender', 'text', false)"></div>
```

No we register them in the osiam-self-administration.properties file

```
org.osiam.html.form.extensions=extensions['urn:client:extension'].fields['age']\
,extensions['urn:client:extension'].fields['gender']
```

At last we put the placeholder in the locale/registration.properties file

```
registration.urn\:client\:extension.age=age
registration.urn\:client\:extension.gender=gender
```

Attention! Like you see we have an : in our extension. To be able to still put it into the local file we have to escape these.