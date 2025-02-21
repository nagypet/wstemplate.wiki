In the `spvitamin` package there is a command-line utility which can encrypt and decrypt passwords. Build the pwdtool first with `./gradlew clean dist`, and copy the whole folder into some other place, where you will set the project-specific salt. **Example**: `wstemplate/util/pwdtool`.

In the `application-properties` you can set this value:

```
crypto.secret=M=_a&4wc%US73k#Bqt-;,2
```

This page can be used to generate a strong password: https://passwordsgenerator.net/

Then you start the tool as follows:

```
c:\np\github\wstemplate\util\pwdtool\bin>pwdtool --encrypt adminpassword
ENCRYPT 'adminpassword' with secret key 'M=_a&4wc%US73k#Bqt-;,2'
RESULT: '9SjhnsH3OEsXKHa+Im8chg=='```

Please ensure, that you use the same key in your application.yml, so that your application can successfully decode secrets.
