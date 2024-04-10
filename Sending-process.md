# Best practice implementation
You most likely want to implement, or already have implemented, the native [wp_mail](https://developer.wordpress.org/reference/functions/wp_mail/) mechanism in your plugin or theme. A good example to implement a default mechanism is the [new_user_notification](https://core.trac.wordpress.org/browser/tags/5.8/src/wp-includes/pluggable.php#L2094) function of the WordPress core. To sum a best practice process up:
1. Set message
2. Set subject
3. Set recipient
4. Set headers
5. Introduce a [custom filter](https://developer.wordpress.org/reference/functions/apply_filters/) to allow modifying
6. Pass data and send with `wp_mail`

To utilize the mail editors templates, the plugin can now hook into your filter and modify the email data. The filter must be passed to the set method of the Registry. As an example, here is how this looks like for the `wp_new_user_notification_email`:

```php
add_action( 'init', function() {
    if ( class_exists( "JUVO_MailEditor\\Trigger_Registry" ) ) {
        JUVO_MailEditor\Trigger_Registry::getInstance()
            ->set( "New User", "new_user", 'wp_new_user_notification_email' );
    }, 20 );
}
```
🎉 That's it. From here on, you can use the editor to modify your e-mails content in the WordPress Backend


# Manually triggering the sending process
In some cases, you might want full control and decide when to send which email. For this, you can use the `juvo_mail_editor_send` action. It allows triggering the sending process of a mail template. You can also pass parameters.

Here is a brief example where we are working around the `wp_new_user_notification_email` mail by making the filter return an empty array. In our code, we can now manually trigger our own mail template. 
```php
add_filter("wp_new_user_notification_email", "new_user_notification_email", 10, 2);
public function new_user_notification_email( array $email, WP_User $user ): array {

    // Check if mail editor is installed and active
    if (function_exists("run_juvo_mail_editor")) {
        do_action( "juvo_mail_editor_send", "myTrigger", [ "user" => $user ]);
        return [];
    }

    // Else return default
    return $email;

}
```