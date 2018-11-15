# Process of Creating SG Supermarket Chatbot

## Week 7
It is the first week after Professor Andy shared with us on the details on the deliverables of our final project. I went to brainstorm for ideas and researched on the feasibility of the ideas. After much considerations, I decided to create a chatbot on the promotions from various supermarkets in Singapore, namely NTUC, Giant, Cold Storage, Prime and Sheng Siong. 

### Why did I make it?
Having the different supermarkets available selling the similar products and given different promotions available at times, it is tedious of the users to keep track of the promotions and get the wanted product at the most affordable price. Currently, the way to check on the promotions would be to go onto the respective supermarket's website and search on the products and make our own comparison.

### What does it do?
Through my chatbot - @sgsupermarket
* user can simply ask for a product to get a list of similar products that are on offer
* user can also look at the various promotional advertisement from different supermarkets

With this 1 stop solution, users no longer have to go through many different websites.

This solution is in consideration to incorporate the concepts taught during lesson:
* Introduction to the Digital Medium – using the relatively new digital medium, chatbot
* Internet and Servers – my solution is reliant on internet connectivity and the cloud servers - (Azure Cloud Solution) that host my codes. 
* Social Media – use of instant messaging platform which is part of the social media
* Open source and Intellectual Property – using Node JS, an open source language
* Machine Learning and Artificial Intelligence – using cognitive services for natural language processing to let the user interact with the bot in a more human way

With the idea in mind, I went on to research on the documentation for Microsoft Bot Framework, Language Understanding Intelligent Service (LUIS) and also learn the syntax for NodeJS.

## Week 8
This week, I started coding and tried creating a simple chatbot - echo chatbot to ensure that I manage to grasp the basic core concept of how Microsoft Bot Framework.

Here's my result:
<INSERT>

With this result, I moved on to try reading JSON from a website in attempt to show the list of promo advertisement to the user. I had a little bump here as I needed to read up on documentation on how to read the result from a website. After researching, I found out that I could get the JSON simply by using the `node-fetch` node.js library. 

Also, I created this repository and started pushing my codes into it.

## Week 9
After managing to get the JSON result, I proceed to display the result in `Card View`. I spent quite a bit of time here as I am using `Microsoft's Bot Builder SDK4` which was released not long ago and there was little resources online that are useful to me. 

I managed to send the `card` one by one. However, I feel that it is not very intuitive as there may be many promo advertisement and sending them individually may annoy the user. Hence, I am hoping to send the `cards` in the form of a list. I read the literature online and most of the provides me the solution that I have to include the `attachmentLayout` as `carousel`. However, those solutions I have found are for `Bot Builder SDK 3`, which is not very much applicable to me in terms of the syntax. Using the concept, I tried a few ways and finally got it to work as intended.

Result:
<INSERT>

Having, 2 more days of the week, I decided to try publish my codes onto Azure. 

Now, in order to use Azure, every account has to be tied to a mode of payment. I tried to research online and realised that I could sign up for Azure Student where I can get a free $100 credit for a year without attaching any credit card. I am really thankful for this initiative by Microsoft that allowed me to explore the features in Azure for free. Here's the [documentation](link) on how to sign up for Azure Student account.

Having the Azure account on hand, I began to create the `Azure Web Application` to host my codes where I linked  my Github's repository to it.

