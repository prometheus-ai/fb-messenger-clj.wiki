This is a guide on how to set up [Chatfuel](https://www.chatfuel.com) to process messages via the Chatfuel API on your server side application. And further on how to send a message to the user via Chatfuel's [Broadcasting API](http://docs.chatfuel.com/broadcasting/broadcasting-documentation/broadcasting-api) from your application.

You can easily integrate this into the Prometheus AI [Facebook Messenger Bot Sample](https://github.com/prometheus-ai/prometheus-sample).

## Process requests from Chatfuel JSON API

JSON API Plugin Configuration:

Click the `+` tab in the block where to trigger the JSON API call:

![chatfuel-plus](https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-add-card.png)

Select the JSON API Plugin:

![chatfuel-json-api](https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-json-api.png)

Add the corresponding URL to your server, in this case we use a ngrok URL for local development:

![chatfuel-json-api-plugin](https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-json-api-plugin.png)

## Handle the route in your Clojure app

In the [prometheus-ai/prometheus-sample](https://github.com/prometheus-ai/prometheus-sample) you would add this to [handler.clj](https://github.com/prometheus-ai/prometheus-sample/blob/master/src/prometheus_sample/handler.clj#L10-L16).

```clj
(defroutes app-routes
  (GET "/chatfuel" request (println request) (api/handle-chatfuel-message request))
```

## Process message & return a message to the user via the Broadcasting API

A few use cases for processing an incoming request could be to save input data into a database, process data further in a different API, process images or media attachments, …

**Chatfuel Token for Broadcasting**

Copy the broadcasting token from Chatfuel in the `Configure` tab:

![Chatfuel Broadcasting Token](https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-broadcasting-token.png)

In the [prometheus-ai/prometheus-sample](https://github.com/prometheus-ai/prometheus-sample) you would add this to [bot.clj](https://github.com/prometheus-ai/prometheus-sample/blob/master/src/prometheus_sample/bot.clj).

Define an environment variable for the `chatfuel-token` (e.g. in `profiles.clj`) and assign it to a global variable, or alternatively assign the token directly as string:

```clj
(def chatfuel-token (env :chatfuel-token))
```

**Process incoming request & Broadcasting API**

We do a `POST` request to the Chatfuel Broadcasting API with required parameters and custom attributes in `JSON`.

In the [prometheus-ai/prometheus-sample](https://github.com/prometheus-ai/prometheus-sample) you would add this to [bot.clj](https://github.com/prometheus-ai/prometheus-sample/blob/master/src/prometheus_sample/bot.clj).

```clj
(defn handle-chatfuel-message [request]
  (let [data (get-in request [:params])
        messenger-user-id (get data "messenger user id")]
    ;Process message here (save to DB, send to another API, process image, …)
    ;Broadcast a message to user(s)
    (clj-http/post (str "https://api.chatfuel.com/bots/5937eda8e4b0ef6701357a40/users/" messenger-user-id "/send?chatfuel_token=" chatfuel-token "&chatfuel_block_name=API")
      {:form-params {:booking_user "Rich Hickey"} :content-type :json})))
```

## Create the block to send to the user in Chatfuel

In this guide we named the block "API" (as seen in the URL above: `&chatfuel_block_name=API`).

![chatfuel-block-for-broadcasting](https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-block-to-broadcast.png)

![Broadcasted Message](https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-broadcasting-example.png)

Chatfuel's Broadcasting API enables you to send any block from the bot’s structure or set user attributes via an API call. Find more details on how to use it [here](http://docs.chatfuel.com/broadcasting/broadcasting-documentation/broadcasting-api).