This is a guide on how to set up [Chatfuel](https://www.chatfuel.com) to process messages via the Chatfuel API on the server side. And further on how to send a message to the user via Chatfuel's [Broadcasting API](http://docs.chatfuel.com/broadcasting/broadcasting-documentation/broadcasting-api) on the server side.

## Process requests from Chatfuel JSON API

JSON API Plugin Configuration:

Click the `+` tab:
[[https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-add-card.png|alt=chatfuel-plus]]

Select the JSON API Plugin:
[[https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-json-api.png|alt=chatfuel-json-api]]

Add the corresponding URL to your server, in this case we use a ngrok URL for local development:
[[https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-json-api-plugin.png|alt=chatfuel-json-api-plugin-config]]

## Handle the route in your Clojure app

```clj
(defroutes app-routes
  (GET "/chatfuel" request (println request) (api/handle-chatfuel-message request))
```

## Process message & return a message to the user via the Broadcasting API

A few use cases for processing an incoming request could be to save input data into a database, process data further in a different API, process images or media attachments, …

**Chatfuel Token for Broadcasting**

+ image of chatfuel token

```clj
(def chatfuel-token (env :chatfuel-token))
```

**Process incoming request & Broadcasting API**

We do a `POST` request to the Chatfuel Broadcasting API with required parameters and custom attributes in `JSON`.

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

[[https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/chatfuel-block-to-broadcast.png|alt=chatfuel-block-for-broadcasting]]

Chatfuel's Broadcasting API enables you to send any block from the bot’s structure or set user attributes via an API call. Find more details on how to use it [here](http://docs.chatfuel.com/broadcasting/broadcasting-documentation/broadcasting-api).