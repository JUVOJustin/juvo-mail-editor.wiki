# Actions
1. `juvo_mail_editor_send`

   Usage:
   ```php
   do_action('juvo_mail_editor_send', string $trigger, array $context);
   ```
   Triggers the sending of emails directly without hooking into wp_mail. `$trigger` is the string identifier for the email trigger and `$context` is the contextual array data.

# Filters
1. `juvo_mail_editor_{$triggerSlug}_language`

   Usage:
   ```php
   apply_filters("juvo_mail_editor_{$triggerSlug}_language", string $blogLocale, array $context);
   ```
   Filters the language locale for the email trigger.

2. `juvo_mail_editor_{$triggerSlug}_recipients`

   Usage:
   ```php
   apply_filters("juvo_mail_editor_{$triggerSlug}_recipients", array $recipients, array $context);
   ```
   Filters the recipients for the email based on the trigger.

3. `juvo_mail_editor_{$triggerSlug}_message`

   Usage:
   ```php
   apply_filters("juvo_mail_editor_{$triggerSlug}_message", string $content, array $context);
   ```
   Filters the email message content based on the trigger.

4. `juvo_mail_editor_{$triggerSlug}_subject`

   Usage:
   ```php
   apply_filters("juvo_mail_editor_{$triggerSlug}_subject", string $subject, array $context);
   ```
   Filters the email subject based on the trigger.

5. `juvo_mail_editor_{$triggerSlug}_placeholders`

   Usage:
   ```php
   apply_filters("juvo_mail_editor_{$triggerSlug}_placeholders", array $placeholders, array $context);
   ```
   Filters the placeholders used in the email content.

6. `juvo_mail_editor_{$triggerSlug}_headers`

   Usage:
   ```php
   apply_filters("juvo_mail_editor_{$triggerSlug}_headers", array $headers, array $context);
   ```
   Filters the email headers based on the trigger.

7. `juvo_mail_editor_{$triggerSlug}_attachments`

   Usage:
   ```php
   apply_filters("juvo_mail_editor_{$triggerSlug}_attachments", array $attachments, array $context);
   ```
   Filters the email attachments based on the trigger.

8. `juvo_mail_editor_after_recipients_placeholder`

   Usage:
   ```php
   apply_filters('juvo_mail_editor_after_recipients_placeholder', array $repicients, string $triggerSlug, array $context);
   ```
   Filters recipients after placeholders have been replaced.

9. `juvo_mail_editor_after_content_placeholder`

   Usage:
   ```php
   apply_filters('juvo_mail_editor_after_content_placeholder', string $content, string $triggerSlug, array $context);
   ```
   Filters content after placeholders have been replaced.

10. `juvo_mail_editor_after_subject_placeholder`

    Usage:
    ```php
    apply_filters('juvo_mail_editor_after_subject_placeholder', string $subject, string $triggerSlug, array $context);
    ```
    Filters subject after placeholders have been replaced.
