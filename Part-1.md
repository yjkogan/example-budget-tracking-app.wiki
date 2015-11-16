**Goal of this example:** Learn the basics of creating a React component and displaying an array of elements.

Let's start with the `SpendingItem.js` file. Right now, it just says "Put content here". We're going to change this to show the amount of the purchase and the category of the purchase. These are going to be passed in via the `props` variable, so let's do that first.

Go to the `App.js` file and add the props to the `<SpendingItem />` element. Next, return to `SpendingItem.js` and change the markup to show the information you want. Now look at localhost:3000. Does the item show what you passed in?

Now we want to loop over all the example items in our state. To do this, we need to [`Array.prototype.map'](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) over the state's "spending" property. Map loops over ever element in an array and lets you modify it before returning. In this case, we'll be turning it into a JSX element. This is a common pattern in React. We'll be looping over `this.state.spending` and within each step of the loop, we're going to return a `<Spending Item />`, with props set to the values of the item we're on within the loop.

Now go back to localhost:3000 and open the developer console. You should see the following error:

```js
"Warning: Each child in an array or iterator should have a unique "key" prop. Check the render method of `App`."
```

This is because when rendering arrays, React relies on a special prop called `key` to determine whether to create a new DOM element, or whether to reuse and old one. Let's fix this by adding a `key` prop to the `<SpendingItem />` being returned in the loop and set it to the item's (magical) id property.

That's it! Next we'll be creating a form that will allow us to add a new item to the list of spending items.
