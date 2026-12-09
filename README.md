# Ex.06 Book Front Cover Page Design
## Date: 09-12-2026
## ref no: 26019087
## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
<!DOCTYPE html>
<html>
<head>
    <title>Book Front Cover Page</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background: #e8e8e8;
            font-family: Georgia, serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .cover {
            width: 350px;
            height: 500px;
            background: linear-gradient(135deg, #14213d, #0077b6);
            color: white;
            text-align: center;
            padding: 30px;
            box-sizing: border-box;
            border: 8px solid #fca311;
            box-shadow: 0 8px 20px rgba(0,0,0,0.3);
        }

        h1 {
            font-size: 32px;
            margin-top: 45px;
            color: #ffd166;
        }

        .image {
            font-size: 85px;
            margin: 25px;
        }

        h2 {
            font-size: 20px;
            letter-spacing: 3px;
        }

        p {
            font-size: 16px;
            margin-top: 35px;
        }

        .author {
            font-weight: bold;
            color: #ffd166;
            margin-top: 40px;
        }
    </style>
</head>

<body>

    <div class="cover">
        <h1>THE WORLD<br>OF KNOWLEDGE</h1>

        <div class="image">📖</div>

        <h2>LEARN • DREAM • ACHIEVE</h2>

        <p>A Journey Through<br>Knowledge and Wisdom</p>

        <div class="author">
            BY ASHRAYA
        </div>
    </div>

</body>
</html>
```
## OUTPUT:
![alt text](<Screenshot 2026-12-09 111829.png>)



## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
