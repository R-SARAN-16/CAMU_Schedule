# Ex08 CAMU Schedule using Bootstrap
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
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <span class="navbar-brand mb-0 h1">CAMU Schedule</span>
        </div>
    </nav>

    <div class="container my-5">

        <h2 class="text-center mb-4">Class Timetable</h2>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover text-center align-middle">

                <thead class="table-primary">
                    <tr>
                        <th>Day</th>
                        <th>8:00 - 9:30</th>
                        <th>9:45 - 11:15</th>
                        <th>1:15 - 2:45</th>
                        <th>3:00 - 4:30</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Web App</td>
                        <td>Mathematics</td>
                        <td>—</td>
                        <td>Digital Electronics</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>—</td>
                        <td>Python</td>
                        <td>Basic Electrical & Electronics</td>
                        <td>Web App</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>—</td>
                        <td>—</td>
                        <td>—</td>
                        <td>Career Development</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Web App</td>
                        <td>Python</td>
                        <td>English</td>
                        <td>—</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>Mathematics</td>
                        <td>Python</td>
                        <td>—</td>
                        <td>Digital Electronics</td>
                    </tr>

                    <tr>
                        <th>Saturday</th>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td>—</td>
                        <td>—</td>
                    </tr>
                </tbody>

            </table>
        </div>
    </div>

    <footer class="bg-primary text-white text-center py-3">
        Designed by R SARAN | 26004406 | AI & DS
    </footer>

</body>
</html>
```

## OUTPUT:
<img width="1666" height="718" alt="image" src="https://github.com/user-attachments/assets/b2ecee83-2e1b-48cb-8002-5b3117f7e972" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
