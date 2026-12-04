# Ex08 CAMU Schedule using Bootstrap
## Date:4-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
<head>
<title>Time Table</title>
</head>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>

<body>

<h2>TIME TABLE - KARTHIKEYAN J (26009634) </h2>

<table  class=table border="1">
<tr class="bg-primary">
  
  <th>Time</th><th>Mon</th><th>Tue</th><th>Wed</th><th>Thu</th><th>Fri</th><th>Sat</th>
</tr>
<tr class="bg-warning">
  <td>8:00-9:30 </td>
  <td>PY</td><td>PY</td><td>PY</td><td>FREE</td><td>MATHS</td><td>MATHS</td>
</tr>
<tr class="bg-danger">
  <td>9:45-11:15</td>
  <td>MATHS</td><td>WEB</td><td>FREE</td><td>SNM</td><td>WEB</td><td>DE</td>
</tr>
<tr class="bg-success">
  <td>Lunch</td>
  <td colspan="6">LUNCH</td>
</tr>
<tr class="bg-danger">
  <td>1:15-2:45</td>
  <td>WEB</td><td>DE</td><td>FREE</td><td>JAP</td><td>JAP</td><td>SNM</td>
</tr>
<tr class="bg-warning">
  <td>3:00-4:30</td>
  <td>EDM</td><td>EDM</td><td>CDS</td><td>FREE</td><td>FREE</td><td>FREE</td>
</tr>
</table>

<br>

<table border="1">

<tr class="bg-success"><th>Code</th><th>Subject</th></tr>
<tr><td>4M5-1</td><td>Python Programming Basics (PY)</td></tr>
<tr><td>5W1-1</td><td>Maths for AI (MATHS)</td></tr>
<tr><td>2U1-1</td><td>Fundamentals of Web Application Development (WEB)</td></tr>
<tr><td>4Y3-1</td><td>Digital Electronics (DE)</td></tr>
<tr><td>4F3-1</td><td>Engineering Design &amp; Modelling (EDM)</td></tr>
<tr><td>2U5-1</td><td>Career Development Skills (CDS)</td></tr>
<tr><td>5V3-1</td><td>Japanese NS Basic (JAP)</td></tr>
<tr><td>2C1-2</td><td>Statistics &amp; Numerical (SNM)</td></tr>
</table>

</body>
</html>

```
## OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/46c83623-1254-46c3-88c5-2b439a4cbae2" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
