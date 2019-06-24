FAQ bot plan

We’re going to build a simple FAQbot to manage questions in MP devs.
It will also be used as the faqbot for wechaty project, who are providing some tech to put the bot into groups.

It will be a node app. to keep things simple we don’t plan to use any external APIs at least for v1
The original FAQs will be managed in a github wiki, as a markdown file, so it’s easy for anyone to edit or add to them.

We have a very first simple version of the bot here open source.
And it talks into this group from the ‘botler’ account.
https://github.com/MiniProgDevs/faqbot/

# Architecture
Faqbot will be in it’s own /bots/faqbot and could later be extracted to a separate node module.
The interface with the WeChat groups API will be kept clean so faqbot could be used as a slack or other bot in future.

# Roadmap

## V1
Simple Q&A responses based on FAQs
Todo:
Write a parser to load a markdown file over http and process as Q&As
Load Q&As into a mongoDB
Simple regex finder/search
Only chats with @bot or ‘FAQ xxx’ Will trigger the bot.
User can say ‘faq qrcode’
If more than one answer is found, the bot will respond with a list of relevant found FAQs and the github wiki link (ideally via a URL shortener)
If just one answer the bot will present the first 100 words plus the link.

## V2
- Better searching. Look at using word vectors or basic classifier to find most relevant FAQs.
- Extract keywords (intents/entities)?
- Context sensitive replies
Bot will keep internal state, so after giving you a list of 1-5 hits for ‘qrcode’, if any user types ‘3’ as a follow-up it will give the full detail on that answer.

## V3
Tell us your ideas! Let’s see how v1 and v2 go first!
- Karma system - users get points for answering other’s questions, measured by getting an ‘thanks @name’
- learning from chat - add new FAQs to the bot from the chat, at least at first by someone saying ‘@bot learn 10’. This would trigger the bot to learn from the last 10 chats, and add a new wiki item. It could then present a link to an edit page, to clean up that chat, make sure the question was correct etc.
