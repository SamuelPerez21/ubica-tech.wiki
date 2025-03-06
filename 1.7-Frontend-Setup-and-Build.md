## Steps

### Change to the Frontend Directory  
```bash
cd front-end/
```
This command navigates to the frontend project folder. It prepares you for Node.js and Vue.js setup.

### Install NVM (Node Version Manager)  
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
source ~/.bashrc
```
These commands install NVM and reload the shell configuration. They facilitate managing multiple Node.js versions.

### Install and Use Node.js Version 14  
```bash
nvm install 14
nvm use 14
nvm use --delete-prefix v14.21.3
```
These commands install Node.js version 14 and configure the session to use it. They ensure compatibility with project dependencies.

### Update package.json for Vue Material  
Open the file:
```bash
code package.json
```
Modify the dependency to:  
```
"vue-material": "1.0.0-beta-16"
```
This change updates the Vue Material version as required. It ensures the frontend uses the correct UI library version.

### Install Node-Sass and Dependencies  
```bash
npm install --save-dev node-sass@4.14.1
npm install --ignore-scripts
```
These commands install the specified Node-Sass version and other dependencies while ignoring unwanted scripts. They prepare the frontend build environment.

### Adjust the Map Container Style  
Edit the CSS file:
```bash
code front-end/src/components/map/style.css
```
Set the map container style as:
```css
#map {
  margin: auto;
  width: 100%;
  height: 80vh;
  color: #000000;
}
```
This change adjusts the height of the map container for proper display. It optimizes the visual presentation of the map component.

### Preview Frontend Changes  
```bash
npm run dev
```
This command starts the development server for a live preview. It allows you to verify frontend modifications before building.

### Build the Frontend  
```bash
npm run build
```
This command compiles and bundles the frontend for production. It produces a distributable set of static files.

### Deploy Frontend to Tomcat Webapps  
```bash
cp -r /home/marifervl/Desktop/ProjectLab/ubica-tech/front-end/dist/* /home/marifervl/Desktop/ProjectLab/ubica-tech/src/main/webapp/
```
This command copies the built frontend files into the web application directory. It integrates the frontend with the backend deployment.

### Update the HTML for Correct Paths and API Key  
Open the index file:
```bash
code /home/marifervl/Desktop/ProjectLab/ubica-tech/src/main/webapp/index.html
```
Make the following changes:  
- Wrap attribute values in quotes.  
- Change favicon path to `./static/favicon.ico`.  
- Update the Google Maps API key in the `<script>` tag.  

An example of the corrected HTML:
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="//fonts.googleapis.com/css?family=Roboto:400,500,700,400italic|Material+Icons">
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>UbicaTech</title>
  <link rel="shortcut icon" type="image/ico" href="./static/favicon.ico">
  <script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyBJI0Ljfx1w9o6JAmBkKN_k1Nde7J190mg&libraries=places"></script>
  <link href="./static/css/app.69062e9c6393b2f8c6ce9fe2f636b9e8.css" rel="stylesheet">
</head>
<body>
  <div id="app"></div>
  <script type="text/javascript" src="./static/js/manifest.2ae2e69a05c33dfc65f8.js"></script>
  <script type="text/javascript" src="./static/js/vendor.b6673a1c1b6508405101.js"></script>
  <script type="text/javascript" src="./static/js/app.505d098752f4bd486df0.js"></script>
</body>
</html>
```
This HTML update ensures that static resources and API keys load correctly. It finalizes the frontend integration with Tomcat.

### Return to the Project Root  
```bash
cd ..
```
This command returns you to the project root directory. It sets the stage for the full project build.
