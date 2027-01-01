---
date: 2019-06-28
updated: 2027-01-01
slug: styling-cognito-verification-email
title: How to customize verification emails in Amazon Cognito? Use Lambda!
description: "Cognito provides a way to verify the users, the developer should be responsible for customising what it looks like. You can edit the messages in the console now, but if you want a different e-mail for each event, you still need a Lambda."
tags: [code]
image: /img/Styling-cognito-verification-email/bearverless.jpg
color: "#d4d4d4"
---

## The problem

Let’s say you want your users to be able to reset their passwords through the Sign-in page inside your app. If you have e-mail verification enabled in Cognito (which in most cases you should have) the user will have to copy the received verification code from the e-mail and paste it in your app. The problem is that the e-mails sent from Cognito by default look like poop 💩

![The plain default verification email sent by Cognito](/img/Styling-cognito-verification-email/default_email.png)

It’s understandable though – Cognito provides a way to verify the users, the developer should be responsible for customising what it looks like. When I wrote this post, **the problem** was that Cognito didn’t provide a way to customize those messages easily. You could customize the MFA (Multi-Factor Authentication) message and your user invitation messages in the console – but not the verification email 🤷🏼‍♂️

**That has changed.** Now you can open your user pool, go to _Message templates_ and [edit the verification message there](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-settings-message-customizations.html), HTML included. If one template is enough for you, do that and close this tab, you don’t need a Lambda.

There is a catch, though. It’s one template for everything that sends a verification code. Someone who has just signed up and someone who forgot their password will get the same e-mail. If you want them to be different, keep reading.

## The solution – lambdas!

You can create a Lambda function and connect it to the _Custom message_ trigger of your user pool. Cognito calls it before sending a message, so you can override what’s inside.

In order to do that, you need to:

**1.** Visit [AWS Lambda console](https://console.aws.amazon.com/lambda)

**2.** Go to _functions_ tab and click _Create function_.

**3.** Choose _Author from scratch_ and enter the desired function name. In my case it will be _customizeVerificationEmail_. Leave the latest Node.js as the runtime.

(An earlier version of this post told you to use the _cognito-sync-trigger_ blueprint here. Don’t. It’s made for Cognito Sync, which synchronizes user data between devices and has nothing to do with e-mails.)

**4.** In the permissions section you can use an existing role with proper permissions or let AWS create a new role with basic Lambda permissions. Let’s choose _Create a new role with basic Lambda permissions_.

**5.** Press _Create function_.

**6.** **LOOK HERE IF YOU ONLY WANTED THE LAMBDA FUNCTION CODE** – Scroll down to the code editor.

You’ll see a standard boilerplate function there. You can delete it and replace it with your own function. In my case it’ll look like that:

```js
export const handler = async (event) => {
  const forgotPasswordMessage = `
    ➡️PLACE YOUR HTML HERE⬅️
  `;

  if (event.triggerSource === "CustomMessage_ForgotPassword") {
    event.response.emailMessage = forgotPasswordMessage;
  }

  return event;
};
```

If you have an older function that uses _callback(null, event)_, keep in mind that it [won’t work on Node.js 24 and newer](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-handler.html).

This one only changes the “forgot password” e-mail. If you want to style the one that users get after signing up, check for _CustomMessage_SignUp_. Here’s [the list of all the trigger sources](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-custom-message.html).

When you’re done, press _Deploy_.

E-mail templates tend to be huge, so I've replaced mine with a placeholder.

See that ➡️PLACE YOUR HTML HERE⬅️ placeholder in _forgotPasswordMessage_ variable? That's the place where you want to place your html code.

Of course you can **[view my html template here](https://gist.github.com/thedevelobear/599ef0a693aa870a26e4714086136203)**.

**❗️ALERT – you need to place a verification code in the html❗️**

You need to place _`${event.request.codeParameter}`_ somewhere in the HTML code. It will be replaced by the verification code the user needs to copy.

You can also use params from Cognito, like _`${event.userName}`_ which is replaced by a Cognito username.

**7.** Head to the Cognito panel, open your user pool and go to the _Extensions_ menu. Choose _Add a Lambda trigger_, pick the _Custom message_ trigger and assign the Lambda function that you've just created.

If you still get the old e-mail, check your _Message templates_. AWS warns that a template set in the console can override the one from your function.

### The result

The result should look something like this:

![The customised verification email](/img/Styling-cognito-verification-email/email.png)

That’s it. It’s not hard to do that, but it took me a long time to get it working in the first place, so I thought I could share it with you.

Hey, one more thing. I've created the graphics with the help of [www.vecteezy.com](https://vecteezy.com)
