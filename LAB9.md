Question:

Using Node.js Express Framework, complete the following tasks.

Create a Private REST service that is Mashup of at least two public REST services.

Use this private web service in your web/mobile/hybrid application

Try to use a different web service and create some good use case

Application should have good UI/UX.



Web Application

This is Server.js running for setting up the HTTPServer for handling requests!!

![](https://github.com/sreekanth6495/Lab-Assignments/blob/master/LAB-9/documentation/2.png)

This is the Client.js running for handling the responses and also for setting the URL pattern

for home page so that the response is presented in an user-friendly format

![](https://github.com/sreekanth6495/Lab-Assignments/blob/master/LAB-9/documentation/1.png)


This is the main home page of my application and above you can see that it is running on HTTPServer that we created!!


![](https://github.com/sreekanth6495/Lab-Assignments/blob/master/LAB-9/documentation/8.PNG)
This is giving in input in search text field so that the we get output from google knowledge graph search API !!

![](https://github.com/sreekanth6495/Lab-Assignments/blob/master/LAB-9/documentation/3.png)

This is the output we get from knowledge graph search API after we write in the input!!

![](https://github.com/sreekanth6495/Lab-Assignments/blob/master/LAB-9/documentation/4.PNG)

This is the intermediate output that we get when we also have another public rest service API i.e.

Dandelion text classification API where we show the probability scores for the given data to be in

that particular area!!

![](https://github.com/sreekanth6495/Lab-Assignments/blob/master/LAB-9/documentation/5.PNG)

This is the button at the end to use my private rest service, where highest of all

probability scores is determined and the corresponding area to that score is taken.

So, in the end we show that the given text is more likely to be placed in that area!!

![](https://github.com/sreekanth6495/Lab-Assignments/blob/master/LAB-9/documentation/6.PNG)

This is the final output of both public REST Services and private rest service i.e. the whole final output of my REST Mashup Application!!

![](https://github.com/sreekanth6495/Lab-Assignments/blob/master/LAB-9/documentation/7.PNG)