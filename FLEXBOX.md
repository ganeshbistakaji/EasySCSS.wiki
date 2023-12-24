# Using EasySCSS Flexbox

To create a flexbox with EasySCSS, follow these steps:

1. Create an HTML container with a class name, for example, `.es_flexbox`:

   ```html
   <div class="es_flexbox">
      <!-- Content -->
   </div>
   ```


2. In your SCSS file, select the .es_flexbox class:

   ```scss
   .es_flexbox {
      // Flexbox styles will go here
   }
   ```


3. Now, you can import the mixin. The order of arguments is:

   ```
   flex-direction | flex-wrap | flex-grow | flex-shrink | align-items | justify-content | row-gap | column-gap
   ```

   Use units like ```px, rem, em, or %``` for measurements.

   pass ```null``` if you want default style for some specific argument. But if you want completely default style then do not pass any argument or pass the variable directly for a specific value for example flexbox($row-gap: 20px);. View the list of variables [here](https://github.com/ganeshbistakaji/EasySCSS/wiki/VARIABLES)

   Example for a flexbox:

   ```scss
   .es_flexbox {
       @include flexbox(row, wrap, 0, 0, flex-start, flex-start, 0px, 0px);
   }
   ```
   You can customize these values based on your design requirements.