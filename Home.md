Instructions

**If you dont have node server please open "view/index.html" directly. 
(I have hosted json file on aws server - [http://ec2-35-164-39-54.us-west-2.compute.amazonaws.com/](http://ec2-35-164-39-54.us-west-2.compute.amazonaws.com/))**


If you can install node server please below instructions:

**1.** Install NodeJS Server

**2.** Run Node Application ("node app.js on command line")

**3.** Open "view/js/ang_controller" and replace commented urls with existing urls.



This application is based on Angular and JSON. I have used "Mobile First" Approach for Styles.

All products will load to home page and product page using json object (view/js/products.json)

Due to Cross Domain Issues on Angular i have added NodeJS Application with NodeJS server for retrieve data from json files locally. Please install NodeJS Server and run app.js. ("**node app.js**")

Angular Functionalities used

**Home Page**
* Retrieve all product data from json file and display on home page.
* View All images, titles and comment count dynalically from json file.

**Product Detail Page**
* User can navigate to Product page by clicking product title. Product page will load data dynamically by checking url parameters from angular controller and view only selected product details with comments.
* slider will work only if selected product has multiple images (Please check 1st product from home page list), For other Products, it will view only product image thumbnail.

**Product Search Page**
* Trends label data will retrieve from trends.json file (view/js/trends.json).
* Range Slider is working for touch events.

Note: Did n't added lazy load functionality since data is loading from json file. this can be implement for huge set of data.

If you need any clarification, Please contact me: heshankithuldora@gmail.com
