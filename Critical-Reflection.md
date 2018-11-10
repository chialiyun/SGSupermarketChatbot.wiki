**SGSupermarket chatbot** provides the user with the various promotions available in the 5 different supermarkets (NTUC, Giant, Cold Storage, Prime and Sheng Siong) in Singapore islandwide. It was built using Microsoft's Bot Framework that provides the us - developer with the structure to develop a universal bot which can be published to all different platforms (Facebook Messenger, Telegram, Slack and Skype).

***

**How does it connect to ideas you have learned?**

***
Throughout the whole semester of being introduced into this whole new world of "Computational Media Literacy", with the topics ranging from digital medium to machine learning, I have gain numerous insights that is outside of my academic study. 



**Analyse the affordances of digital media it uses.**
We were introduced to Janet Murray’s four main affordance in week 2 and they are: Encyclopaedic, Spatial, Procedural and Participatory. SG Supermarket chatbot has a high encyclopaedic and procedural affordance, with medium participatory and medium to low spatial affordance.

Firstly, encyclopaedic affordance is defined as containing huge amount of information. SG Supermarket chatbot 	has a medium encyclopaedic affordance as it provides the end user with large amount of data on the promotions available in the 5 different supermarket in Singapore. It is split into 2 main category in which the user can view the promotions by: Promotional advertisement and promotional products. It has a generally higher encyclopaedic affordance to the end users as compared to 5 other supermarket’s online website as it allows access to a combination of all of the information available in the separate sites. However, the encyclopaedic affordance is then reduced as these data are produced during runtime by retrieving from online websites and are only temporarily stored in the variables instead of any database of the application itself. 

Secondly, spatial affordance refers to the ‘space’ in the application, in which are the end users able to navigate around the application easily through the vast amount of information that the application wish to bring across. SG Supermarket chatbot has a medium to low spatial affordance as being in a conversation, it is difficult to provide clear navigation to the users on how to access the various information like how a website or mobile application would have a navigation bar to help the user find their content. However, I feel that this spatial component is especially important in any application as it plays a major role in the usability of the application. Without the ease of navigation in the search for the desired content, the large amount of information are of no value. With that, I have a strong urge to combat this issue. I added a help command that provides the user with a set of instructions and examples on how they can go about interacting with the chatbot to gather their desired information. In fact, to put it simply, SG Supermarket chatbot is a search for promotions that can work just like how we search for information in Google. Users can simply enter “promo for milo” and the chatbot will go on to look for any offers available on products related to the search term (name of the product) – milo. The spatial affordance is further improved by the way I organise the list of promotions to be displayed to the users. Knowing that there may be quite a few items on offer, I decided to display them into a list of card views and they are sent out in the order of the respective supermarkets. In addition, the spatial affordance is highly increased when compared to the original individual website as SG Supermarket chatbot provides a summary of the promotional items in each supermarket and are neatly displayed.

Thirdly, procedural affordance is described as the ability of the computer to execute conditional actions based on a set of rules. SG Supermarket chatbot is relatively high in procedural affordance as there is an need for the chatbot to understand the message being sent by the user and return the appropriate associated information. It goes through natural language processing to be able to identify the type of promotion requested by the user – advertisement from store or product. This is accomplished by constantly training the model with the various type of utterance that maybe sent by the end users. Having known the category, the requested type of information will then be processed and sent out to the user accordingly. For example, “promo for NTUC” – is detected as a store, it returns advertisement promotions from NTUC while “promo for milo” – is detected as a product, it returns the list of items related to milo.

Lastly, participatory affordance represents the ability of the application to interact in different ways. SG Supermarket chatbot has medium participatory affordance as the users are limited to only a few ways to interact with the chatbot. The user can send message to convey the idea to the chatbot on what information they would like to get and they can also click on the ‘view details’ button to look into the details of the promotions. Looking at these restrictions, I tried to explore the sharing feature on Facebook Messenger and I included the share button to the promotion items which allows the user to share the joy with their family and friends – this in turn brings about the increases in the interaction between humans. 

Overall, SG Supermarket chatbot provides a generally high interactive and immersive experience to its end users through the simulation a conversation just like a human being.

**How does it make use of the new abilities of computers?**
In my solution, I have incorporated the use of cloud solution by using the bot service on Microsoft Azure. Computers started off with solely a single purpose computers and later moved into a having multi-purpose computers that can do many different things. Servers are an example of huge network of computers connecting together to provide a resource or service for other computers which is known as client. Cloud solutions are a typical example of the use of servers where the servers are placed in a centralised location and the other client computers connect to it over the cloud – via the internet. 

