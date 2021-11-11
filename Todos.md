This page lists my tasks. Each tasks when finished will be checked with a date when it was finished. This page is primarily for the developer and anyone tuning in my progress.


### Initial Setup

- [x] Setup the webpack config file.

- [x] Finished a rails server with initial starter code.

- [x] Make a react starter App component.

- [x] Synchronize the Scripts, Styles, Themes folder with React and the webpack config file.

- [x] Create a rails application: rails new TeaTime -G --database=postgresql --skip-turbolinks

- [X] Ensure the gems included are 'pry-rails', 'binding_of_caller', 'better_errors', 'annotate'

- [X] Move the package.json and webpackconfig file to the rails app.

- [X] make a static_pages folder and create the root.html.erb

- [X] create a static_pages_controller.rb to render the root view.

- [X] The root.html.erb will only have one html tag: <div id="root">React Broken</div>

- [X] Delete the index.html from the react app.
- [X] when the bundle is created, make the output on webpack config to: app > assets > javascripts > bundle.js
- [X] Webpack.config:
```output: {
	path: path.resolve(__dirname, 'app', 'assets', 'javascripts'),
	filename: './bundle.js'
}```

- [X] Create an api folder
- [X] Create an example api controller
- [X] Routes should be in the following format:
```
namespace :api, defaults: {format: :json} do
	resources :teas, only: [:index, :create] # since we are nesting under api... all of them will have the path /api/...
end
```

- [X] Add Jquery to the rails app: app > assets > javascripts > application.js
```
# Don't remove these lines with //= and require jquery must be above rails-ujs
//= require jquery
//= require rails-ujs
....
```

- [X] Test


### Frontend Goals

- [x] To be determined...

### Server Goals

- [x] To be determined...
