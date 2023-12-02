# Using EasySCSS Forms

To create a form with EasySCSS, follow these steps:

1. Create an HTML input with a class name, for example, `.es_input`:

   ```html
   <input class="es_input" placeholder="Enter Your Text">
   ```


2. In your SCSS file, select the .es_input class:

   ```scss
   .es_input {
      // Input styles will go here
   }
   ```


3. Now, you can choose from different input sizes (s, m, lg, xl) and apply custom styles using the mixin. The order of arguments is:

   ```
   width | height | font-size | font-weight | background-color | color | padding horizontal | padding vertical | margin horizontal | margin vertical | border-width | border-color | border-style | border-radius | outline
   ```

   Use units like ```px, rem, em, or %``` for measurements.

   pass ```null``` if you want default style for some specific argument. But if you want completely default style then do not pass any argument or pass the variable directly for a specific value for example hyperlink($font-size: 20px);. View the list of variables [here](https://github.com/ganeshbistakaji/EasySCSS/wiki/VARIABLES)

   Example for a medium-sized input:

   ```scss
   .es_input {
       @include input_m(128px, 64px, 16px, 400, #ce679a, white, 16px, 8px, 0px, 0px, 2px, #ce679a, solid, 5px, none);
   }
   ```
   You can customize these values based on your design requirements.


4. For hover effects, use the corresponding hover mixin:

   ```scss
   .es_input:hover {
        @include input_hover_m();
   }
   ```

   Or, you can nest it within the ```:hover``` pseudo-class:

   ```scss
   .es_input {
      // Add your own transition property
      &:hover {
         @include input_hover_m();
      }
   }
   ```




The hover effect changes the background to ```transparent```.