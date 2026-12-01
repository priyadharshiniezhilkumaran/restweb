# Ex.05 Complex Problem: Restaurant Website
## Date:25/11/2026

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
Homeapp.html

<html>
    <head>
        <title>Home</title>
        <style>
            body {
                background-color:lightskyblue;
                font-family: Georgia, serif;
                color: white;
            }
            .nav {
                background-color: white;
                border: 1px solid black;
                padding: 12px 25px;
                float: right;
                margin: 20px;
            }
            .nav a {
                margin: 0 25px;
                font-family: Arial, sans-serif;
                font-size: 13px;
                color: darkblue;
            }
            h1 {
                clear: both;
                color:aqua;
                font-family: Arial, sans-serif;
                font-size: 62px;
                margin-left: 25px;
                margin-bottom: 5px;
            }
            .subtitle {
                font-size: 32px;
                margin-left: 25px;
                margin-top: 0;
                margin-bottom: 20px;
            }
            .quote {
                text-align: center;
                font-style: italic;
                font-size: 16px;
                margin-bottom: 15px;
            }
            .desc {
                text-align: center;
                font-size: 16px;
                margin-bottom: 25px;
            }
            table {
                width: 85%;
                margin: auto;
            }
            td {
                text-align: center;
                padding: 10px;
            }
            td img {
                width: 92%;
                height: 240px;
                border: 1px solid brown;
            }
            .footer {
                background-color: lightcyan;
                color: black;
                text-align: center;
                padding: 5px;
                margin-top: 25px;
                font-size: 13px;
            }
        </style>
    </head>
    <body>

        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1>SPICE GARDEN KITCHEN</h1>
        <p class="subtitle">The authentic taste of India</p>

        <p class="quote">"Where every spice tells a story of tradition and flavor."</p>
        <p class="desc">A family restaurant that brings aromatic biryani,rich curries,tandoori dishes from traditional Indian recipes.</p>

        <table>
            <tr>
                <td><img src="Spice garden kitchen.jpg"></td>
                <td><img src="spice restaurant2.jpg"
        </table>

        <div class="footer">
            priyadharshini(26013770)
        </div>

    </body>
</html>

foodapp.html

<html>
    <head>
        <title>Menu</title>
        <style>
            body {
                background-color:lightpink;
                font-family: Georgia, serif;
            }
            .nav {
                background-color: white;
                border: 1px solid black;
                padding: 12px 25px;
                float: right;
                margin: 20px;
            }
            .nav a {
                margin: 0 25px;
                font-family: Arial, sans-serif;
                font-size: 13px;
                color: darkblue;
            }
            h1 {
                clear: both;
                color: skyblue;
                font-family: Arial, sans-serif;
                font-size: 55px;
                margin-left: 20px;
                margin-bottom: 20px;
            }
            table {
                width: 98%;
                margin: auto;
                border-spacing: 12px;
            }
            td {
                background-color: lightyellow;
                border-radius: 10px;
                text-align: center;
                padding: 12px;
                width: 12.5%;
            }
            td img {
                width: 100%;
                height: 150px;
                border-radius: 8px;
            }
            .footer {
                background-color: lightwhite;
                text-align: center;
                padding: 5px;
                margin-top: 30px;
                font-size: 13px;
            }
        </style>
    </head>
    <body>

        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1>MENU</h1>

        <table>
            <tr>
                <td>
                    <img src="dosa.jpg">
                    <h3> Masala Dosa</h3>
                    <p>Rs. 90</p>
                </td>
                <td>
                    <img src="idly.jpg">
                    <h3>Idly</h3>
                    <p>Rs. 60</p>
                </td>
                <td>
                    <img src="Biryani.jpg">
                    <h3>Chicken Biryani</h3>
                    <p>Rs. 220</p>
                </td>
                <td>
                    <img src="Chicken fried rice.jpg">
                    <h3>Chicken Fried Rice</h3>
                    <p>Rs. 180</p>
                </td>
                <td>
                    <img src="chicken65.jpg">
                    <h3>Chicken 65</h3>
                    <p>Rs. 240</p>
                </td>
                <td>
                    <img src="Mango Lassi.jpg">
                    <h3>Mango Lassi</h3>
                    <p>Rs. 100</p>
                </td>
                <td>
                    <img src="Falooda.jpg">
                    <h3>Falooda</h3>
                    <p>Rs. 150</p>
                </td>
                <td>
                    <img src="Gulab Jamun.jpg">
                    <h3>Gulab Jamun</h3>
                    <p>Rs. 80</p>
                </td>
            </tr>
        </table>

        <div class="footer">
            priyadharshini(26013770)
        </div>

    </body>
