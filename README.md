# Ex08 CAMU Schedule using Bootstrap
## Date:30/11/2026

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

camu_schedule.html

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>SRIIMADHU SLOT TIMETABLE</title>

    
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">


    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>

    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>

<body>

    <nav class="navbar navbar-inverse">
        <div class="container-fluid">
            <div class="navbar-header">
                <a class="navbar-brand" href="#"><center>CAMU - SCHEDULE</center></a>
            </div>
        </div>
    </nav>

    <div class="container-fluid">
        <h2 class="text-center text-primary">
            SLOT TIMETABLE - SRIIMADHU RM (26017182)
        </h2>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr>
                    <th class="bg-primary">DAY / TIME</th>
                    <th class="bg-primary">8:00 TO 9:30</th>
                    <th class="bg-primary">9:45 TO 11:15</th>
                    <th class="bg-primary">11:30 TO 12:15</th>
                    <th class="bg-primary">12:30 TO 1:00</th>
                    <th class="bg-primary">1:15 TO 2:45</th>
                    <th class="bg-primary">3:00 TO 4:30</th>
                </tr>

                <tr class="danger">
                    <th>MONDAY</th>
                    <td>FWAD</td>
                    <td>PP</td>
                    <td>MENTOR MEETING</td>
                    <td>LUNCH</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                </tr>

                <tr class="warning">
                    <th>TUESDAY</th>
                    <td>FWAD</td>
                    <td>FREE SLOT</td>
                    <td>LUNCH</td>
                    <td>MENTOR MEETING</td>
                    <td>DE</td>
                    <td>EDM</td>
                </tr>

                <tr class="bg-info">
                    <th>WEDNESDAY</th>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>LUNCH</td>
                    <td>MENTOR MEETING</td>
                    <td>FREE SLOT</td>
                    <td>CA</td>
                </tr>

                <tr class="warning">
                    <th>THURSDAY</th>
                    <td>PP</td>
                    <td>FREE SLOT</td>
                    <td>MENTOR MEETING</td>
                    <td>LUNCH</td>
                    <td>CL</td>
                    <td>FREE SLOT</td>
                </tr>

                <tr class="danger">
                    <th>FRIDAY</th>
                    <td>PP</td>
                    <td>FREE SLOT</td>
                    <td>MENTOR MEETING</td>
                    <td>LUNCH</td>
                    <td>FREE SLOT</td>
                    <td>CA</td>
                </tr>

                <tr class="warning">
                    <th>SATURDAY</th>
                    <td>CL</td>
                    <td>DE</td>
                    <td>FREE SLOT</td>
                    <td>LUNCH</td>
                    <td>FWAD</td>
                    <td>EDM</td>
                </tr>

            </table>
        </div>
        <h2 class="text-center text-primary">
            SUBJECT DETAILS
        </h2>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr>
                    <th class="bg-primary">S.NO</th>
                    <th class="bg-primary">SUBJECT CODE</th>
                    <th class="bg-primary">SUBJECT NAME</th>
                </tr>

                <tr>
                    <td class="bg-warning">1.</td>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application Development (FWAD)</td>
                </tr>

                <tr>
                    <td class="bg-warning">2.</td>
                    <td>19AI301</td>
                    <td>Python Programming (PP)</td>
                </tr>

                <tr>
                    <td class="bg-warning">3.</td>
                    <td>19AI302</td>
                    <td>Engineering Design and Modelling (EDM)</td>
                </tr>

                <tr>
                    <td class="bg-warning">4.</td>
                    <td>19CS418</td>
                    <td>Cyber Law (CL)</td>
                </tr>

                <tr>
                    <td class="bg-warning">5.</td>
                    <td>19EE404</td>
                    <td>Digital Electronics (DE)</td>
                </tr>

                <tr>
                    <td class="bg-warning">6.</td>
                    <td>19CS305</td>
                    <td>Computer Architecture (CA)</td>
                </tr>

            </table>
        </div>
    </div>

    <footer class="navbar-inverse text-center">
        <p class="text-muted">
            Designed by Sriimadhu | B.Tech IT
        </p>
    </footer>

</body>
</html>
```


## OUTPUT:

![alt text](<Screenshot 2026-12-06 111728.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