The idea of chatbot came from the famous person – Alan Turning who theorized that a truly intelligent machine is identical to a human in text-only conversation (). With the fast advancement of computers, that has become more and more powerful, has led to the evolution of Artificial intelligence – natural language processing that allowed the chatbot to converse just like a human. SG Supermarket chatbot utilise this new ability of the computer that interact just like any other human being.

Without the advancement in the abilities of a computers – multi-purpose computer, machine learning would not have been possible as machine learning requires huge computing power to train a model. 

Originally, even before supermarkets build their own websites, they have their promotional advertisements being published via newspapers. With the invention of computers, followed by the creation of World Wide Web, has led to the transition of physical hard copy of information into digital ones. Now that Internet has become so widely available, people can easily search for information online as and when they need.

Having the information available online has allowed me to do web scraping to get the various information rather than storing the huge amount of data information into a database which I feel that it is unnecessary as of now. This new ability of computers – web scraping has made it easy to extract the essential information using HTML and CSS from websites.

In addition, social messaging platform is a result of the ability of computer…

Finally, artificial intelligence is one of the new technology that builds into applications, for it to react like human being. The ability of the computer to build a model to provide natural language processing has allowed the chatbot to converse just like a human. SG Supermarket chatbot utilise this new ability of the computer that interact with the end users just like any other human being.

**How does it build off other projects that you have seen?**
Idea: SG supermarket application 
Codewise  - build on top of the Microsoft’s bot builder – that has already put in place the structure of a chatbot.

How I get this idea?
My brother had created a SG Supermarket Android Mobile Application quite some time back. When I was using it, I realised there are still some potential features that could be added to bring the application to its fullest to provide the best user experience for its end users. 

Apart from just showing the advertisement promotions, I feel that it would be great if it allows the user to search for any promotional products. 

As such, I wanted to revamp the application by creating a chatbot version of it as messaging platform has been popular among the general public. Moreover, building on these messaging platform as a chatbot does not require them to download an additional application which will get people more incline to use it. 

How did I build it?
It was built based on the open source Microsoft Bot Framework that has already laid out the structure to create a universal bot. There are quite samples provided in their GitHub which I used to build off at the start of my project – basic set up to listen for messages and sending a static message reply.
I made use of the JSON response from a web link that my brother have generated from his server for the Android Mobile Application. This has allowed me to get the list of promotional advertisement without having to scrape from the various websites again.

**Overcoming challenges**
Throughout the whole 6 weeks of development, I have faced a number of challenges and thankfully I managed to solve most of them.

Below are some of my major challenges and how I went about solving them:

My initial idea of using Microsoft Bot Framework instead of coding the chatbot using the respective API e.g. Facebook Messenger and Telegram, was because I wanted to create a universal bot that I can publish to the different messaging platforms. However, as I work on the project, I realised the limitation of using it. It provides only the minimal structure that all the platforms share in common. Hence I have to place in additional codes to add functionalities that are specific to the respective platform. This was when I wanted to allow the user to share the promotions on the Facebook Messenger.

On top of that, as Microsoft Bot Builder SDK 4 is new, there are really very little resources online that are useful whenever I face any issue with the codes. Often, I would look at the solution available for SDK 3 and try to understand the concept behind it. This allows me find out the relevant keyword to further look for a solution for SDK 4. I also do spend some of the time, searching through the Github’s issues to look for any similar issues.

In addition, I am new to the language – Node JS and there are a lot of time where I am stuck not being able to get the desired output. This is because Node JS runs its threads asynchronously which is very different from the language – Java that I am familiar with. A lot of time, my codes returns the value before the logic is being processed. I went on to research and took some time to grasp the concept of “async”/”await”.

Furthermore, originally, I wanted to use OCR (Optical Character Recognition) to get the individual promotional items, through the use of promotional advertisement images. However, the idea was not feasible as there is a need to recognise the position of each product and its information. However, with the limited knowledge on OCR, it will take me quite some time to accomplish this, especially with the need to create my own model and train it. With that, I approached another method instead - scrape information from the online supermarket website. 

Not to mention, I am also new to LUIS (Language Understanding Intelligent Service). It was a major challenge for me to understand some of the terms and try to incorporate it into my codes to build natural language understanding to my chatbot. I was worried that I might not be able to get it to work as intended as after many tries, I still did not managed to get the intent.

Indeed, my solution here is not yet perfect. If I was given more time, I hope to be able to increase the participatory affordance by allowing user can send their location and the chatbot will return the promotions available near the user.

**Conclusion**
Overall, I am glad to have been able to achieve the desired outcome for the project. The learning curve was really steep with most of the things being alien to me at the very beginning. This learning experience was exceptionally invaluable to me as I managed to create an application that is useful from scratch and this project has allowed me to show my thorough understanding of this module by applying the concepts of computational media where possible. 

learn markdown language
