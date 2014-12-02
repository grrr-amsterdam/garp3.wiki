# Configuring the email service

First off, you'll need an Amazon SES account. To send mail from or to addresses which are not validated by an email link, you'll need production access. Most of the time, the permit is assigned the next working day, but it might take longer.

The security credentials from this account should be inserted into application.ini:

```
amazon.ses.accessKey = "AKIAJHH2JPAXXXXXXX"
amazon.ses.secretKey = "jLRWG84OLK+hPBszZeFXXXXXXXXXXXXXXXX"
amazon.ses.fromAddress = "me@my-crib.compton"
```


# Sending email
```
<?php
$ses = new Garp_Service_Amazon_Ses();
$success = $ses->sendEmail(array(
     'Destination' => 'my-homey@his-crib.compton',
     'Message' => array(
          'Text' => 'Hallo deze is gestuurd dmv de API',
          'Html' => 'Groetjes, <strong>API</strong>'
     ),
     'Subject' => 'Een fantastisch bericht',
     'Source' => 'Big boii <me@my-crib.compton>',
     'ReplyToAddresses' => array('my-secretary@my-crib.compton')
));
?>
```



# Sending raw emails

If you need more control over the headers and such, you can use the sendRawEmail() method.
```
<?php
$ses = new Garp_Service_Amazon_Ses();
$response = $ses->sendRawEmail(array(
     'Destinations' => array('yo-momma@killa-cali.com'),
     'RawMessage' => 'HNlbnQgdXNpbmcgU2VuZFJhd0VtYWlsLg==',
     'Source' => 'me@my-crib.compton'
));
?>
```

# Administrative functions
```
<?php
$ses = new Garp_Service_Amazon_Ses();
$response = $ses->deleteVerifiedEmailAddress('me@my-crib.compton');
$response = $ses->getSendQuota();
$response = $ses->getSendStatistics();
$response = $ses->listVerifiedEmailAddresses();
$response = $ses->verifyEmailAddress('me@my-crib.compton');
?>
```