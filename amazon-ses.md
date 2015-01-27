# Amazon SES

Amazon Simple Email Service is a great service to send emails.  
Garp provides a couple of ways to interact with the service.

## Using regular `Zend_Mail`

Garp offers `Garp_Mail_Transport_AmazonSes` to use in tandem with `Zend_Mail`. This is the preferred way of sending emails thru SES.

```php
$mail = new Zend_Mail('utf-8');
$mail->setSubject('Hello there!');
$mail->setBodyText('This would be the text version');
$mail->setBodyHtml('This would be the <strong>HTML version</strong>');
$mail->setFrom(Zend_Registry::get('config')->amazon->ses->fromAddress);
$mail->addTo('theguy@his-crib.compton');

$mail->send(new Garp_Mail_Transport_AmazonSES(
	array(
		'accessKey' => Zend_Registry::get('config')->amazon->ses->accessKey,
		'privateKey' => Zend_Registry::get('config')->amazon->ses->secretKey
	), 'https://email.eu-west-1.amazonaws.com'
));
```

Because the transport is separate, it's easy to insert a mock transport when unit testing your app.

## Using `Garp_Service_Amazon_Ses`

For a long time this was the preferred way of sending email thru the service. Its documentation is still here for historical purposes, but using `Garp_Mail_Transport_AmazonSes` as described above is just a much better idea in general.

Do note that `Garp_Service_Amazon_Ses` provides some administrative functions that can be useful.

## Configuring the email service

First off, you'll need an Amazon SES account. To send mail from or to addresses which are not validated by an email link, you'll need production access. Most of the time, the permit is assigned the next working day, but it might take longer.

The security credentials from this account should be inserted into application.ini:

```
amazon.ses.accessKey = "AKIAJHH2JPAXXXXXXX"
amazon.ses.secretKey = "jLRWG84OLK+hPBszZeFXXXXXXXXXXXXXXXX"
amazon.ses.fromAddress = "me@my-crib.compton"
```


## Sending email
```php
$ses = new Garp_Service_Amazon_Ses();
$success = $ses->sendEmail(array(
     'Destination' => 'my-homey@his-crib.compton',
     'Message' => array(
          'Text' => 'This would be the text version',
          'Html' => 'This would be the <strong>HTML version</strong>'
     ),
     'Subject' => 'A glorious message',
     'Source' => 'Big boii <me@my-crib.compton>',
     'ReplyToAddresses' => array('my-secretary@my-crib.compton')
));
```

## Sending raw emails

If you need more control over the headers and such, you can use the `sendRawEmail()` method.
```php
$ses = new Garp_Service_Amazon_Ses();
$response = $ses->sendRawEmail(array(
     'Destinations' => array('yo-momma@killa-cali.com'),
     'RawMessage' => 'HNlbnQgdXNpbmcgU2VuZFJhd0VtYWlsLg==',
     'Source' => 'me@my-crib.compton'
));
```

## Administrative functions

There are various administrative functions to manage your SES account:

```php
$ses = new Garp_Service_Amazon_Ses();
$response = $ses->deleteVerifiedEmailAddress('me@my-crib.compton');
$response = $ses->getSendQuota();
$response = $ses->getSendStatistics();
$response = $ses->listVerifiedEmailAddresses();
$response = $ses->verifyEmailAddress('me@my-crib.compton');
```

These are all available from the commandline as well:

```
$ g ses verify me@my-crib.compton
$ g ses delete me@my-crib.compton
$ g ses listAddresses
$ g ses quota
$ g ses stats
```

## Unit testing

There's also `Garp_Service_Amazon_SesMock`. This can be used when unit testing. It doesn't send the actual mail but saves the HTTP API request it would've normally done.

```php
// In your test file:
// Execute some code that would normally send 4 emails

$mockMailer = new Garp_Service_Amazon_SesMock();
$this->assertCount(4, $mockMailer->getRequests());

// Get requests by index in order they're made (1 means the second request)
$this->assertEquals('that-guy@his-crib.compton', $mockMailer->getRequest(1)['Destination']['To']);
```