</html>

Adminapp.html

<html>
    <head>
        <title>Admin</title>
        <style>
            body {
                background-color:lightsalmon;
                font-family: Georgia, serif;
            }
            .nav {
                background-color: white;
                border: 1px solid black;
                padding: 12px 25px;
                float: right;
                margin: 20px;
            }
            .nav a {
                margin: 0 25px;
                font-family: Arial, sans-serif;
                font-size: 13px;
                color: darkblue;
            }
            h1 {
                clear: both;
                color: beige;
                font-family: Arial, sans-serif;
                font-size: 55px;
                margin-left: 20px;
                margin-bottom: 20px;
            }
            table {
                width: 98%;
                margin: auto;
                border-spacing: 12px;
            }
            td {
                background-color: lavenderblush;
                border-radius: 10px;
                text-align: center;
                padding: 15px 10px;
                width: 16.6%;
            }
            td img {
                width: 165px;
                height: 165px;
                border-radius: 50%;
            }
            .footer {
                background-color: mediumslateblue;
                text-align: center;
                padding: 5px;
                margin-top: 30px;
                font-size: 13px;
            }
        </style>
    </head>
    <body>

        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1>ADMINISTRATION TEAM</h1>

        <table>
            <tr>
                <td>
                    <img src="WhatsApp Image 2026-11-30 at 10.45.03 PM.jpeg">
                    <h3>priyadharshini</h3>
                    <p>CEO</p>
                </td>
                <td>
                    <img src="naslen.jpg">
                    <h3>Naslen</h3>
                    <p>Marketing Manager</p>
                </td>
                <td>
                    <img src="saiabayankar.jpg">
                    <h3>saiabayankar</h3>
                    <p>Operations Manager</p>
                </td>
                <td>
                    <img src="pradeep R.jpg">
                    <h3>Pradeep Raganathan</h3>
                    <p>HR Manager</p>
                </td>
                <td>
                    <img src="kholi.jpg">
                    <h3>Kholi</h3>
                    <p>Executive Chef</p>
                </td>
                <td>
                    <img src="monii.jpg">
                    <h3>Monisha</h3>
                    <p>Customer Service Manager</p>
                </td>
            </tr>
        </table>

        <div class="footer">
            priyadharshini(26013770)
        </div>

    </body>
</html>

Contactapp.html

<html>
    <head>
        <title>Contact</title>
        <style>
            body {
                background:lightseagreen;
                font-family: Georgia, serif;
                color:white;
            }
            .nav {
                background-color: white;
                border: 1px solid black;
                padding: 12px 25px;
                float: right;
                margin: 20px;
            }
            .nav a {
                margin: 0 25px;
                font-family: Arial, sans-serif;
                font-size: 13px;
                color: darkblue;
            }
            h1 {
                clear: both;
                color: skyblue;
                font-family: Arial, sans-serif;
                font-size: 55px;
                margin-left: 25px;
                margin-bottom: 30px;
            }
            .info {
                margin-left: 45px;
            }
            .info h2 {
                font-size: 22px;
                margin-bottom: 10px;
            }
            .info p {
                font-size: 14px;
                line-height: 1.5;
                margin-bottom: 30px;
            }
            .footer {
                background-color: lightgray;
                color: black;
                text-align: center;
                padding: 5px;
                margin-top: 80px;
                font-size: 13px;
            }
        </style>
    </head>
    <body>

        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1>CONTACT</h1>

        <div class="info">
            <h2>Visit us at:</h2>
            <p>
                Spice Garden Restaurant<br>
                45, Anna Salai,<br>
                Cheenai, Tamil Nadu<br>
                India            </p>

            <h2>Phone:</h2>
            <p> 9894215563</p>

            <h2>Email ID:</h2>
            <p>spicegarden678@gmail.com</p>
        </div>

        <div class="footer">
            Priyadharshini(26013770)
        </div>

    </body>
</html>

```


## OUTPUT:
![alt text](<Screenshot (42).png>)
![alt text](<Screenshot (39).png>)
![alt text](<Screenshot (38).png>)
![alt text](<Screenshot (41).png>)
![alt text](<Screenshot (40).png>)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
