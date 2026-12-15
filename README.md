# SDC360 Guided Practice 1.4: MVC Application Structure

Patrick Gonzalez | SDC360 Web Application Development

A Node and Express web application organized with the Model-View-Controller (MVC) architecture.

## Folder structure
```
app/
  controllers/   index.server.controller.js   (handles the request, stores session data, renders the view)
  models/        (data layer, used in later assignments)
  routes/        index.server.routes.js       (maps GET / to the controller)
  views/         index.ejs                    (EJS view)
config/
  env/           development.js               (development settings, session secret)
  config.js                                   (loads the settings for NODE_ENV)
  express.js                                  (configures Express middleware, EJS, static files, sessions)
public/img/      mean-logo.png
server.js                                     (entry point, listens on port 3000)
```

## Run it
```
npm install
node server
```
Then open http://localhost:3000. Refreshing the page logs the previous visit's date and time to the console, which shows the session is working.

## Screenshots
1. Initial version, raw response from the controller:

![Hello response](screenshot_1_hello_response.png)

2. Final version with configuration, EJS view, image, and sessions:

![EJS view](screenshot_2_ejs_view_with_image.png)
