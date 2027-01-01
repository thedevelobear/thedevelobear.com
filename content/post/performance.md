---
date: 2018-09-25
updated: 2027-01-01
slug: 5-things-to-improve-performance
title: 5 things you can do to speed up your React app 🏎
description: "Fortunately, this won’t be another post that just nags about technology being ahead of us or our inability to fully use its potential, but there is one thing I just have to complain about – we are lazy enough to just be OK with it. We don’t even try to pursue it."
tags: [code]
image: /img/5-things-to-improve-performance/Bearmula_One.png
color: "#ffc7c2"
---

## Short Intro
It is a well-known fact that people aren’t able to use all the potential hidden inside their personal computers, laptops or even smartphones. Just stop for a second and look around: we have technology that is capable of doing things that we cannot possibly imagine, yet we struggle to create a website that doesn’t lag on the newest MacBook Pro or create an android app that won’t crash every now and then on an 8 gig snapdragon 845 smartphone. We have hundreds, or even thousands of times more computing power than people had when they reached the moon.

Fortunately, this won’t be another post that just nags about technology being ahead of us or our inability to fully use its potential, but there is one thing I just have to complain about: we are lazy enough to just be OK with it. We don’t even try to pursue it. **Most developers don’t think about the performance of their apps because they know that our devices are getting stronger and stronger every year.**

> “If you want to change the world, first change yourself” ~ every coach ever

That’s why I’m going to give you a few tips on how you can speed up your React apps and be proud that you at least tried.

