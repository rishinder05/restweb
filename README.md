# Ex.05 Complex Problem: Restaurant Website
## Date:30.11.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
Home.html

<html>
    <head>
        <title>EXP - 5</title>
        <link href="home.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="Home.html">HOME</a>
            </div>
            <div class="head-child2">
                <a href="Menu.html">MENU</a>
            </div>
             <div class="head-child3">
                <a href="Admin.html">ADMIN</a>
            </div>
             <div class="head-child4">
                <a href="Contact.html">CONTACT</a>
            </div>
        </div>
        <br>
        <h1 class="font">Crumb & Get It</h1>
        <h2><i>Crispy,hot and worth every bite.</i></h2>
        <br>
        <h3><i>"Where every bite brings the ultimate golden crunch."</i></h3>
        <h3><i>A lively fast-food spot that brings crispy fried chicken, loaded burgers, golden fries, and signature sauces straight from our fryer to your plate.</i></h3>
        <img src="ff.png.jpeg" class="img">
        <footer>
            &copy; U Rishinder (26008317)
        </footer>
    </body>
</html>

home.css

.header
{
    display: flex;
    border: 2px solid red;
    padding: 10px;
    background: linear-gradient(-45deg,purple,pink,orange);
    position: fixed;
    width:100%;
    top:0;
    left:0;
    justify-content: space-evenly;
    border-color: pink;
}
footer
{
    position: fixed;
    bottom: 0%;
    background: grey;
    left:0;
    width: 100%;
    text-align: center;
}
body
{
    background: linear-gradient(-45deg,purple,pink,orange);
}
.card
{
    margin: 20px;
    display: flex;
    flex-direction: column;
    border: 1px solid white;
    background: pink;
    border-radius: 20px;
    padding: 20px;
    align-items: center;
}
.parent-card
{
    display: flex;
}
.font
{
    font-size: 100px;
}
a
{
    text-decoration: none;
}
.img
{
    height: 300px;
    width: 600px;
}

Menu.html

<html>
    <head>
        <title>EXP - 5</title>
        <link href="menu.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="Home.html">HOME</a>
            </div>
            <div class="head-child2">
                <a href="Menu.html">MENU</a>
            </div>
             <div class="head-child3">
                <a href="Admin.html">ADMIN</a>
            </div>
             <div class="head-child4">
                <a href="Contact.html">CONTACT</a>
            </div>
        </div>
        <br>
        <h1 class="font">MENU</h1>
        <div class="parent-card">
        <div class="card">
            <div class="card-child1">
                <img src="pizza.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Pizza</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.200</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="burger.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Burger</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.190</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="fries.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Loaded Fries</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.150</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="chicken.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Fried Chicken</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.450</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="mojito.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Mojito</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.90</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="rose.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Rose Milk</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.50</h3>
            </div>
        </div>
        </div>
        <footer>
            &copy; U Rishinder (26008317)
        </footer>
    </body>
</html>

menu.css

.header
{
    display: flex;
    border: 2px solid red;
    padding: 10px;
    background: linear-gradient(-45deg,purple,pink,orange);
    position: fixed;
    width:100%;
    top:0;
    left:0;
    justify-content: space-evenly;
    border-color: pink;
}
footer
{
    position: fixed;
    bottom: 0%;
    background: grey;
    left:0;
    width: 100%;
    text-align: center;
}
body
{
    background: linear-gradient(-45deg,purple,pink,orange);
}
.card
{
    margin: 20px;
    display: flex;
    flex-direction: column;
    border: 1px solid white;
    background: pink;
    border-radius: 20px;
    padding: 20px;
    align-items: center;
}
.parent-card
{
    display: flex;
}
.font
{
    font-size: 100px;
}
a
{
    text-decoration: none;
}
.img
{
    height: 200px;
    width: 150px;
}

Admin.html

