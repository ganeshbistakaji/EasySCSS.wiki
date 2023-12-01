# Using EasySCSS Hyperlinks

To create a hyperlink with EasySCSS, follow these steps:

1. Create an HTML hyperlink with a class name, for example, `.es_link`:

   ```html
   <a href="#" class="es_link">Click me</a>
   ```


2. In your SCSS file, select the .es_link class:

   ```scss
   .es_link {
      // Hyperlink styles will go here
   }
   ```


3. The order of arguments is:

   ```
   font-size | font-weight | background-color | color | padding horizontal | padding vertical | text-decoration | opacity (only for hover)
   ```

   Use units like ```px, rem, em, or %``` for measurements.

   pass ```null``` if you want default style for some specific argument. But if you want completely default style then do not pass any argument or pass the variable directly for a specific value for example hyperlink($font-size: 20px);. View the list of variables [here](https://github.com/ganeshbistakaji/EasySCSS/wiki/VARIABLES) .

   Example for a hyperlink:

   ```scss
   .es_hyperlink {
       @include hyperlink(16px, 400, transparent, blue, 0px, 0px, none);
   }
   ```
   You can customize these values based on your design requirements.


4. For hover effects, use the corresponding hover mixin:

   ```scss
   .es_link:hover {
        @include hyperlink_hover();
   }
   ```

   Or, you can nest it within the ```:hover``` pseudo-class:

   ```scss
   .es_link {
      // Add your own transition property
      &:hover {
         @include hyperlink_hover();
      }
   }
   ```