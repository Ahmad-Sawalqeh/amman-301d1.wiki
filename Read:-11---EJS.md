# Using EJS as a Template Engine in your Express App

> What is EJS?

EJS simply stands for Embedded Javascript. It is a simple templating language/engine that lets its user generate HTML with plain javascript. It offers an easier way to interpolate (concatenate) strings effectively.

> Getting Started

To get started using ejs in your express app, first thing to do is to install with npm into your project folder.<br>
`npm install ejs`<br>
Next, Express uses jade as its default template engine ,so we would have to tell it to use ejs instead with the following line to your app.js file in the root folder of your project :<br>
`app.set("view engine","ejs");`<br>
Now we’re all set and can start using ejs in our project. One thing to note is that all files in which ejs syntax are used in must be saved with a .ejs extension and located in the views folder in the root directory of the project.<br>
i.e
```
app.js
package.json
package-log.json
views
    |_ home.ejs
       linda.ejs
```

You may wonder does the directory name for ejs files really have to be named views?? Well by default express is configured to look for template files to render in any directory called views. If you’re not comfortable with this , you can always change that by including the following line in your app.js file.<br>
`app.set("views","./yourcustomname");`<br>

Express also lets us include partials. Imagine setting up a site in which all/some of the pages have the same nav and footer. Having to rewrite those for each of the pages would be a pain in the ass. With express , all you have to do is to create a sub-directory named partials or whatever name you prefer inside your views directory and put all your modular/shared files there.<br>
i.e
```
views
  home.ejs
  linda.ejs 
  |_
    Partials
           |_
              header.ejs
              footer.ejs
```
To include in files, simply do
```
                      home.ejs
<%include partials/header%>
  .....other stuff....
<%include partials/footer%>
```

### Understanding The Syntax — The Tags

While using express, there are 4 major tags that you will need to understand;
1- `<% %>`: This is used to embed javascript codes that do return outputs e.g control flow, conditionals, variable declaration, include statements e.t.c
```
<%for(let i = 0; i < 2; i++) {%>
  <p> 
    Row Row Row your boat.
    gently down the stream,
    Merrily ...... ......
  <p>
<%}%>
```

2. `<%= %>`: Used to embed code that is supposed to return and output the result of an expression/computation to the view(page) at run-time. e.g
```
<%for(let i = 0; i < 20; i++) {%>
   <ul>
     <li> <%= i * 5  %></li>
  </ul>
<%}%>
```
This will output the value of i * 5 for each instance of i into an `<li>` at run-time.<br>

3. `<%- %>` : This takes a string and outputs it’s unescaped value to the view.<br>
4. `<%# %>`: Used to include comments in files.