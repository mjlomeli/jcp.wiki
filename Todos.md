This page lists my tasks. Each tasks when finished will be checked with a date when it was finished. This page is primarily for the developer and anyone tuning into my progress.


### Initial Setup

- [ ] Setup the webpack config file.

- [ ] Finished a rails server with initial starter code.

- [ ] Make a react starter App component.

- [ ] Synchronize the Scripts, Styles, Themes folder with React and the webpack config file.

- [ ] Create a rails application: ```rails new TeaTime -G --database=postgresql --skip-turbolinks```

- [ ] Ensure the gems included are 'pry-rails', 'binding_of_caller', 'better_errors', 'annotate'.

- [ ] Move the package.json and webpackconfig file to the rails app.

- [ ] make a static_pages folder and create the root.html.erb

- [ ] create a static_pages_controller.rb to render the root view.

- [ ] The root.html.erb will only have one html tag: ```<div id="root">React Broken</div>```

- [ ] Delete the index.html from the react app.
- [ ] when the bundle is created, make the output on webpack config to: app > assets > javascripts > bundle.js
- [ ] Webpack.config:
```javascript
output: {
	path: path.resolve(__dirname, 'app', 'assets', 'javascripts'),
	filename: './bundle.js'
}
```

- [ ] Create an api folder
- [ ] Create an example api controller
- [ ] Routes should be in the following format:
```
namespace :api, defaults: {format: :json} do
	resources :teas, only: [:index, :create] # since we are nesting under api... all of them will have the path /api/...
end
```

- [ ] Add Jquery to the rails app: app > assets > javascripts > application.js
```
# Don't remove these lines with //= and require jquery must be above rails-ujs
//= require jquery
//= require rails-ujs
....
```

- [ ] Test


### Frontend Goals

- [ ] To be determined...

### Server Goals

- [ ] To be determined...
