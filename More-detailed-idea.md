# Initial idea

A telegram bot that helps with moderating the chats by automating the forwarding of the offtopic messages to the additional chats.

## Environment

Two telegram chats with different purposes:

1. `sourceChat` - a main source chat for discussions with strict topic, offtopic is restricted.

2. `targetChat` - an additional helper chat where offtopic messages and discussions are allowed, or several separate chats with specific topics.

## Problem

Pretty often users post messages in the `sourceChat` that are offtopic, and other users start to reply to it, sometimes as reply message, sometimes just as a regular message.

### Moderator action

The `sourceChat` moderator usually notices this with delay when a lot of responses to the offtopic message already posted, and should forward the initial message to the `targetChat` and all responses to the initial message as a thread, related to the initial message.

Then, in the `sourceChat`, an explanation message should be posted with a direct link to the thread in the `targetChat`, as a message like this:

```
The message "{initial_message_text_shortened}" from <a href="{link_to_user}">{user_display_name}</a> with responses forwarded to the chat <a href="{link_to_the_targetChat_thread}">{targetChat_name}</a>. Please continue the conversation there.
```

And all the messages, incliding the initial message, should be deleted in the `sourceChat`.

## Bot function

The bot should automate this manual moderator routine by automating the forwarding action:

1. User select multiple messages from the `sourceChat` and forwards them to the `targetChat` as a single message or a bundle of multiple messages.

2. Bot detects that the forwarded messages are forwarded from the `sourceChat` by comparing the timestamps, authors, and the message content.

3. Bot sends to the `targetChat` a new message as the initial message of the thread with a template like this:

```
Thread: {initial_message_text} 
Initated by the user <a href="{link_to_user}">{user_display_name}</a> in the chat <a href="{link_to_sourceChat_thread}">{sourceChat_name}</a>.
<a href="{thread_link}>Thread link</a>.
```

5. After sending the initial message, the bot gets the message ID and generates a link to a separate thread with this message. Link format:
`https://t.me/{chat_path}/{message_id}?thread={message_id}`

Examples: 

- `https://t.me//-123456/5678?thread=5678`
- `https://t.me//chat_path/5678?thread=5678`

Documentation: https://core.telegram.org/api/links

5. Bot forward all other messages (excliding the initial one, that was already posted as a quote in the initial message) to the created thread.

6. Bot deletes in the `targetChat`  all processed messages, as they are already re-forwarded by the bot itself.

7. Bot deletes in the `sourceChat` all messages that were forwareded to the `targetChat`

8. Bot posts in the `sourceChat` a new message with the summary of the message and the link to the thread.
```
The message "{initial_message_text_shortened}" from <a href="{link_to_user}">{user_display_name}</a> with responses forwarded to the chat <a href="{link_to_the_targetChat_thread}">{targetChat_name}</a>. Please continue the conversation there.
```

### Additional functions

#### Disabling conversations in the `targetChat` without a thread

If the bot sees a message in the `targetChat` that is not related to any thread, it sends a response message to it with an ask the user to which thread forward this message with a message with buttons, listing the last 5 threads and a suggestion to create a new thread:

```
Your message is sent without relation to any thread. To which thread it should be forwarded?
[Create a new thread]
[Recent thread 1 label]
[Recent thread 2 label]
[Recent thread 3 label]
[Recent thread 4 label]
[Recent thread 5 label]
```

The label of the thread is composed by this template:
```
Thread: {initial_message_text_shortened_to_12_characters}
```

If the user clicks on a button with tread, the bot forwards this message to the selected thread, and delete the message and the ask.

If the user clicks on the button "Create a new thread", bot creates a new thread with this message, and deletes the user message.


## Technical notes

Because Telegram Bot API does not provide a method to fetch past chat history, the bot should store the messages in a local database.

To make the bot workflow testable and extendable, the most preferred test approach is end-to-end testing by the real user scenarios using the Telegram test data centers (Test DCs).

The bot should provide a Telegram app to simplify configuring the links of the `sourceChat` and the `targetChat` by the user.

Also, we need try to reuse already existing opensource libraries as much as possible insead of reinventing the wheels, to minimize the amount of the custom code to maange and support.

### Preferred technical stack

- Single app for the backend and the Telegram mini-app.
- Program Language: TypeScript.
- Telegram Library: GrammY.
- I18n library: Lingui
