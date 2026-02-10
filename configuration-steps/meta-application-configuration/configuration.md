---
description: >-
  Follow the steps carefully to connect your WhatsApp Cloud API with Perfex CRM
  and enable real-time messaging.
---

# 👷‍♂️ 1a) Manual Connection (Recommended)

## 🔧 Configuration Steps

***

## 1: Create a Facebook Developers Account

1. Login to your Facebook account and visit [Facebook Developers](https://developers.facebook.com/). Click **Get Started**.
2. Enter your phone number for verification.
3. Choose **Developer** role.

<figure><img src="../../.gitbook/assets/image (73).png" alt="Facebook Developers Get Started"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (74).png" alt="Phone Number Verification"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (20).png" alt="Select Developer Role"><figcaption></figcaption></figure>

***

## 2: Create a Facebook App

1. Click **Create App**.

<figure><img src="../../.gitbook/assets/image (59).png" alt="Create Facebook App"><figcaption></figcaption></figure>

2. Choose **Business** as app type.

<figure><img src="../../.gitbook/assets/image (60).png" alt="Select Business App"><figcaption></figcaption></figure>

3. Provide business information and app details.

<figure><img src="../../.gitbook/assets/image (61).png" alt="Business Information"><figcaption></figcaption></figure>

4. Navigate to **WhatsApp** product → Click **Set Up**.

<figure><img src="../../.gitbook/assets/image (62).png" alt="Set Up WhatsApp Product"><figcaption></figcaption></figure>

5. Accept WhatsApp Terms.

<figure><img src="../../.gitbook/assets/image (63).png" alt="Accept Terms"><figcaption></figcaption></figure>

6. Send a test message.

<figure><img src="../../.gitbook/assets/image (64).png" alt="Send Test Message"><figcaption></figcaption></figure>

***

## 3: Connect Your Phone Number

1. Click **Add Phone Number**.

<figure><img src="../../.gitbook/assets/image (51).png" alt="Add Phone Number"><figcaption></figcaption></figure>

2. Fill business information and click **Next**.

<figure><img src="../../.gitbook/assets/image (52).png" alt="Business Info for Number"><figcaption></figcaption></figure>

3. Add a WhatsApp number (must not be linked to existing WhatsApp).

<figure><img src="../../.gitbook/assets/image (53).png" alt="Add WhatsApp Phone Number"><figcaption></figcaption></figure>

4. Verify phone number using 6-digit code.

<figure><img src="../../.gitbook/assets/image (56).png" alt="Phone Verification Code"><figcaption></figcaption></figure>

5. Confirm phone number is connected.

<figure><img src="../../.gitbook/assets/image (57).png" alt="Phone Connected"><figcaption></figcaption></figure>

***

## 4: Webhook Configuration

1. Head to **Configuration** in WhatsApp Module Settings.
2. Click **Edit** Webhook.

<figure><img src="../../.gitbook/assets/image (66).png" alt="Open Webhook Config"><figcaption></figcaption></figure>

3. Enter the **Webhook URL** and use a **Verification Token** (you will later need to add it in the module's settings).

<figure><img src="../../.gitbook/assets/image (68).png" alt="Enter Webhook URL and Token"><figcaption></figcaption></figure>



4. Subscribe to the following **critical webhook events** for a complete WhatsApp integration:

| Event Name                       | Purpose                                                                              |
| -------------------------------- | ------------------------------------------------------------------------------------ |
| `messages`                       | Receive incoming and outgoing WhatsApp text, media, and interactive messages.        |
| `message_status`                 | Track the delivery status of messages (delivered, read, failed, etc.).               |
| `message_template_status_update` | Get updates on the approval or rejection status of your message templates.           |
| `account_review_update`          | Get notified when your WhatsApp Business Account undergoes review or status changes. |
| `phone_number_name_change`       | Receive alerts when your connected phone number's display name is changed.           |
| `template_category_update`       | Monitor changes to template categories (marketing, transactional, etc.).             |
| `template_quality_update`        | Track the quality rating (green/yellow/red) of your message templates.               |

✅ **Important Note:**\
Subscribing to these events ensures you:

* Receive real-time new messages and delivery receipts
* Monitor your template status and quality
* Track account and phone number changes proactively

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

***

#### 🔑 Step 5: Generate a Permanent Access Token

1. Go to [Meta Business Manager](https://business.facebook.com/).
2. Navigate:\
   **Business Settings** → **Users** → **System Users** → **Add** (Create a System User).
3. Assign a **name** and select **Admin** role for the System User.

<figure><img src="../../.gitbook/assets/image (82).png" alt="Create System User"><figcaption></figcaption></figure>

4. After creating the System User:
   * Assign **assets** (your App).
   * **Grant all required permissions**.
5. **Generate the Access Token**:
   * Click **Generate New Token**.
   * When selecting permissions, ensure you select the following **scopes**:

| Required Scope                    | Purpose                                    |
| --------------------------------- | ------------------------------------------ |
| `whatsapp_business_management`    | Manage WhatsApp Business Account           |
| `whatsapp_business_messaging`     | Send and receive WhatsApp messages         |
| `business_management`             | Manage business assets like apps and pages |
| `pages_messaging`                 | Manage Facebook Page messaging             |
| `pages_show_list`                 | Retrieve list of pages you manage          |
| `whatsapp_business_manage_events` | Manage WhatsApp Webhook events             |

✅ **Important Note:**\
These scopes must be selected for successful WhatsApp API integration and automated webhook management.

<figure><img src="../../.gitbook/assets/image (83).png" alt="Generate System User Access Token"><figcaption></figcaption></figure>

6. Copy the generated **Permanent Access Token**.

✅ Paste copy the **Access Token** - you will need it later.

***

## 🎯 You’re done with the application's configuration

### **Whats Next?**

1. Switch your App from **Development Mode** to **Live Mode**.
2. **Continue with 2) guide**, configuring the necessary values within Perfex CRM.

<br>

