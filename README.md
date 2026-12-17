# EX-08 Student Slot Schedule using Bootstrap

## AIM:

Design a responsive, visually appealing student slot Timetable/Schedule using Bootstrap.

## DESIGN STEPS:

## Step 1:
Clone the repository from GitHub.

## Step 2:
Create a Django project.

## Step 3:
Create a New App under the Django project.

## Step 4:
Add the Bootstrap CDN link inside the <head> section.

## Step 5:
Insert a table element with Bootstrap table classes.

## Step 6:
Construct the complete table.

## Step 7:
Add a header/footer displaying copyright information.

## Step 8:
Publish the website on localhost.

## PROGRAM :
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>CAMU Schedule</title>

    <!-- Step 4: Bootstrap CDN -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>

    <!-- Navigation bar -->
    <nav class="navbar navbar-inverse">
        <div class="container-fluid">
            <div class="navbar-header">
                <a class="navbar-brand" href="#">CAMU Schedule</a>
            </div>
        </div>
    </nav>

    <div class="container">

        <!-- Heading -->
        <h2 class="text-center">Class Timetable - PRAVEEN KUMAR M (26018091)</h2>

        <!-- Step 5 and 6: Bootstrap table -->
        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover">
                <thead>
                    <tr>
                        <th class="text-center">Day/Time</th>
                        <th class="text-center">Monday</th>
                        <th class="text-center">Tuesday</th>
                        <th class="text-center">Wednesday</th>
                        <th class="text-center">Thursday</th>
                        <th class="text-center">Friday</th>
                        <th class="text-center">Saturday</th>
                    </tr>
                </thead>
                <tbody class="text-center">
                    <tr>
                        <td class="warning">8:00-9:30</td>
                        <td>EDM</td>
                        <td>PYTHON PROGRAMMING</td>
                        <td>EDM</td>
                        <td>CE</td>
                        <td>CE</td>
                        <td>PYTHON PROGRAMMING</td>
                    </tr>
                    <tr>
                        <td class="warning">9:45-11:15</td>
                        <td>CA</td>
                        <td>FWAD</td>
                        <td>FREE SLOT</td>
                        <td>PYTHON PROGRAMMING</td>
                        <td>FREE SLOT</td>
                        <td>CDS</td>
                    </tr>
                    <tr>
                        <td class="warning">11:15-1:15</td>
                        <td colspan="6" class="active"><strong>L U N C H</strong></td>
                    </tr>
                    <tr>
                        <td class="warning">1:15-2:45</td>
                        <td>FREE SLOT</td>
                        <td>MAT</td>
                        <td>FREE SLOT</td>
                        <td>FWAD</td>
                        <td>FREE SLOT</td>
                        <td>FREE SLOT</td>
                    </tr>
                    <tr>
                        <td class="warning">3:00-4:30</td>
                        <td>MAT</td>
                        <td>FREE SLOT</td>
                        <td>CA</td>
                        <td>FREE SLOT</td>
                        <td>FWAD</td>
                        <td>FREE SLOT</td>
                    </tr>
                </tbody>
            </table>
        </div>

    </div>

    <!-- Step 7: Footer with copyright information -->
    <footer class="container-fluid text-center well">
        <p>&copy; 2026 PRAVEEN KUMAR M (26018091). All rights reserved.</p>
    </footer>

</body>
</html>
```
## OUTPUT:

<img width="1617" height="973" alt="Screenshot 2026-12-17 213654" src="https://github.com/user-attachments/assets/35d062df-85db-422a-9808-a22dc46e26c8" />


## RESULT:
A responsive, visually appealing student slot Timetable/Schedule web page using Bootstrap was designed successfully.
