# EX 07 - Smiley Drawing using HTML5 Canvas
## Date: 08/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
//smiley.html

<!DOCTYPE html>
<html>
<head>
    <title>Smiley</title>
    <style>
        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;     
            justify-content: center; 
            background-color:green;
            font-family: Arial, sans-serif;
        }
        h1,h2 {
            color: #1a3c6e;
            margin-bottom: 20px;
        }
    </style>
</head>
<body>
    <h1>PUKAZH GNANA VAENDHAR J (26019545)</h1>
</body>
<canvas id="myCanvas" width="300" height="300" style="border: 1px solid cyan;"></canvas>
<script>
    let canvas=document.getElementById("myCanvas");
    let ctx=canvas.getContext("2d");

    ctx.beginPath();
    ctx.arc(150,150,100,0,2*Math.PI);
    ctx.fillStyle="yellow";
    ctx.fill();

    ctx.beginPath();
    ctx.arc(115,120,10,0,2*Math.PI);
    ctx.fillStyle=("black");
    ctx.fill();

    ctx.beginPath();
    ctx.arc(185,120,10,0,2*Math.PI);
    ctx.fillStyle=("black");
    ctx.fill();

    ctx.beginPath();
    ctx.arc(150,150,50,0,Math.PI);
    ctx.strokeStyle=("black");
    ctx.lineWidth="5";
    ctx.stroke();

    ctx.beginPath();
    ctx.arc(150,150,100,0,2*Math.PI);
    ctx.strokeStyle=("black");
    ctx.lineWidth="2";
    ctx.stroke();
</script>
</html>
```
## OUTPUT

<img width="1920" height="1080" alt="Screenshot (74)" src="https://github.com/user-attachments/assets/4c928e48-2c7c-4e1c-b810-16cae87c2fc1" />

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
