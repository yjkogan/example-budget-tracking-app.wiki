**Goal of this example:** Explore and extend a real-world example budget-app.

The example code in this part uses a couple of new libraries, [react-router](https://github.com/rackt/react-router) and [react-redux](https://github.com/rackt/react-redux).

react-router provides a way for the different URL paths to load different parts of your react app. It's a neat way of organizing a more complicated application, and the docs are very digestable.

Redux is a library for your data model.  It's a rethinking of [facebook's flux](https://facebook.github.io/flux/) framework for managing your data model. At it's core, it's just a way of storing your application's "state" on the root component (in our case, "App") without actually storing it on the component itself. The docs can be pretty intimidating but the basics aren't particularly complicated!

The example code has already set up the router with two screens. The one we've been working on so far is just `/`. We also have another screen at `/categories` that will be a place to see, add, and delete categories.

The first task is to fetch the categories from the server and display them on the `/categories` screen. You'll need to modify the `getCategories` method in the `actions/categoryActions.js` file to make an AJAX request with axios, and then set up the reduce in `state/categories.js` to listen to when the action completes. You can look at the similar code in their `spending` counterparts for some pointers. I've put a couple categories on the server so you'll know it's working if you see "Server Food (POWER)" and "Server Home (CO-LO)" displayed

Once you've gotten the categories to display on the categories screen, see if you can get the dropdown in the AddNewSpendingForm to be the categories from the server.

Finally, create a way to add categories to the list. This will probably look similar to the form on the spending screen. **For a bonus, create a way to delete a category as well.**

---

And that's it! You can go even further by creating a way to set a budget by category and then calculating if you're spending has gone over in that category. If you go far enough, you may have to modify the fake api server, which lives in `server.js`. You may even want to write your own API server so that you can hook it up to a database, else your categories and spending will keep disappearing every time you reset the server.

If you have any questions at all, feel free to open an issue on this repository (or if I don't respond for a bit, email me)