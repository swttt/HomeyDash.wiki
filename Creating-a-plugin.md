To create a plugin i have made a nice scaffolding script. So to get started you can run **`npm run scaffold`**

This script will walk you trough some basic info and creates the plugin in the apropiate directory.

### Folder structure
Now let's look at the plugin you created.
The scaffolding tool creates a directory with your plugin ID. 

Within that directory are a few files:
- index.js - This is where most of the basic info is stored
- Main.vue - This is your main plugin view
- Settings.vue - This is the settings view that gets added to the settings modal

### Adding the plugin to HomeyDash
The plugin won't be imported directly into HomeyDash, you need to add it yourself to **`src/components/plugins/index.js`**.
Make sure you use the **`plugin ID`** for the variable!

Now HomeyDash should refresh (**Note: Still not sure why, but the hot-reloading fails when editing anything else then .Vue files! If thats the case, closing the the window/tab and opening a new one fixes this!**)

### index.js
This is where most of the config data is stored.
Lets discus some of the options:

#### Adding a sidebar
You can include a custom sidebar by adding **`import sidebar from './CustomSidebar.vue'`**.
#### Changing the toolbar
You can override the toolbar with a custom one **`import toolbar from './CustomToolbar.vue'`**
#### Main content
This shouldn't be changed normally, this view is the main overview of your plugin.
#### Settings
This is optional! If your plugin doesn't need settings, you can remove this line and the `Settings.vue` component.

#### Variables
This part can be customized, so you can chose an icon, change the route(this is called `path` within vue-router) or make the plugin enabled by default.
Here are some docs for the options:
- Icon: http://quasar-framework.org/components/icons.html
- Route: https://router.vuejs.org/en/essentials/getting-started.html
- Enabled: True or false for the initial plugin state

### Main.vue
This is your main plugin view, everything you do here will show on the page.
It's a basic VueJS component, for more info on VueJS and the possibilities you should look at [**Getting started with VueJS**](https://vuejs.org/v2/guide/)

A few notes: 
- You have access to the `this.settings` object, thats in the computed part already
- The styling is done by default in stylus, you can change this to your own preferences

### Settings.vue
When settings are defined in your `index.js`, this view will automagically pop up in the settings modal.

A few notes here as well:
- You have access to the `settings objec`t and `plugin vars` by default (these are the props imported)
- To get to the plugin settings you need something like `settings.plugins[plugin.id]`