# Summary
### Pre-requisites
Here are the items that you will need to have:
1. Install [NodeJS](https://nodejs.org/dist/v8.12.0/node-v8.12.0-x64.msi) - Programming Language used to code SG Supermarket 
2. Install [Visual Studio Code*](https://code.visualstudio.com/) - You may use this code editor to edit your codes
3. Install [Git](https://git-scm.com/download/win) - Git for version control of your codes
4. Install [Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator/releases/download/v4.0.0-preview.40025/botframework-emulator-setup-4.0.0-preview.40025.exe) - For Local testing of the chatbot before deployment
5. [Azure Subscription](https://azure.microsoft.com/en-us/free/?ref=microsoft.com&utm_source=microsoft.com&utm_medium=docs&utm_campaign=visualstudio) - Required to publish the chatbot for public usage in the various platform (e.g. embed in webpage, Facebook Messenger, Telegram, Slack, etc.)

### Preparation
1. Create new project folder and change directory into it.
```
$ mkdir getbot
$ cd getbot
```
2. start nodejs project
```
$ npm init
//You can press enter all the way.
```
3. Install required packages. These are the basic packages to create a simple web service that utilize the Microsoft Bot Framework. For each packages you require, it is necessary to install them using the `npm install` command.

   * botbuilder - For Microsoft Bot Framework's SDK
   * restify - For Web Service
```
$ npm install --save botbuilder       
$ npm install --save restify          
```

## How to make it?
Here are the summary list of steps to the creation of SG Supermarket Chatbot. 
In each step, you will be shown a brief description on the step and you will be given the link to look at the details.

### Steps to creating SG Supermarket Chatbot
1. [You have to set up the chatbot](https://github.com/chialiyun/SGSupermarketChatbot/wiki/Documentation#step-1-creating-sg-supermarket-chatbot)
2. [Deploy the chatbot to Azure and connect to channels](https://github.com/chialiyun/SGSupermarketChatbot/wiki/Documentation#step-2-deploy-the-chatbot-to-azure-and-connect-to-channels)
3. [Get the chatbot to understand natural language](https://github.com/chialiyun/SGSupermarketChatbot/wiki/Documentation#step-3-get-the-chatbot-to-understand-natural-language)
4. [Get the information - Advertisement promotions and product promotions](https://github.com/chialiyun/SGSupermarketChatbot/wiki/Documentation#step-4-get-the-information---advertisement-promotions-and-product-promotions)
5. [Add channel specific messages](https://github.com/chialiyun/SGSupermarketChatbot/wiki/Documentation#step-5-add-channel-specific-messages)

#### Step 1: Creating SG Supermarket Chatbot
In SG Supermarket Chatbot, we are using `Microsoft Bot Framework` that allows us to create a universal bot that can be published to the various other platforms rather than just creating a Facebook Messenger Specific chatbot. 

I intend to publish out SG Supermarket Chatbot to multiple channels (in my future implementation), so that people can reach out using their preferred social messaging platform. As such, `Microsoft Bot Framework` is more suitable to be used instead.

You can read more details on the creation of bot [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/1.-Creation-of-Bot).

#### Step 2: Deploy the chatbot to Azure and connect to channels
As I am using Microsoft Bot Framework, I hosted my chatbot on `Azure`. 

`Azure` is a cloud computing platform and service by Microsoft. By hosting the chatbot to Azure allows public access to our chatbot. Furthermore, we can use Azure to register the bot service which will allow the connection to the different chatbot platforms (Facebook Messenger, Telegram, Slack, E-mail and more).

You can read more details on the hosting of bot [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/2.-Hosting-the-Bot-Service).

#### Step 3: Get the chatbot to understand natural language
Natural Language processing is an important factor in a chatbot. It allows for the chatbot to converse in a natural way so that it will not sound very robotic. However, this step is optional and only necessary if you wants your bot to be 'smarter' in understanding different ways of queries from the user. If you are a beginner, you may want to skip this step first.

There are a lot natural language processing solutions available such as `Microsoft's Language Understanding Intelligent Service (LUIS)` and `Google's Dialog Flow`. In SGSupermarket chatbot, we will be using Microsoft's LUIS to be consistent throughout our solution by using Microsoft's product. 

Here, using `LUIS`, we constantly input the various possible kinds of utterance that we would like recognize and train it. 

You can read more details on how I incorporate natural language processing into SG Supermarket [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/3.-Natural-Language-Processing-(NLP)).

#### Step 4: Get the information - Advertisement promotions and product promotions

After getting the chatbot ready to accept the different kinds of messages, we move on to implement the various method calls to retrieve necessary data that is required to be send out to the users.

The content of SG Supermarket is obtained from 2 ways:
1. Read JSON from website's response (for advertisement promotions)

   The following website is generated by another solution (SG Supermarket Android Mobile Application). It provides the list of advertisement promotions in the format of a JSON from all supermarket which we can use it. 
   [`https://khubite.000webhostapp.com/app/sg_supermarket/data_v1.json`](https://khubite.000webhostapp.com/app/sg_supermarket/data_v1.json)

   JavaScript Object Notation (JSON) is a common data type to be used to represent data. It is in a name-value pair which allows you to refer to your value using a human readable name. 

   You can read more about JSON and how to read JSON from website's response body from [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/4.-Process-Data-from-Third-Party-Sources#scrape-supermarket-website-for-products)

2. Scrape from various supermarket website (for offer products)

   In order to get the information on the products that are on offers from the various supermarket, one of the way to get the information would be to scrape the online available website, since the information is readily available on the website.

   You can read more about web scraping from [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/4.-Process-Data-from-Third-Party-Sources#scrape-supermarket-website-for-products)

#### Step 5: Add channel specific messages

As mentioned in [step 1](https://github.com/chialiyun/SGSupermarketChatbot/wiki/Documentation#step-1-creating-sg-supermarket-chatbot) that we are using Microsoft Bot Framework, it allows the creation of a universal bot. Being a universal bot meant that only common basic features among the different chatbot platform are made easily available.

However, platform specific features will not be available by using methods from Microsoft's `BotBuilder`. We have to add in `channeldata` into our message that will be sent out. Within the `channeldata`, we include the structure of specific function based on the documentations by the respective chatbot platform.

You can read more details on channel specific messages [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/5.-Advance-Microsoft-Bot-Framework-Features-SDK-4).