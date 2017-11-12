Sm4sh Calculator now allows alternative themes to change styling of the elements in the webpage, this page will describe how you can create a new theme for the Calculator

This page is like a tutorial on how to create a new theme

### Fork/Make a local copy of the Calculator
If you want to make a new theme you need to make a local copy in order to make the CSS files and start testing stuff, also you need a web server application like XAMPP to run the calculator correctly due to the use of Angular

### Read the default theme CSS files
The default theme uses 4 CSS files which is the main style and 3 alternative CSS for different screen sizes (defined in the media attribute), use the main stylesheet (style.css) as your primary reference when making your theme

### themes.json
themes.json is the file that contains the list of themes, this file will be needed to add your theme and specify the links the links to your CSS files, it requires the next values

* name : Name of the theme
* main : Main CSS file path (from the home directory, must start with 'css/' )
* visualSettings : Visualizer and DI stick colors

Optional values

* style(2-4) : Additional CSS files, if not defined it will use the one in the default theme
* media(2-4) : The media attribute value of the link tag, if not defined it will use the one in the default theme

Using the style and media values are optional and allows you to create alternative styles for different screen sizes that you can define

### Create your CSS and add theme to themes.json
Even if this is a tutorial I don't need to explain how to make/edit a CSS file, you can go to Youtube for that part :^)

When finished put your CSS files in a folder in the css directory named as your theme and add a new element in the JSON file that includes the name of your theme, the main CSS file path and if you made additional stylesheets for different screensizes you can set them using the style(2-4) and media(2-4) values

### Create a pull request or send me the files
If you have a Github account you can easily create a pull request for me to check your files and merge it

Be aware that your pull request will be denied if:

* You edited anything else, including the current CSS files
* You deleted another person's themes or the default ones
* You didn't put your CSS files in a folder inside the css directory
* If you downloaded or forked a previous version and didn't updated when making the pull request

If you don't have a Github account or you don't want to make a pull request you can share me your CSS files and the themes.json file somewhere like Google Drive and DM me on [Twitter](https://twitter.com/Ruben_dal) the link