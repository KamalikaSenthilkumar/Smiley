# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 02/12/2026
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
smiley.html
```

<html>
<head>
    <title>Smiley</title>
    <style>
        canvas{
            border: 1px solid black;
            margin: 100;
            margin-left: 500;
        }
    </style>
</head>
<body>  
    <canvas id="draw" height="500" width="500"></canvas>
    <script>
        var c= document.getElementById('draw');
        var ctx=c.getContext('2d');
        ctx.beginPath();
        ctx.arc(250,250,100,0,2*Math.PI);
        ctx.fillStyle="yellow";
        ctx.fill();
        
        ctx.beginPath();
        ctx.arc(210,220,15,0,2*Math.PI);
        ctx.fillStyle="white";
        ctx.fill();
        
        ctx.beginPath();
        ctx.arc(285,220,15,0,2*Math.PI);
        ctx.fillStyle="white";
        ctx.fill();
        
        ctx.beginPath();
        ctx.arc(250,274,20,0,Math.PI);
        ctx.fillStyle="red";
        ctx.fill();
        
        ctx.beginPath();
        ctx.arc(285,220,7,0,2*Math.PI);
        ctx.fillStyle="black";
        ctx.fill();
        
        ctx.beginPath();
        ctx.arc(210,220,7,0,2*Math.PI);
        ctx.fillStyle="black";
        ctx.fill();

        ctx.font= "30px ariel";
        ctx.fillStyle="violet";
        ctx.fillText("Kamalika 26011027",140,430);
        </script>
</body>
</html>

```

## OUTPUT
web:
![alt text](<Screenshot (73).png>)

server:
![alt text](<Screenshot (74).png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
