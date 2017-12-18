There are over 50.000 existing Alexa skills yet on Amazon. You can ask for coffee of the day or make your home smarter by activating the corresponding skill. To create a more personalized experience we started to build an own Alexa skill.

**What is AWS Lambda?**

AWS Lambda lets you run code without provisioning or managing servers. You pay only for the compute time you consume - there is no charge when your code is not running. With Lambda, you can run code for virtually any type of application or backend service - all with zero administration. Just upload your code and Lambda takes care of everything required to run and scale your code with high availability. You can set up your code to automatically trigger from other AWS services or call it directly from any web or mobile app.

**What Is an Alexa Skill?**

Alexa is Amazon’s voice service and the brain behind tens of millions of devices like the Amazon Echo, Echo Dot, and Echo Show. Alexa provides capabilities, or skills, that enable customers to create a more personalized experience. There are now more than 25,000 skills from companies like Starbucks, Uber, and Capital One as well as other innovative designers and developers.

**_Database for measurements_**

**_Implementation via Alexa Skill Kit_**

The first step in building a new skill is to decide what your skill will do. The functionality you want to implement determines how your skill integrates with the Alexa service and what you need to build. The Alexa Skills Kit supports building different types of skills.
To implement a new custom Alexa skill we need to implement our built-in intent, you need to add the intent to your intent schema, then add handling for the intent to your code.

- **__Intent Schema:__**

```ruby {
  "intents": [
    {
      "intent": "anleitung"
    },
    {
      "intent": "ThermosIntent"
    },
    {
      "intent": "best"
    },
    {
      "intent": "wasser"
    },
    {
      "intent": "alt"
    },
    {
      "intent": "AMAZON.PauseIntent"
    },
    {
      "intent": "AMAZON.ResumeIntent"
    }
  ]
}
```

Sample Utterances Syntax
Sample utterances map the phrases the user can speak to the intents you have defined. They are written as lines in a plain text file.

- **__Sample Utterances__**
```
anleitung wie mache ich kaffee
anleitung für kaffee
anleitung kaffee kochen
anleitung anleitung zum kaffee kochen
anleitung anleitung kaffee
anleitung anleitung
best wer ist der kaffe chef
wasser gibt es noch kaffee
wasser noch kaffee
wasser ob noch kaffee gibt
wasser gib mir kaffee
wasser kaffee übrig
wasser wie viele kaffee
wasser kaffee da
wasser kaffe noch da
wasser kaffee vorhanden
wasser gibts kaffee
wasser hats kaffee
alt ist der kaffee frisch
alt wie alt ist der kaffee
alt wann wurde der kaffee gekocht
alt ist der kaffee neu
alt noch frisch
alt wann kaffee
alt wann gekocht
alt noch geniessbar
```

