**Introduction**

Being a student or employee at Herman-Hollerith-Zentrum means challenging a constant process of innovation. The coffee machine represents a spot for spontaneous meetings to talk about the latest technological trends, but also a place for recreation and relaxation.
At the beginning of the project we started to brainstorm about how to support the creative process of innovation with a new service within the university environment. Using Amazon Alexa seemed to be an intelligent solution to communicate with the frequently used old analogous coffee machine in the kitchen of HHZ. Cooperating with another team which implemented a process to weigh the amount of coffee we had a solid foundation to develop a service via voice interface using Alexa skills.
Before starting to implement or develop we used the Value Proposition Canvas by Osterwalder to figure out which steps have to be taken. No matter if student or lecturer, every member knows the situation when a cup of coffee makes learning or working much easier. Therefore, we started to create services supported by Amazon echo. The value proposition exists in the status of the coffee machine which is always available. Alexa shall answer if there is enough coffee for all persons or when coffee was made to know if it still fresh and delicious. Also asking Alexa for help making fresh coffee is a service we wanted to implement.

**MVP**

As there are no sensors, controller or gateway needed to be implemented for the hackathon project, we decided to focus on the elaboration of the service design. The Amazon echo represents the only touch point between the user and backend architecture. Therefore, the service idea consists of three parts:

When was coffee made?
By querying the database for the last filling of the coffee pot this question can be easily answered by Alexa. The only calculation is the difference of the current time and the timestamp of the last padding.

How much coffee is left?
Therefore the actual amount of coffee need to be provided. The added value here is to give information that a certain number of cups is still available. For this the weight of the empty coffee pot need to be subtracted from the actual measured value. Assumptioned that cooked coffee weights the same as water, the value can be directly transferred from the unit kilogram into liter. Afterwards the value can be divided by the average capacity of a coffee cup, e.g. 200 ml. The result can be used to let Alexa answer the questions “how much coffee is left?”, “how many cups of coffee are still available?” or even “is enough coffee available for 5 persons”.

How to make coffee?
To let Alexa answer this question no computation or database querying is needed. Simply the printed manual in the kitchen of HHZ need to be summed up in a few sentences and read out by Alexa. 

**VPC**

[(https://render.githubusercontent.com/view/pdf?commit=70bd34be2365f02b4a90a5b539932e7d09b71573&enc_url=68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f47686172626952616f75662f68687a5f6861636b6174686f6e5f616c6578615f636f666665652f373062643334626532333635663032623461393061356235333939333265376430396237313537332f5650435f4861636b6174686f6e2e706466&nwo=GharbiRaouf%2Fhhz_hackathon_alexa_coffee&path=VPC_Hackathon.pdf&repository_id=113071803&repository_type=Repository#11aa2570-03db-4dd6-8289-f9ffdf76213b)]

![](http://www.shutupandtakemyyen.com/product/koffee-mug/)