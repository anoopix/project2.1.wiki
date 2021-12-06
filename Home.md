# Welcome to Chirper!
Site by Anoop Rajeevan, created for IGME 430

## What is Chirper?
Chirper is a website in which users can create and log in to accounts, and post messages onto a public message board.
They are able to see not only their own messages, or "chirps", but also those from other users. It is essentially a recreation of Twitter.

## What is React being used for?
React is not only used to create the login, signup, and password change screens, but it is also used to create two interactive forms: the maker form and the search form.
The maker form is where the user can type in the message they want to chirp. They then click the "Send" button and the message is posted onto the live feed.
The search form is where the user can enter in a keyword that they can use to retrieve only those chirps that contain said keyword. They do so by clicking the "Search" button.
React also creates the live feed, where the list of chirps can be scrolled through.
It also creates both the Account settings menu just off the left side of the window, as well as the button in the top-left corner of the screen that reveals that menu to the user.

## Data being stored in Mongo
The data being stored in Mongo is a collection of accounts (username, password, salt, hash) currently signed up for Chirper, as well as a collection of chirps posted by every Chirper user. Each chirp consists of the actual message, the date and time in which it was sent, and the username of the account that sent it. All three of these properties are displayed on each chirp listed in the live feed.

## Handlebars use
Each handlebars page contains a header, with the Chirper logo, and either one or two large buttons directly underneath it. Clicking on the Chirper logo will direct a logged in user to the main live feed screen. A logged out user will simply be redirected to the login screen.
Handlebars is also used to show a tall gray div on the left side of the screen. This is meant to be a placeholder for any advertisements that could potentially be used on the site.
At the bottom of the screen are two divs: the message div and the footer div. The gray message div is empty unless an error occurs. Then the message will be displayed in red inside the div. The orange footer div will always contain information regarding the designer and developer of the site.
Other than that, Handlebars is mainly used as a sort of skeleton that waits for React elements to be rendered onto each empty div.

## Above and Beyond
I added a search engine that retrieves and prints out a list of chirps based on whether or not each message contains a keyword that the user enters.
I also implemented a white, gray, and orange color scheme that carries over to all of the buttons that change to different shades of orange depending on their status (hover, active, etc.).
For each chirp, I figured out how to record and display the time and date that each chirp was made, as well as the user that created each chirp.
Even though the project is heavily based off of the Domomaker homework, I did change it so that instead of the user only being able to see chirps that THEY made, they were now able to see all of the chirps made by every Chirper user, so it acted more like a Twitter feed.
I also created images: a placeholder icon for the user's avatar, and the favicon for Chirper.
I added a side menu for Account settings that slides in and out from the left side of the window, and it is animated. The code for this is borrowed from a W3Schools example with some changes, here: [How to Create a Sive Navigation Menu](https://www.w3schools.com/howto/howto_js_sidenav.asp)

## What went wrong?
There are currently five eslint errors. Three of them are essentially the same, in the code I use to let the user change their password, I modify a variable that was declared in the parameter. That variable's properties: username, password, hash are updated. That's why the same error shows three times.
There is also an issue with the styling. If the window vertically shrinks, the size of the main panel doesn't shrink. Instead, everything gets pushed down behind the footer and through the bottom of the window. I made it so that the page can't vertically overflow so it is less noticeable, but still.

Because there were a handful of things that took much longer to complete than I anticipated (search engine, password change), I didn't have time to add more of the things to the site that I wanted to include. These things include:
1. An option in the settings menu that gave the user the ability to change the color scheme of the site. For example, the site has a default orange, gray, and white style. They would've had the ability to change each of those colors.
2. An option in the settings menu to view chirps that only THEY created. As of now, the site only lets you view all users' chirps, as well as those that the user searches for.
3. I wanted to add more interactivity to each displayed chirp, such as the ability to like, comment, and "rechirp". That would've required modifying the chirp model, and at that point I had too little time, and was too flustered with everything else to get that done.