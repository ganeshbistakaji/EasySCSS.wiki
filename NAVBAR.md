# Using EasySCSS Navbar

To create a navbar with EasySCSS, follow these steps:

1. Create an HTML navbar with following HTML code: (DO NOT CHANGE THE CLASS NAMES)

   ```html
   <div class="nav">

      <input type="checkbox" id="nav-check">

      <div class="nav-header">
         <div class="nav-title">
            EasySCSS
         </div>
      </div>

      <div class="nav-btn">
         <label for="nav-check">
            <span></span>
            <span></span>
            <span></span>
         </label>
      </div>

      <div class="nav-links">
         <a href="#">HOME</a>
         <a href="#">ABOUT</a>
         <a href="#">TERMS</a>
         <a href="#">PRIVACY</a>
         <a href="#">CONTACT</a>
      </div>
        
   </div>
   ```


2. In your SCSS file, select the .nav class:

   ```scss
   .nav {
      // Navbar styles will go here
   }
   ```


3. The order of arguments is:

   ```
   navbar width | navbar height | navbar background color | logo font size | logo font weight | logo color | logo padding horizontal | logo padding verticle | navbar link font size | navbar link font weight | navbar link color | navbar link padding horizontal | navbar link padding verticle | navbar link text decoration | navbar link background color hover | menu hover background color | menu thickness | menu color | menu active background color | dropdown background color
   ```

   Use units like ```px, rem, em, or %``` for measurements.

   pass ```null``` if you want default style for some specific argument. But if you want completely default style then do not pass any argument or pass the variable directly for a specific value for example hyperlink($font-size: 20px);. View the list of variables for navbar [here](https://github.com/ganeshbistakaji/EasySCSS/wiki/NAVBAR#navbar-variables)

   Example for navbar:

   ```scss
   .nav {
       @include navbar();
   }
   ```
   You can customize these values based on your design requirements.




Navbar has different variables than compared to other mixins:

## Navbar Variables
```scss
   $nav_width // It is for the width of the navbar
   $nav_height // It is for the height of the navbar
   $bg-color // It is for the background color of the navbar

   $logo-font-size // It is for the font size of the logo of the navbar
   $logo-font-weight // It is for the FONT WEIGHT of the logo of the navbar
   $logo-color // It is for the color of the logo of the logo of the navbar
   $logo-pd-hori // It is for the padding left and right of the logo of the navbar
   $logo-pd-vert // It is for the padding top and bottom of the logo of the navbar

   $item-font-size // It is for the font size for the navbar buttons
   $item-font-weight // It is for the font weight for the navbar buttons
   $item-color // It is for the color for the navbar buttons
   $item-pd-hori // It is for the padding left and right for the navbar buttons
   $item-pd-vert // It is for the padding top and bottom for the navbar buttons
   $item-text-decor // It is for the text decoration for the navbar buttons
   $item-hover-bg // It is for the background color on hover for the navbar buttons

   $rp-menu-hover-bg // It is for the background color of the hamburger menu
   $rp-menu-thickness // It is for the thickness for the hamburger menu
   $rp-menu-color // It is for the color of the hamburger menu
   $rp-menu-active-bg // It is for the background color for the hamburger menu when it's active

   $rp-dropdown-bg // It is for the background color of the dropdown list of navbar links