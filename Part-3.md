**Goal of this example:** Learn about the component Life Cycle and working with AJAX requests.

**Reference**
- [React component life cycle](https://facebook.github.io/react/docs/component-specs.html)
- [Axios AJAX library](https://github.com/mzabriskie/axios)

Let's take a look at `App.js`. Notice that we've add a method, `componentWillMount`. This is one of the React component lifecycle methods. It's called when the component starts to render and is a great opportunity to do initialization, like fetching data from the server.

I've already added an AJAX call to our dummy API server, using the axios library referenced above. You'll need to use the result in the second promise to update the state of the component. I've pre-configured the server to return one spending item so you'll know it's working if it shows an item in the list before you've added anything yourself.

Once you've got that working, you'll need a way to ADD to the list on the server. You'll have to modify the `handleSubmit` function to make a call to the server instead of just calling `setState`. The server is expecting a `POST` request, so check the axios documentation for how to do that. It's expecting the body of the request to look just like the spending item you created before, namely to have an `amountCents` property and a `category` property.

```js
{amountCents: 9001, category: 'Food'}
```

You can check the console to see what the server received.

The next thing to do is to take the response and update the state of the component with the new list of spending items.

Once you've got all this done, try to modify your coding so that the overlay that says `Loading...` appears when a request is in progress.

**Bonus: Clear out the state of the form when the form is submitted.**
**Mega bonus: Clear out the state of the form only after the request returns successfully.**

Now it's time to look at a more real-world example.