## 1. Let React Compiler do the boring part
When I first wrote this post, this tip was about changing `Component` to `PureComponent`. These days you can get the same effect (and more) without touching your components at all. [React Compiler](https://react.dev/learn/react-compiler/introduction) is a build-time tool that memoizes your components, the values inside them and even the JSX they return. Install it:

```bash
npm install -D babel-plugin-react-compiler@latest
```

And add it to your Babel config:

```js
// babel.config.js
module.exports = {
  plugins: [
    'babel-plugin-react-compiler', // must run first!
    // ...other plugins
  ],
};
```

Voilà. If you use Vite, Next.js or something else, the setup looks a bit different, so check the [installation guide](https://react.dev/learn/react-compiler/installation). It works best with React 19, but it supports React 17 and 18 too.

There is a catch, of course. The compiler only works well if your components follow the [Rules of React](https://react.dev/reference/rules), and it doesn't optimize class components. So if your app is a few years old, turn it on [step by step](https://react.dev/learn/react-compiler/incremental-adoption).

### What about the other Babel plugins?

I used to recommend two of them here: @babel/plugin-transform-react-constant-elements and @babel/plugin-transform-react-inline-elements. You can forget about both. The compiler already reuses elements that don't change, so you don't need the first one. The second one creates elements in a format that React 19 doesn't accept, so your app will simply crash.

## 2. toUpdate || !toUpdate – memo?
No compiler in your project? Then you need to tell React what to skip yourself. By default, when a component re-renders, React re-renders all of its children too, even if their props are exactly the same.

### Prevent unnecessary re-renders

The easiest way is to wrap your component in [memo](https://react.dev/reference/react/memo):

```jsx
import { memo } from 'react';

const BearComponent = memo(function BearComponent({ isPanda }) {
  return <span>{isPanda ? '🐼' : '🐻'}</span>;
});
```

Now React will do a shallow comparison of the props and skip the render if nothing changed. Keep in mind that a shallow comparison is easy to break. If you pass a new object, array or function on every render, the props are different every time and your memo does nothing. That's what `useMemo` and `useCallback` are for.

### Check the props yourself

Imagine a scenario in which you need to re-render the BearComponent only if the “isPanda” prop is changed, no matter what happens to a bunch of other props passed. You can pass your own comparison function as the second argument:

```jsx
const BearComponent = memo(
  function BearComponent({ isPanda }) {
    return <span>{isPanda ? '🐼' : '🐻'}</span>;
  },
  (prevProps, nextProps) => prevProps.isPanda === nextProps.isPanda
);
```

Be careful with this one. If you forget about a prop that the component actually uses (functions count too!), it will keep showing old data.

### Still using classes?

[PureComponent](https://react.dev/reference/react/PureComponent) and shouldComponentUpdate() still work, so you don't have to rewrite anything in a panic. React just doesn't recommend class components in new code anymore. The [Recompose](https://github.com/acdlite/recompose) library, which I recommended here before, is no longer maintained. Its author joined the React team and recommends using Hooks instead.

## 3. Find out what really re-renders
Before you start wrapping everything in memo, check what is actually slow. Not every re-render is bad, and most of them are really cheap.

The best place to start is the Profiler tab in [React Developer Tools](https://react.dev/learn/react-developer-tools). Record it while using your app and you'll see which components rendered and how long it took. If you're using React 19.2 or newer, you'll also find [React Performance tracks](https://react.dev/reference/dev-tools/react-performance-tracks) in the Performance panel in Chrome. In development you can click on a component there and see which props changed.

If you prefer to observe the console, there's [why-did-you-render](https://github.com/welldone-software/why-did-you-render), which notifies you about potentially unnecessary re-renders. It replaced the why-did-you-update library I recommended here before. Two things to remember: use it only in development, and don't use it together with React Compiler, because its author believes they are incompatible.

## 4. Debounce input handlers
A debounce function can be used to delay certain events so that they don’t get fired up every millisecond. For example, if you create a search input that fetches the suggestions you should debounce the fetching method so that you don’t call the API every time the onChange event handler fires (users can type really fast). It will cause a bearly (😎) noticeable delay between typing and getting the suggestions, but it can significantly improve the overall performance.

With Hooks you don't even need a library for that:

```jsx
import { useEffect, useState } from 'react';

function SearchBar() {
  const [query, setQuery] = useState('');

  useEffect(() => {
    if (!query) return;

    const timeout = setTimeout(() => {
      // ...some fetching logic
    }, 250);

    // Runs before the next effect, so only the last keystroke survives
    return () => clearTimeout(timeout);
  }, [query]);

  return <input value={query} onChange={(event) => setQuery(event.target.value)} />;
}
```

If it's not the API but rendering the results that is slow, take a look at [useDeferredValue](https://react.dev/reference/react/useDeferredValue) instead.

Another example could be when you have a window resize listener and want to change layouts when the window resizes. First check if you need JavaScript for that at all, because media queries and [container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries) can do a lot. If you do, you can create a debounced window resize handler which waits… let’s say 1 second before changing the layouts in your app.

```jsx
import { useEffect } from 'react';

function useDebouncedResize(onResize) {
  useEffect(() => {
    let timeout;

    const handleResize = () => {
      clearTimeout(timeout);
      timeout = setTimeout(() => {
        onResize({ width: window.innerWidth, height: window.innerHeight });
      }, 1000);
    };

    window.addEventListener('resize', handleResize);
    return () => {
      clearTimeout(timeout);
      window.removeEventListener('resize', handleResize);
    };
  }, [onResize]);
}
```

## 5. Reduce bundle size
Reducing bundle size reduces the time needed to fetch our JavaScript code from server to client. It is really important because we don’t want our users to wait too long.

### We're up all night to get chunky

> “She's up all night 'til the sun
>
> I'm up all night to get some (performance improvements)
>
> She's up all night for good fun
>
> I'm up all night to get chunky.”
>
> ~ Daft Punk

Developers should minify and obfuscate their code before deploying it to production. This rule itself is perfectly fine and obvious to most developers; however what if the minified bundle is still big enough to cause delays while fetching it from the server? Simple minification is fine for smaller React apps, but if you see that fetching it takes too much time, you should take a look at code splitting, which is a built-in feature of most bundlers, like Webpack or Vite. It breaks the JavaScript code into smaller chunks, so the client only downloads what it needs at the moment.

In React you can do it with [lazy](https://react.dev/reference/react/lazy) and Suspense:

```jsx
import { lazy, Suspense } from 'react';

const BearGallery = lazy(() => import('./BearGallery.js'));

function App() {
  return (
    <Suspense fallback={<p>Waking up the bears...</p>}>
      <BearGallery />
    </Suspense>
  );
}
```

The code splitting topic is quite extensive and I could probably write a separate post about it, so as long as I don’t have one, you can use the guide from the official [Webpack docs](https://webpack.js.org/guides/code-splitting/).

### Check your imports

There is a really easy way to reduce bundle size by just checking your imports. When using methods or components from 3rd party libraries, make sure you import only the things you need, not the whole library itself. Modern bundlers can remove unused code from libraries shipped as ES modules, but lodash isn't one of them. For instance, if you’re using lodash and need the fill method, import it directly instead of calling it on lodash object:

```js
// Instead of this

import _ from 'lodash';

const array = [1, 2, 3];
_.fill(array, '🐻');

// Do this

import fill from 'lodash/fill';

const array = [1, 2, 3];
fill(array, '🐻');
```

And sometimes you don't need the library at all. `array.fill('🐻')` is built into JavaScript and weighs exactly 0 kB.

## TL;DR

---
Use [React Compiler](https://react.dev/learn/react-compiler/introduction) and let it do the memoization for you.

---
No compiler? Wrap your components in memo, so they don't re-render when their props are the same.

---
Check what really re-renders with the Profiler in React Developer Tools before you optimize anything.

---
Debounce methods that are fired frequently, for example input change handlers with API calls.

---
Reduce bundle size by using code splitting (check [Webpack docs](https://webpack.js.org/guides/code-splitting/)) and importing methods and components directly.

---

## Summary

Let me just quote myself here…

> “Most developers don’t think about the performance of their apps because they know that our devices are getting stronger and stronger every year.”

If you read this post, or maybe you just glanced at it but decided to use some of the included tips, then you are not like “most developers”. You’re probably not OK with the performance of your apps and you want to change something — that’s great, I salute you!

Of course there are many other ways to improve performance of your React apps, but hey, we all have to start somewhere, right? I might write part 2 when I find something worth mentioning on this.blog (😎) but until then… have fun speeding up your apps!

Hey, one more thing. I've created the graphics with the help of [www.vecteezy.com](https://vecteezy.com)
