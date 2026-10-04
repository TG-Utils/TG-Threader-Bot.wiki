# Issue to solve:

Moderators of public chats pretty often need to forward a bundle of multiple messages from one chat to another, to decrease flood in the main chat, and redirect participants of this conversation to another place.

Usually, the flood starts in the main chat, and there is a sub-chat with threads, which is intended to handle such conversations.

We need a bot that automates this routine.

## Limitations:

- TG UI does not provide a way to choose multiple messages and send them to the bot inside the chat.

- We can forward multiple messages to a direct chat of the bot, the original chat id got lost.

# Implementation idea

1. User select multiple messages from a chat, and forwards them to the bot in the private chat, let's name it "Forwarded messages bundle".

Probably this can be implemented directly in the `sourceChat`, or in the `targetChat`.

AI addon: user forwards only the initial message, and AI analyzes the chat and automatically builds a list of messages, related to this initial message.

  - Bot should ensure that all that messages are from the single chat, not from different chats. We suppose that the bot is added to the `sourceChat` to check this.

2. Bots clarify these things:

  - The `sourceChat` from which messages were forwarded
Issue: Seems there is no API to get the original chat from the forwarded messages 

  - The `targetChat` to which forward these messages.

  - The `topicTitle` to create (can be AI-generated).

3. In the `targetChat` bot creates a new message with the `topicTitle` using a template like:

> Topic: **{{topicTitle}}**
>
> *This is a thread with forwarded conversation from {{initialMessageUrl}}*
> 
> Please use [a]this link[/a] to respond to this thread.

4. Bot generates a link to that message as a Thread `targetThreadUrl`:
Example: https://t.me/lolsSupport/100158?thread=100158

5. Bot create a thread from this message and forwards to it all messages from the "Forwarded messages bundle"

6. Bot deletes from the `sourceChat` all messages except the first one.

7. Bot posts to the `sourceChat` a message with a template (configurable by user):

> This message is converted to a thread with topic [a]{{topicTitle}}[/a] - please click on this link and continue conversation there.

8. Bot tracks responses to the `initalMessage` in the chat, auto-forwards replies to the thread, and deletes them from the main chat. Also, optionally, writes a warning to stop flooding in the `sourceChat`.

9. Bot tracks the `targetChat` and delete all messages, that created out of threads.

## Bot commands:
- `/thread <topicTitle>` - creates a new topic to discuss. Available in the  `sourceChat` and `targetChat`. For `sourceChat`, it creates a topic in the `targetChat`, and posts a notification message in the `sourceChat` with a link to the thread.

If the command is a reply to a message, it forwards this message to the target chat. If no `topicTitle` specified, it generates the title by AI.