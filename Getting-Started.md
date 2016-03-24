# Installation
1. Download the files from the repository (`/front_router` and `/front_router.php`).
2. Upload the above to the `/plugins` directory of your GetSimple installation.
3. Log in to the Administration Panel.
4. Go to the **Plugins** tab and enable the **Front Router** Plugin.

# Management
1. From the Administration Panel, go to the **Plugins** tab.
2. From the Plugins section, click **Manage routes** from the sidebar.
3. Click **Add Route** to add a new route. All routes must have a routing URL (a valid
regular expression where forward slashes shouldn't be escaped (e.g. `page/(.*)`)) and
an action (which dictates what to do when the route is successful). These should
return an `array` with a `title (string)` and a `content (function)`, where `content`
is parameterised by the matches on the route.
4. Click **x** next to a route to delete it. You will be given a window prompt first in
case you wish not to delete it.
5. Reorder routes on the page by dragging their grey containers. They should be ordered
by their specificity (e.g. if you have an error route for a page like `page/(.*)`, that
should come after any other routes on `page`.
5. Changes will not be saved until you click **Save Changes**. Do so to save your work.

If your route is successfully matched to the user's URL, and the URL isn't of an existing
page, the action will be executed. The page title and content will change in accordance
with the `title` and `content` values provided by your action.