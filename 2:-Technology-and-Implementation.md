There are over 25.000 existing Alexa skills yet on Amazon. You can ask for coffee of the day or make your home smarter by activating the corresponding skill. To create a more personalized experience we started to build an own Alexa skill.

**AWS Lambda**

AWS Lambda runs the code without provisioning or managing servers. Only the consumed time has to be paid and there is no charge when the code is not running. The code runs for virtually any type of application or backend service - all with zero administration. Therefore the code has to be uploaded and Lambda takes care of everything required to run and scale the code with high availability. One can set up the code to automatically trigger from other AWS services or call it directly from any web or mobile app.

**Alexa Skill**

Alexa is Amazon’s voice service and the brain behind the devices like the Amazon Echo, Echo Dot, and Echo Show. Alexa provides capabilities, or skills, that enable customers to create a more personalized experience. There are now more than 25,000 skills from companies like Starbucks, Uber, and Capital One as well as other innovative designers and developers.

**_Database for measurements_**



**Implementation via Alexa Skill Kit**

The first step in building a new skill is to decide what the skill will do. The functionality is wanted to implement determines how the skill integrates with the Alexa service and what is needed to build. The Alexa Skill Kit supports building different types of skills.
To implement a new custom Alexa skill we needed to implement our built-in intent, add the intent to the intent schema and then add handling for the intent to the code.

- **__Intent Schema:__**

```ruby {
  "intents": [
    {
      "intent": "anleitung"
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

Utterances map the phrases the user can speak to the intents which have been defined. They are written as lines in a plain text file.

- **__Sample Utterances__**
```
anleitung wie mache ich kaffee
anleitung für kaffee
anleitung kaffee kochen
anleitung anleitung zum kaffee kochen
anleitung anleitung kaffee
anleitung anleitung
wasser gibt es noch kaffee
wasser noch kaffee
wasser ob es noch kaffee gibt
wasser gib mir kaffee
wasser kaffee übrig
wasser wie viel kaffee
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
best wer ist der kaffee chef
```

**_Implementation via AWS Lambda_**

_Description of functions_