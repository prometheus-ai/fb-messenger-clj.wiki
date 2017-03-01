To respond to users using your bot, you can use the `send-text-message` function.

## Usage of `send-text-message`

To send a message to a facebook user, you can use the following function:

```clojure
  (fb-messenger.send/send-text-message "https://graph.facebook.com/v2.6" "token" "recipient-id" "text")
```

Replace the `token` with the page token you received from facebook and the `recipient-id` with the id of the user you want to send the message to. Most likely you'll send a message in response to a message you received. The received message contains the `recipient-id`.

You can also configure the base-url and the token once and only pass the other two parameters to the `send-text-message` function:

```clojure
  (fb-messenger.send/set-base-url! "https://graph.facebook.com/v2.6")
  (fb-messenger.send/set-token! "token")
  (fb-messenger.send/send-text-message "recipient-id" "text")
```

This library uses the "https://graph.facebook.com/v2.6" as a default for the `base-url`, so you do not need to set it manually if you intend to use this version of the facebook graph API. 