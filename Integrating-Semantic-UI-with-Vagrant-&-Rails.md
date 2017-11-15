While looking at solutions for Semantic UI and Rails you may have come across these two gems: [semantic-ui-sass](https://github.com/doabit/semantic-ui-sass) and [less-rails-semantic-ui](https://github.com/Semantic-Org/Semantic-UI-Rails-LESS)  
The first gem is a quick solution for getting Semantic UI up and running, but it is not customizable and only includes the default theme. The other is fully customizable, but is very slow and takes a few minutes to load the page every time you make changes to the source.
### Install NodeJS
In your Ubuntu Vagrantbox:
```sh
curl --silent --location https://deb.nodesource.com/setup_6.x | sudo bash -  
sudo apt-get install --yes nodejs
```
### Install Gulp
Semantic UI uses Gulp to compile source code into CSS and JS files
```sh
sudo npm install -g gulp
```
### Install Semantic UI
In your project folder:
```sh
sudo npm install semantic-ui --save --no-bin-links
(cd semantic/ && gulp build)
```
Add Semantic UI generated folders to your .gitignore
```
semantic/dist/components
semantic/dist/themes
semantic/src/*
!semantic/src/site
!semantic/src/theme.config
semantic/tasks
```
In your config/application.rb:
```rb
class Application < Rails::Application
  ...

  # Add the semantic/dist folder to the Rails asset pipeline
  config.assets.paths << Rails.root.join("semantic", "dist")
end
```
In your app/assets/javascripts/application.js:
```js
//= require rails-ujs
//= require turbolinks
//= require jquery
//= require semantic.min
//= require_tree .
```
In your app/assets/stylesheets/application.css:
```css
/*
 *= require semantic.min
 *= require_tree .
 *= require_self
 */
```
Now, whenever you make changes to your Semantic UI theme in src/theme.config or src/site, you will have to run `(cd semantic/ && gulp build)` to recompile your asset files.