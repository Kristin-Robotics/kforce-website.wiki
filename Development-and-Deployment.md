This website is built under [Bolt CMS](http://bolt.cm)

All automation is done through [Gulp](http://gulpjs.com/).

Aside from Bolt, which is fairly new, all of the technologies used in making this website are well understood and have articles-a-many online. Search around to find some more information if they're foreign to you - you may learn something for the future!

Setup
-----

Let's assume you know very little about these technologies. You'll need to have Git installed - [see our tutorial about setting that up](http://kforce.org.nz/resource/github-tutorial-how-to-use-github-when-programming-in-a-team).

What you must do is clone this repository. You can do this in a GUI (like GitHub for Windows or SourceTree), but here's a command line solution.

    git clone https://github.com/kristin-robotics/kforce-website

And everything will be downloaded, ready for you to make your updates. Once you've got this folder all ready to go, run these commands to install the PHP dependencies.

    cd kforce-website #enter the directory
    curl -s http://getcomposer.org/installer | php
    php composer.phar install

Then you need to run the setup for the automated processes. This depends on Gulp and Bower - both of which are managed by [Node.js](http://nodejs.org/) - **install this first if you don't have it**. So if you've never worked with these, you'll first need to install Node.js. Then you'll have to install the global Gulp and Bower modules.

    npm install gulp-cli bower -g

After this, you'll need to install the npm modules in the root directory for deployment. So in your terminal, in the root directory 

    npm install

Then navigate to the theme directory and install required Gulp modules and required dependencies through Bower.

    cd theme/kforce
    npm install
    bower install

Build the theme and then you're good to go

    gulp build
    
You'll have to set up your local webserver to point towards this directory that you've downloaded. If you haven't installed Apache2, this is something that you may need to ask others for help in or just do some searching online. Then you can point towards the directory using [symlinks](http://www.hongkiat.com/blog/symlink-alias-folder/).

The website should now work in your web browser. If you have set the site up under `/kforce`, you can navigate to `http://localhost/kforce` and everything should be there - except there's no content so you will have to set it up.

Theme
-----

The theme is located at theme/kforce and is where you will probably make all of your changes. LESS is the chosen CSS preprocessor, and minification and content hashing is all managed by gulp. In `config.yml` there is some basic configuration (check Bolt docs), `gulpfile.js` has all of the code for the automated build process, and all of your code is put in the `src` directory for deployment in `dist`. 

You can build using `gulp build`, but to watch the filesystem and automatically rebuild on changes, run `gulp watch`. Adding the `--dist` flag will make sure everything is minified, ready for production.

Making changes to everything should be straightforward, as the files are named sensibly and there is comments where I think something may have been confusing. Please check the documentation for the respective technologies/plugins should you be confused. Here are the important facts:

- LESS is the CSS preprocessor
- jQuery is used for the JavaScript (with a few plugins)
- Gulp puts everything together
- Bower is used to manage clientside dependencies

Internals
---------

This is slightly more complex, and relies on the various configuration files and twig templates under `src/templates`. Read up in the [Bolt](http://docs.bolt.cm) docs for some technical, advanced goodness.

Deploying
---------

Most webhosts will use FTP to deploy websites so that is what I have automated using Gulp. Deploying the theme is done entirely through gulp, but for an initial deployment of the whole website the application is zipped up for easy upload.

### Deploying the theme

Firstly, you need to make a `.env` file at the root of your project with the following variable set

    exports FTPHOST=host
    exports FTPUSER=username
    exports FTPPASS=password
    exports FTPDIR=root_directory_of_website

Then, from the root directory you can run `gulp deploy:theme` to deploy the theme alone respectively.

To get notification of uploaded files in the command line, you have to add the `--verbose` flag to the end of your command.

### Deploying the website

Just run `gulp bundle` and then a dist directory will be made with just the files that are needed to run the website (no debug stuff) and a .zip with all of that in it. Upload the .zip using an FTP client, and then use something like cPanel to extract it online - you'll be done in minutes!
