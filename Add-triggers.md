JUVO Mail editor is build to allow users simple modifications of wordpress native mailings. To make the system as fexible as possible we introduced "triggers". Each mail template created in the wordpress backend can be associated with multiple triggers. 

## Triggers are terms
We have introduced a new taxonomy `juvo-mail-trigger`. Terms need to be associated with this taxonomy. All terms have a set of default custom fields that specify the **default and fallback values** of templates associated with this trigger.

## How triggers are added
The plugins creates a cron event in wordpress that periodicall syncs all triggers added with the terms in the database. Every trigger even the natives ones are added by using the `juvo_mail_editor_trigger` filter. The only parameters passed is an array containing instanced of the `JUVO_MailEditor\Trigger` class.

What you will need to do is creating an instance of `JUVO_MailEditor\Trigger` and pushing it to the array.

### Currently available trigger properties
| Property| Type | Description
|---|---|---|
| `alwaysSent`| `bool` | Determines if a mail should be send even if no template is associated with the trigger. This i generally used for critial informations like the "new_user" |
| `subject`| `string` | Default subject. Placeholders supported. |
| `content` | `string` | Default content. Placeholders supported. |
| `recipients` | `string` | Default recipients. Separated by comma. Placeholders supported. |
| `placeholders` | `array` | Array of placeholders. The key will be used as the placeholder. Supports callbacks for values. |

## Example
To create a new trigger you need to pass the "friendly name" and a unique slug as parameters. 
```php
use JUVO_MailEditor\Trigger;
add_filter("juvo_mail_editor_trigger", function(array $triggers): array {
	$trigger = new Trigger( "My Awesome Trigger", "awesome_trigger_slug" );
	$triggers[] = $trigger;
	return $triggers;
});
```
The trigger we just added is simply a blank term without any defaults set. You can already choose it in your template

### Advanced example
```php
use JUVO_MailEditor\Trigger;
add_filter("juvo_mail_editor_trigger", function(array $triggers): array {

	$placeholders = [
		"foo" => "bar"
	];

	$trigger = new Trigger( "My Awesome Trigger", "awesome_trigger_slug" );
	$trigger
		->setAlwaysSent( false )
		->setSubject( "Whoop whoop i am the subject" )
		->setContent( "I am the awesomely triggered content" )
		->setRecipients( "{{CONTEXT}}" )
		->setPlaceholders( $placeholders );
	$triggers[] = $trigger;
	return $triggers;
});
```