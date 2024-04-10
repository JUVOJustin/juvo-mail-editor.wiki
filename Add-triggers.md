JUVO Mail editor is build to allow users simple modifications of WordPress native mailings. To make the system as
flexible as possible, we introduced "triggers". Each mail template created in the WordPress backend can be associated
with multiple triggers.

## How triggers are added

The plugins creates a cron event in WordPress that periodically syncs all triggers added with the terms in the database.
Every trigger, even the natives ones, are added by adding them to the global registry.

What you will need to do is passing your trigger info to the
registries `set(string $name, string $slug, string $mailHook = '')` method.

## Register the trigger

To create a new trigger, you need to pass the "friendly name" and a unique slug as parameters. In this example, we are
adding a trigger with the slug "*awesome_trigger_slug*". Make sure to register the triggers earliest on the `init` hook with a priority of 20. The last parameter of the set method is optional, but strongly recommended if your email implementation follows the [best practice](https://github.com/JUVOJustin/juvo-mail-editor/wiki/Sending-process#best-practice-implementation). 

```php
add_action( 'init', function() {
    if ( class_exists( "JUVO_MailEditor\\Trigger_Registry" ) ) {
        JUVO_MailEditor\Trigger_Registry::getInstance()
            ->set( "My Awesome Trigger", "awesome_trigger_slug", 'awesome_trigger_mail_hook' );
    }, 20 );
}
```
### 

## Providing context

Most of the time you have context you want to pass to your mail templates. For this, we can use the
triggers `setContext( array $context )` method. Just execute it wherever your context can be achieved like this:

```php
JUVO_MailEditor\Trigger_Registry::getInstance()->get( 'awesome_trigger_slug' )
    ->setContext( [ "param1" => 'value1', 'param2' => 'value2' ] );
```

If the mailHook is set, the plugin will hook into that function and modify the mail. Most of these mailHooks provide the
contextual data. In that can you can simply do something like:

```php
add_filter( "my_optional_mail_hook", function( array $email, string $param1, string $param2 ) {

    // Check if mail editor is installed and active
    if ( class_exists( "JUVO_MailEditor\\Trigger_Registry" ) ) {
        Trigger_Registry::getInstance()->get( awesome_trigger_slug )
                        ->setContext( [  "param1" => $param1, 'param2' => $param2 ] );
    }

    return $email;
}, 10, 3 );
```

## Adding placeholders to templates

At this point you might be wondering "What to use the context for"? We can add custom placeholders for complex logic
inside our mail templates.
Utilizing the `juvo_mail_editor_{$trigger_slug}_placeholders` filter allows us to add custom placeholder. In the
following example our placeholder will be a simple string.

*Note: There might be cases where the context is not set. In this case still return the placeholder with an empty string
as value. This allows other parts of the code to fetch all available placeholders even when not in mail context.*

```php
add_filter( "juvo_mail_editor_awesome_trigger_slug_placeholders", function(array $placeholders, ?array $context) {
    $placeholders = array_merge( $placeholders, array(
        'combined_params' => ""
    ) );

    if ( empty( $context ) ) {
        return $placeholders;
    }

    if ( !empty( $context['param1'] ) &&  !empty( $context['param2'] ) ) {
        $placeholders['combined_params'] = {$context['param1']} {$context['param2']};
    }

    return $placeholders;
}, 1, 2 );
```

## Set the mails language

You wondered about multilanguage? Don´t worry. JUVO Mail Editor is fully compatible with WPML. To set the language of
the mail, you can use the `juvo_mail_editor_{$triggerSlug}_language` filter. This allows to set the locale of the mail to the given
language. If the language is not set, the blog´s language of the site will be used.

In this example the context contains an instance of WP_User. We are using the `juvo_mail_editor_user_language` builtin filter to determine the users language based on the users meta data.
The builtin callback can be found here:
- https://github.com/JUVOJustin/juvo-mail-editor/blob/1ad8d6cd23c9dda1df245d38242ec918b6340852/src/Integrations/Language.php#L15
- https://github.com/JUVOJustin/juvo-mail-editor/blob/1ad8d6cd23c9dda1df245d38242ec918b6340852/src/Integrations/WPML.php#L10

```php
add_filter( "juvo_mail_editor_awesome_trigger_slug_language", function(string $blogLocale, array $context) {
    if ( !empty( $context['user'] ) && $context['user'] instanceof WP_User ) ) {
        return apply_filters( "juvo_mail_editor_user_language", '', $context['user'] );
    }

    return $blogLocale;
}, 1, 2 );
```