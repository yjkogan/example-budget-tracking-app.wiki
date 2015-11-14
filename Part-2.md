**Goal of this example:** Learn how to accept user input in React.

Now we're going to create a form so that you can add items to your list of spending. Let's start by getting the form working. Go to `AddNewSpendingForm.js`. You'll notice we have a `number` input, a `select` input, and a submit button. If you visit `localhost:3000` and try to change the inputs, you'll see that they don't change! How weird! That's because these are [controlled components](https://facebook.github.io/react/docs/forms.html#controlled-components). That means that they only ever show what's being passed as their `value` prop.

Notice that for both inputs, the values being passed in are from the component's state. We're going to have to give both inputs an `onChange` prop that's a function that whenever the input changes, we then update the state. The parameter passed to the onChange function is an event. To get the input's name you can access `event.target.name` and to get its value you can access `event.target.value`.

You also need to know how to update the state! React components have a function [`setState`](https://facebook.github.io/react/docs/component-api.html#setstate) that takes an object and then updates the component's state to match that object. Another thing we haven't mentioned about yet is that you can add functions to your react component. You'll notice this in `App.js`, which has a `handleSubmit` function. I recommend creating a similar function or functions to handle your inputs changing.

Okay, so now that the inputs are working, we need to actually get the submit function to work! If you click the "Add" button you'll see an alert pop up saying that things are wired up but nothing's happening. The first thing to do is to find a way to pass the state up from the form to the callback function that's coming from app. You'll probably need to modify how you're calling `this.props.onSubmit` so that you can pass the state back. Once you've done that, you'll need to update the App's `state` with that new data, again using `setState`.

**As a bonus, only add a spending item to the list if it's valid. One possible validation is to require that it have a category other than "None". Feel free to come up with your own in addition!**

Alright! Now you've got a list of your spending and a way to add to it. Next, we'll be showing how to do this and save the state to the server.