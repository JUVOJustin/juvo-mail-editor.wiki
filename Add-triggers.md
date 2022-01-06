JUVO Mail editor is build to allow users simple modifications of WordPress native mailings. To make the system as flexible as possible, we introduced "triggers". Each mail template created in the WordPress backend can be associated with multiple triggers. 

## Triggers are terms
We have introduced a new taxonomy `juvo-mail-trigger`. Terms need to be associated with this taxonomy. 

## How triggers are added
The plugins creates a cron event in WordPress that periodically syncs all triggers added with the terms in the database. Every trigger, even the natives ones, are added by using the `juvo_mail_editor_trigger` filter. The only parameters passed is an array containing instanced of the `JUVO_MailEditor\Trigger` class.

What you will need to do is creating an instance of `JUVO_MailEditor\Trigger` and pushing it to the array.

## Example
To create a new trigger, you need to pass the "friendly name" and a unique slug as parameters. In this example we are adding a trigger with the slug "*awesome_trigger_slug*".
```php
use JUVO_MailEditor\Trigger;
add_filter("juvo_mail_editor_trigger", function(array $triggers): array {
	$trigger = new Trigger( "My Awesome Trigger", "awesome_trigger_slug" );
	$triggers[] = $trigger;
	return $triggers;
});