This provides me with this endpoint (POST) - [Link](https://sgsupermarketbot.azurewebsites.net/api/messages)

## Week 10
My goal of this week is to put up the connections on Azure as shown in my [`solution architecture diagram`](https://github.com/chialiyun/SGSupermarketChatbot#architecture-diagram).

Having my web application - endpoint up and available, I proceeded to create the bot service that can be used to publish the chatbot to the various channels such as `Telegram`, `Facebook Messenger` and `Skype`. 

Next, I go into [LUIS](https://www.luis.ai/) and create my LUIS application for natural language processing of my bot. I spent some time here trying to train the various possible utterance. 

Here are the [steps](dsds) to the Azure connection according to the `solution architecture diagram`.

I have also tried to create the `Facebook Messenger Chatbot` and publish the chatbot I have on Azure to `Facebook Messenger`. Here are the [steps](ttt) for it.

## Week 11
This week, I started to prepare some parts of my documentation. 

With the connection up, I moved on to integrate LUIS into my codes where I tried to recognise the intent. It took me some time to understand the codes and make certain changes. 

After I manage to identify the intent, I proceeded to the next feature in attempt to search for promotions based on the product name instead. My idea originally was to make use of Optical Character Recognition(OCR) to capture the data from the promotional advertisement images. However, it was proved to be not feasible at this stage as just by sending the whole image in, I am not able to relate the information (The price is for which product). Moreover, some does not return accurate results. Hence, in order to use OCR, there is a need to train a model to be able to identify the position of each product and its data and then send it to OCR for the translation of image to text. However, this would take up a lot of time as I am totally new to the concept of OCR and I would have to spend additional time to research on the literature online.

Hence, this has led me to use another approach which is to scrape the data off the supermarket website online. Even though, I am also unfamiliar with web scraping, but it is based on simple Hypertext Markup Language (HTML) and Cascading Style Sheets (CSS) which I have understood during lecture and tutorial. 

I went to research and found that I could use `Cheerio` Node JS library to help me in my scraping process. :cold_sweat:

With that, I managed to scrape information from FairPrice, Giant and Cold Storage as they have similar HTML layout. However, as Prime's website is under maintenance, I was not able to scrape it. 

## Week 12
The start of this week, I continued to scrape for information from Sheng Siong. It's website is a little out-dated as compared to the rest of the supermarket. Their approach of displaying its data is different from the rest as well. It has a hidden `div` that "stores" all of the necessary information for each of the product. This has made scraping relatively easy as I do not need to search for the HTML Document Object Model (DOM) that display the information that I want. 

However, they used a more manual approach in displaying the detailed version of their products where they hard coded (statically) the structure of pop up windows within a JavaScript method instead of putting it into as a Uniform Resource Locator (URL) path. This has made a challenge for me as I do not have any URL link to direct my ChatBot to, to show the user the details of the product. I tried to replace the URL as JavaScript that would load the Sheng Siong webpage and trigger the onclick function. Unfortunately, I am limited by the ChatBot Framework that only accepts a proper URL text. Hence, I came up with a mitigation - form a search URL using the exact product name (e.g. https://allforyou.sg/search?q=Nestle+Milo+Actigen-E+Refill+400G). This way, it will only return that particular product and the user would simply just interact with their webpage as per normal.

With that completed, my project is almost ready. 

I reviewed and thought that I could increase my participatory affordance by allowing the users to share the offer products to their family and friends.

This week, I mainly fix some of the bugs and create channel specific functionalities - sharing element in Facebook.

This idea was easier said than done. As mention before in week 9 that there are little resources online on Bot Builder SDK 4, I can only find the solution for SDK 3. In SDK 3, this is done using `sourceEvent`, while SDK 4, it was renamed to `channelData`.  :relieved:

## Week 13
It's the final week!:fearful: I tried to finish up the documentation and ensure that my chatbot is working well in preparation for the final presentation on Friday. 

Since my chatbot is finalised, I proceed to create the video for SG Supermarket Chatbot, take screenshot of the final product and license the solution.
However, GitHub does not allow me to embed videos, only gif is allowed. As such, I converted the video to a gif of a few seconds and upload the video to youtube where the public and watch via a link instead. :smile:

Luckily, everything are working well as planned and I managed to finish my project as intended! :satisfied:

### How it works?
Having completed the chatbot, here is how my chatbot works! 😄 

1. In `Facebook Messenger`, search for SGSupermarket in the search bar and select it.
2. A chat platform will appear and you can interact with it in the following way:
    1. `Get Started`: Will return you what SGSupermarket chatbot can do and also prompt you with the various supermarket to which you want to get their advertisement promotions for.
        ![](https://github.com/chialiyun/SGSupermarketChatbot/raw/master/image/Screenshot/Formatted%20Demo%20Screenshot/1.%20Getting%20Started.png)
    2. `Help`: Will return you with a "manual" on how can you interact with SGSupermarket
        ![](https://github.com/chialiyun/SGSupermarketChatbot/raw/master/image/Screenshot/Formatted%20Demo%20Screenshot/2.%20Help.png)
    3. `promo for <product name e.g. milo>`: Will return you the promotions available for the particular product from all 5 different supermarkets (except for Prime as it is under maintenance)
        ![](https://github.com/chialiyun/SGSupermarketChatbot/raw/master/image/Screenshot/Formatted%20Demo%20Screenshot/3.%20Product%20Promo.png)
    4. `promo for <supermarket store name e.g. fairprice>`: Will return you the advertisement promotions from the particular supermarket store.
        ![](https://github.com/chialiyun/SGSupermarketChatbot/raw/master/image/Screenshot/Formatted%20Demo%20Screenshot/4.%20Advertisement%20Promo.png)
