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
   $nav_width // IT IS FOR THE WIDTH OF THE NAVBAR
   $nav_height // IT IS FOR THE HEIGHT OF THE NAVBAR
   $bg-color // IT IS FOR THE BACKGROUND COLOR OF THE NAVBAR

   $logo-font-size // IT IS FOR THE FONT SIZE OF THE LOGO OF THE NAVBAR
   $logo-font-weight // IT IS FOR THE FONT WEIGHT OF THE LOGO OF THE NAVBAR
   $logo-color // IT IS FOR THE COLOR OF THE LOGO OF THE NAVBAR
   $logo-pd-hori // IT IS FOR THE PADDING LEFT AND RIGHT OF THE LOGO OF THE NAVBAR
   $logo-pd-vert // IT IS FOR THE PADDING TOP AND BOTTOM OF THE LOGO OF THE NAVBAR

   $item-font-size // IT IS FOR THE FONT SIZE FOR THE NAVBAR BUTTONS
   $item-font-weight // IT IS FOR THE FONT WEIGHT FOR THE NAVBAR BUTTONS
   $item-color // IT IS FOR THE COLOR FOR THE NAVBAR BUTTONS
   $item-pd-hori // IT IS FOR THE PADDING LEFT AND RIGHT FOR THE NAVBAR BUTTONS
   $item-pd-vert // IT IS FOR THE PADDING TOP AND BOTTOM FOR THE NAVBAR BUTTONS
   $item-text-decor // IT IS FOR THE TEXT DECORATION FOR THE NAVBAR BUTTONS
   $item-hover-bg // IT IS FOR THE BACKGROUND COLOR ON HOVER FOR THE NAVBAR BUTTONS

   $rp-menu-hover-bg // IT IS FOR THE BACKGROUND COLOR FOR THE HAMBURGER MENU
   $rp-menu-thickness // IT IS FOR THE THICKNESS OF THE HAMBURGER MENU
   $rp-menu-color // IT IS FOR THE COLOR OF THE HAMBURGER MENU
   $rp-menu-active-bg // IT IS FOR THE BACKGROUND COLOR FOR THE HAMBURGER MENU WHEN ITS ACTIVE

   $rp-dropdown-bg // IT IS FOR THE BACKGROUND COLOR OF THE DROPDOWN LIST OF NAVBAR LINKS