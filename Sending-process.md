Using the mail editor is quite easy. The easiest way is to create a `Relay` class instance and call the `sendMails` function. This way all placeholders are automatically parsed and a mail for each post associated with the trigger will be sent.

```php
$relay = new JUVO_MailEditor\Relay( "myTrigger", $myPlaceholders, $context );
$relay->sendMails();
```

## Best practice implementation
You most likely want to implement, or already have implemented the native [wp_mail](https://developer.wordpress.org/reference/functions/wp_mail/) mechanism in your plugin or theme. A good example to implement a default mechanism is the [new_user_notification](https://core.trac.wordpress.org/browser/tags/5.8/src/wp-includes/pluggable.php#L2094) function of the WordPress core. To sum a best practice process up:
1. Set message
2. Set subject
3. Set recipient
4. Set headers
5. Introduce a [custom filter](https://developer.wordpress.org/reference/functions/apply_filters/) to allow modifying
6. Pass data and send with `wp_mail`

To utilize the mail editors templates we need to make sure the initial mechanism will not send any mail. We do this by emptying at least one of the required parameters of the [wp_mail](https://developer.wordpress.org/reference/functions/wp_mail/) function. Then we add our snippet from above to add our own mail sending logic.

```php
add_filter("wp_new_user_notification_email", "new_user_notification_email", 10, 2);
public function new_user_notification_email( array $email, WP_User $user ): array {

    // Check if mail editor is installed and active
    if (function_exists("run_juvo_mail_editor")) {
        $relay = new JUVO_MailEditor\Relay( "myTrigger", $myPlaceholders, $context );
        $relay->sendMails();

        return [];
    }

    // Else return default
    return $email;

}
```
In this example we return an empty array because the filter `wp_new_user_notification_email` passes an array containing all the [wp_mail](https://developer.wordpress.org/reference/functions/wp_mail/) parameters. Some core functions add a filter for each parameter. In this case, you only need to hook in one and return an empty string. 