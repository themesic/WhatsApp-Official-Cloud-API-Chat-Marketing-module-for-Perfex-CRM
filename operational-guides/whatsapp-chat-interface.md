# 💬 WhatsApp Chat Interface

<figure><img src="../.gitbook/assets/Screenshot_01.png" alt=""><figcaption></figcaption></figure>

**Interface Overview:**

1. **All Chats Sidebar:**
   * **Search or Start Chat:** Use this search bar to find existing chats or start new ones.
   * **Filters:**
     * **All Chats:** Filter chats based on various criteria such as unread chats, important chats, etc.
     * **All Types:** Filter chats by message types, such as campaign messages, customer messages, etc.
     * **All Statuses:** Filter chats by their status, like lead status, customer status, etc.
     * **All Staff:** Filter chats by the assigned staff member handling the chat.
   * **Chat List:** Displays all the chats based on the selected filters. Each chat entry shows:
     * **Profile Picture or Initials:** The initial or profile picture of the contact.
     * **Name:** The name of the contact.
     * **Message Preview:** A short preview of the most recent message in the chat.
     * **Tags:** Tags indicating the status or type of the chat, such as `lead`, `raw lead`, `customer`, etc.
     * **Delete Icon:** A trash icon to delete the chat entry.
2. **Chat Window:**
   * **Contact Information:**
     * **Name:** The name of the contact.
     * **Phone Number:** The phone number of the contact.
   * **Message Area:** Displays the conversation with the selected contact. Features include:
     * **Message Content:** Each message bubble shows the text and any associated media.
     * **Timestamp:** The time the message was sent or received.
     * **Status Icons:** Indicators showing the delivery and read status of messages.
     * **Error Messages:** Error codes and descriptions are displayed for messages that failed to deliver.
   * **Input Box:** Type your message here to send to the contact. It supports text and media.
     * **Attachment Icon:** An icon to attach files or media to your message.
     * **Send Icon:** An icon to send the message.
3. **Error Handling:**
   * Messages that failed to deliver will be highlighted with a red error message.
   * **Error Code:** Unique identifier for the error.
   * **Title:** Brief description of why the message failed.
   * **Message:** Detailed message explaining the failure.
   * **Details:** Additional information to understand the error and possible solutions.

**Usage Instructions:**

1. **Starting a New Chat:**
   * Use the search bar in the sidebar to search for an existing contact or start a new chat by entering a phone number.
2. **Filtering Chats:**
   * Apply filters to narrow down the list of chats. This helps in managing large volumes of messages efficiently.
3. **Managing Conversations:**
   * Click on a chat entry to view the full conversation in the chat window.
   * Read the messages, send replies, and manage errors directly from the chat window.
4. **Handling Failed Messages:**
   * Review the error message and note the error code.
   * Check the detailed message for insights on why the message failed.
   * Use the provided details to troubleshoot and resolve the issue.

By following this guide, users can effectively manage their WhatsApp communications within Perfex CRM, ensuring efficient handling of client interactions and timely responses.



## Explanation for Chat Tags, Pin Chat, and Related Features

The _Chat Tags_ and _Pin Chat_ functionalities are designed to improve communication efficiency and enhance user experience when managing WhatsApp chats in the _WhatsApp Official Cloud API Chat Module_ for Perfex CRM. Here's an explanation of how these features work:

***

### _1. Chat Tags_

#### _What Are Chat Tags?_

Chat tags are labels or markers that you can apply to a chat to categorize or organize conversations based on context or priority. Tags are especially useful for identifying the purpose or status of a conversation at a glance.

#### _Benefits of Chat Tags_

* _Organization_: Easily sort or filter conversations based on tags like "Support," "Sales," "High Priority," etc.
* _Search and Retrieval_: Quickly search for chats related to specific topics or contexts.
* _Improved Workflow_: Helps team members understand the purpose of a conversation without needing to read through the entire chat history.

#### _How to Use Chat Tags_

* _Adding a Tag_:
  1. Open the chat you want to tag.
  2. Click on the _Tag Icon_ (or relevant button for tagging).
  3. Select an existing tag or create a new one (e.g., "Inquiry," "Follow-Up," "Urgent").
* _Viewing Tags_:
  * Tagged conversations will display the tag label alongside the contact's name in the chat list for easy identification.

***

### _2. Pin Chat_

#### _What Is Pin Chat?_

The _Pin Chat_ feature allows users to pin specific conversations to the top of the chat list, ensuring they remain easily accessible even as new chats come in.

#### _Benefits of Pinning Chats_

* _Quick Access_: Keep important or high-priority conversations at the top of the chat list for quick access.
* _Stay Organized_: Avoid losing track of critical discussions among numerous chats.
* _Enhanced Collaboration_: Team members can focus on pinned chats for ongoing projects or urgent client queries.

#### _How to Pin a Chat_

1. Go to the chat list in the _WhatsApp_ module.
2. Locate the conversation you want to pin.
3. Click on the _Pin Icon_ next to the chat.
   * The pinned chat will move to the top of the chat list and remain there until unpinned.

#### _How to Unpin a Chat_

1. Click on the _Pin Icon_ again for the pinned chat.
2. The chat will return to its normal position in the list, sorted by the most recent messages.

***

### _3. Additional Features for Chat Management_

#### _Deleting Chats_

* To delete a conversation, click the _Trash Icon_ next to the chat.
* This will remove the chat from your view, but the data will remain in the database for record-keeping (depending on your module’s settings).

***

### _Best Practices for Using Tags and Pinning Chats_

1. _Standardize Tag Usage_:
   * Define a set of commonly used tags for your team, such as "Support," "Sales," "Follow-Up," or "Closed."
   * This ensures consistency across all chats and avoids duplication of tags.
2. _Pin Only Critical Chats_:
   * Use the Pin Chat feature for conversations requiring immediate attention, such as ongoing support cases or high-value leads.
   * Unpin chats once the issue is resolved to keep the pinned list manageable.
3. _Combine Features_:
   * Use tags and pinning together for optimal chat organization. For example:
     * Pin an "Urgent" chat and add the tag "Follow-Up" for additional clarity.
4. _Periodic Review_:
   * Review pinned chats and tags periodically to ensure they are up-to-date and relevant.

***

By effectively utilizing _Chat Tags_ and _Pin Chat_, users can streamline their workflow, enhance communication organization, and improve responsiveness within the Perfex CRM WhatsApp module.

