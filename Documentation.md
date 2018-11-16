# Summary
### Pre-requisites
Here are the items that you will need to have:
1. Install [NodeJS](https://nodejs.org/dist/v8.12.0/node-v8.12.0-x64.msi) - Programming Language used to code SG Supermarket 
2. Install [Visual Studio Code*](https://code.visualstudio.com/) - You may use this code editor to edit your codes
3. Install [Git](https://git-scm.com/download/win) - Git for version control of your codes
4. Install [Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator/releases/download/v4.0.0-preview.40025/botframework-emulator-setup-4.0.0-preview.40025.exe) - For Local testing of the chatbot before deployment
5. [Azure Subscription](https://azure.microsoft.com/en-us/free/?ref=microsoft.com&utm_source=microsoft.com&utm_medium=docs&utm_campaign=visualstudio) - Required to publish the chatbot for public usage in the various platform (e.g. embed in webpage, Facebook Messenger, Telegram, Slack, etc.)

## How to make it?
Here are the list of steps to the creation of SG Supermarket Chatbot
### Steps to creating SG Supermarket Chatbot
1. [You have to set up the chatbot]()
2. Deploy the chatbot to Azure and connect to channels
3. Get the chatbot to understand natural language
4. Get the information - Advertisement promotions and product promotions
5. Add channel specific messages

#### Step 1: Creating SG Supermarket Chatbot
In SG Supermarket Chatbot, we are using `Microsoft Bot Framework` that allows us to create a universal bot that can be published to the various other platforms rather than just creating a Facebook Messenger Specific chatbot. 

I intend to publish out SG Supermarket Chatbot to multiple channels (in my future implementation), so that people can reach out using their preferred social messaging platform. As such, `Microsoft Bot Framework` is more suitable to be used instead.

You can read more details on the creation of bot [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/1.-Creation-of-Bot).

#### Step 2: Deploy the chatbot to Azure and connect to channels
As I am using Microsoft Bot Framework, I hosted my chatbot on `Azure`. 

`Azure` is a cloud computing platform and service by Microsoft. By hosting the chatbot to Azure allows public access to our chatbot. Furthermore, we can use Azure to register the bot service which will allow the connection to the different chatbot platforms (Facebook Messenger, Telegram, Slack, E-mail and more).

You can read more details on the hosting of bot [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/2.-Hosting-the-Bot-Service).

#### Step 3: Get the chatbot to understand natural language
Natural Language processing is an important factor in a chatbot. It allows for the chatbot to converse in a natural way so that it will not sound very robotic. 

There are a lot natural language processing solutions available such as `Microsoft's Language Understanding Intelligent Service (LUIS)` and `Google's Dialog Flow`. In SGSupermarket chatbot, we will be using Microsoft's LUIS to be consistent throughout our solution by using Microsoft's product. 

You can read more details on how I incorporate natural language processing into SG Supermarket [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/2.-Hosting-the-Bot-Service).

#### Step 4: Get the information - Advertisement promotions and product promotions

The content of SG Supermarket is obtained from 2 ways:
1. Read JSON from website's response (for advertisement promotions)
This API is built from website 
Here is the link :[](https://khubite.000webhostapp.com/app/sg_supermarket/data_v1.json)

2. Scrape from various supermarket website (for offer products)

You can read more details on the processing data [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/4.-Process-Data-from-Third-Party-Sources).

#### Step 5: Add channel specific messages

You can read more details on channel specific messages [here](https://github.com/chialiyun/SGSupermarketChatbot/wiki/5.-Advance-Microsoft-Bot-Framework-Features-SDK-4).