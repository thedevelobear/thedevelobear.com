---
date: 2019-03-23
updated: 2027-01-01
slug: logpoints
title: 'Chrome DevTools: using Logpoints for on-demand JavaScript debugging.'
description: "Google Chrome v73 introduced a cool new feature I’d like to share with you. It’s called logpoints and it’s meant to make it easier to debug the source code of a web app."
tags: [code]
image: /img/Logpoints/Logpoints.png
color: "#ffc7c2"
---

## Intro
This short post is an addition to my previous post about logging in JavaScript – [Logging and debugging in JavaScript. A few methods I use on a daily basis.](/post/logging-and-debugging/)

Google Chrome v73 introduced a cool new feature I’d like to share with you. It’s called **logpoints** and it’s meant to make it easier to debug the source code of a web app. It’s not a new concept, but now it’s accessible through **Google Chrome** and **VSCode**.

## What are Logpoints? When and where to use them?
*Logpoints* are variants of breakpoints that just… don’t break the execution of your code. They are meant to be used when you don’t want to stop and reload your app but you need to see the value of certain variables during runtime. You can add *logpoints* to the source code on the fly by “injecting” the logging statements into your application logic. The output will be just like when you put console.logs in your code. Using them, you could for example inspect how state mutates throughout the lifetime of your app. You can also use them to make assertions and counts, just like with [console methods I described here](/post/logging-and-debugging/).

Another great feature of *logpoints* is that they live in your DevTools and not in your code, so you won’t have to deal with removing all the statements from your code in your IDE. Keep in mind that DevTools remembers them, even after you close and reopen it. When you’re done, you can remove them all in the Breakpoints section of the Sources panel.

## How to use Logpoints?
I wrote a really simple function that increments the variable from 0 to 10 with a timeout of one second.

```js
let bears = 0;
let timeout = null;

const incrementBears = function () {
    bears++;
    timeout = setTimeout(incrementBears, 1000);
    if (bears === 10) {
        clearTimeout(timeout);
    }
}

incrementBears();
```

If we run this code in the browser we won’t see any feedback, because there are no logs inside. Let’s put one. 

You can do this by right-clicking the line number near your source code and selecting the “Add logpoint…” option. 

![Chrome DevTools context menu with the “Add logpoint” option on a line number](/img/Logpoints/logpoints-1.png)

From there we can describe our message and variables we want to log. 

![Logpoint editor with a message and the variables to log](/img/Logpoints/logpoints-2.png)

After refreshing the tab, we’ll see that we have our message in the console displayed every second. 

![Screen recording: the logpoint message appearing in the console every second](/img/Logpoints/logpoints-vid-1.mp4)

Let’s add another one, this time, let’s put it inside the if statement (line 8). I’ll also change the timeout to 2 seconds so that I can show you that we can insert *logpoints* during runtime.

![A second logpoint placed inside the if statement](/img/Logpoints/logpoints-3.png)

![Screen recording: adding a logpoint while the code is running](/img/Logpoints/logpoints-vid-2.mp4)

For this example I’ve used “LOL 🤪” message, because I’m that mature, but you can use whatever you want, you know? Chrome treats it just like the arguments of a console.log, so you can use template literals with `${}` or simply separate your variables with commas: `"Bears:", bears`. 

### Use logpoints in VSCode

You can easily place *logpoints* inside of VSCode by following the same steps described before. Right click, choose “Add Logpoint…” and insert your message. The syntax is a bit different here: you type plain text and put expressions in {}, like `We have {bears} bears`. Keep in mind that you need to have your debugger attached to Chrome’s process in order to debug your app from VSCode. You can do that by creating launch or attach configs, or with the “Debug: Open Link” command ([more about this here](https://code.visualstudio.com/docs/nodejs/browser-debugging)). For Node.js there’s also [auto attach](https://code.visualstudio.com/docs/nodejs/nodejs-debugging).

## Debugging production apps?
 
You can use *logpoints* in order to debug your production apps, but when it comes to JavaScript, our sites are often minified and obfuscated on production. Luckily, you don’t have to disable those mechanisms. If you have [source maps](https://developer.chrome.com/docs/devtools/javascript/source-maps), DevTools will show you the original code and you can put your logpoints there, without stopping the whole environment or putting console.logs in production code. Just remember that if your source maps are public, your source code is public too.

## Summary
That’s it for this quick tutorial. This concept isn’t new, but it is helpful and it lets you save some time and nerves. Remember how to use logpoints in case your next production debugging session looks like this…

![Meme about debugging in production](/img/Logpoints/kimi.jpg)

Hey, one more thing. I’ve created the graphics with the help of www.vecteezy.com
