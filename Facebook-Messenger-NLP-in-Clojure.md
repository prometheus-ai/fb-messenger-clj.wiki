This is Facebook's NLP Example on how to [handle a message with entities](https://developers.facebook.com/docs/messenger-platform/built-in-nlp#handling_entities) ported to `Clojure`. Learn more about Facebook Messenger's Built-in NLP in the [Official Docs](https://developers.facebook.com/docs/messenger-platform/built-in-nlp).

Via Facebook:
```
By default, Messenger's built-in NLP detects the
following entities in English only:

* Greetings
* Thanks
* Bye
* Date
* Time
* Amount of money
* Phone number
* Email address
```

![Facebook Messenger's Built-in NLP](https://github.com/prometheus-ai/fb-messenger-clj/blob/master/doc/fb-messenger-nlp.png)

**Enable Facebook Messenger's Built-in NLP**

Follow the steps in this [section](https://developers.facebook.com/docs/messenger-platform/built-in-nlp#enabling_nlp) to enable NLP.

**Example Usage in Clojure**

Via Facebook:
```
In your message webhook, you can update the logic used
to respond to messages by taking advantage of DefaultNLP.

For example, if you have a handleMessage() function in your
webhook that responds to each message received, you can use
the greeting entity to send an appropriate response.

… Replicate this logic for other entities, and you
will be on your way to using built-in NLP!
```

In the [prometheus-ai/prometheus-sample](https://github.com/prometheus-ai/prometheus-sample) you would add this to  the `on-message` handler in [bot.clj](https://github.com/prometheus-ai/prometheus-sample/blob/master/src/prometheus_sample/bot.clj#L10-L19).

For example, the message, "bye, see you tomorrow at 4pm" would include the following entities:

```
{...,
  nlp: {
    entities: {
      "datetime": [
        {
          "confidence": 0.97249440664957,
          "values": ["..."],
          "value": "2017-05-10T14:00:00.000-07:00",
          "grain": "hour","type": "value"
        }
      ],
      "greetings": [
        {
          "confidence": 0.78910905105147,
          "value": "true"
        }
      ]
    }
  }
}
```

```clj
(defn firstEntity [nlp name]
  (let [nlp-entities (get-in nlp [:entities])
        nlp-entities-name (get nlp-entities name)
        nlp-entities-name-extract (first nlp-entities-name)]
    (and nlp nlp-entities nlp-entities-name nlp-entities-name-extract)))
```

```clj
(defn on-message [payload]
  (println "on-message payload:")
  (println payload)
  (let [sender-id (get-in payload [:sender :id])
        recipient-id (get-in payload [:recipient :id])
        time-of-message (get-in payload [:timestamp])
        message-text (get-in payload [:message :text])
        nlp (get-in payload [:message :nlp])
        greeting (firstEntity nlp :greetings)]
    (cond
      ; check greeting is here and is confident
      (and greeting (> (get greeting :confidence) 0.7)) (println "Hi Facebook NLP, you are a 'greeting'! :)"))
      ; message fallback
      :else (msg/text-fallback sender-id))))
```