<html>
    <head>
        <title>EXP - 5</title>
        <link href="admin.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="Home.html">HOME</a>
            </div>
            <div class="head-child2">
                <a href="Menu.html">MENU</a>
            </div>
             <div class="head-child3">
                <a href="Admin.html">ADMIN</a>
            </div>
             <div class="head-child4">
                <a href="Contact.html">CONTACT</a>
            </div>
        </div>
        <br>
        <h1 class="font">ADMINISTRATION TEAM</h1>
        <div class="parent-card">
        <div class="card">
            <div class="card-child1">
                <img src="rishi.jpeg" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>U Rishinder</h3>
            </div>
            <div class="card-child3">
                <h3>CEO</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="eren.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Eren Yeager</h3>
            </div>
            <div class="card-child3">
                <h3>Marketing Manager</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="mikey.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Manjiro Sano</h3>
            </div>
            <div class="card-child3">
                <h3>Operation Manager</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="south.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>South Terano</h3>
            </div>
            <div class="card-child3">
                <h3>HR Manager</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="waka.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Wakasa</h3>
            </div>
            <div class="card-child3">
                <h3>Executive Chef</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="zoro.png" height="200" width="150">
            </div>
            <div class="card-child2">
                <h3>Roronoa Zoro</h3>
            </div>
            <div class="card-child3">
                <h3>Customer Service Manager</h3>
            </div>
        </div>
        </div>
        <footer>
            &copy; U Rishinder (26008317)
        </footer>
    </body>
</html>

admin.css

.header
{
    display: flex;
    border: 2px solid red;
    padding: 10px;
    background: linear-gradient(-45deg,purple,pink,orange);
    position: fixed;
    width:100%;
    top:0;
    left:0;
    justify-content: space-evenly;
    border-color: pink;
}
footer
{
    position: fixed;
    bottom: 0%;
    background: grey;
    left:0;
    width: 100%;
    text-align: center;
}
body
{
    background: linear-gradient(-45deg,purple,pink,orange);
}
.card
{
    margin: 20px;
    display: flex;
    flex-direction: column;
    border: 1px solid white;
    background: pink;
    border-radius: 20px;
    padding: 20px;
    align-items: center;
}
.parent-card
{
    display: flex;
}
.font
{
    font-size: 100px;
}
a
{
    text-decoration: none;
}
.img
{
    height: 200px;
    width: 150px;
}

Contact.html

<html>
    <head>
        <title>EXP - 5</title>
        <link href="contact.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="Home.html">HOME</a>
            </div>
            <div class="head-child2">
                <a href="Menu.html">MENU</a>
            </div>
             <div class="head-child3">
                <a href="Admin.html">ADMIN</a>
            </div>
             <div class="head-child4">
                <a href="Contact.html">CONTACT</a>
            </div>
        </div>
        <br>
        <h1 class="font">CONTACT</h1>
        <h2 class="font1">Visit Us at</h2>
        <h4><i>118 Wardour Street, </i></h4>
        <h4><i>Soho, London W1F 0TU,</i></h4>
        <h4><i>United Kingdom</i></h4>
        <h2 class="font1">Phone:</h2>
        <h4>+44 20 7946 0821</h4>
        <h2 class="font1">Email:</h2>
        <h4>hello@crumbandgetit.com</h4>
        <footer>
            &copy; U Rishinder (26008317)
        </footer>
    </body>
</html>

contact.css

.header
{
    display: flex;
    border: 2px solid red;
    padding: 10px;
    background: linear-gradient(-45deg,purple,pink,orange);
    position: fixed;
    width:100%;
    top:0;
    left:0;
    justify-content: space-evenly;
    border-color: pink;
}
footer
{
    position: fixed;
    bottom: 0%;
    background: grey;
    left:0;
    width: 100%;
    text-align: center;
}
body
{
    background: linear-gradient(-45deg,purple,pink,orange);
}
.card
{
    margin: 20px;
    display: flex;
    flex-direction: column;
    border: 1px solid white;
    background: pink;
    border-radius: 20px;
    padding: 20px;
    align-items: center;
}
.parent-card
{
    display: flex;
}
.font
{
    font-size: 100px;
}
a
{
    text-decoration: none;
}
.font1
{
    font-size: 50px;
}


```

## OUTPUT:

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
