# Ex04 Time Table
# Date: 06/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
{% load  %}
<html>
    <head>
        <title>Web Application</title>
    </head>
    <body>
        <table align="center" border="2" bgcolor="silver" cellspacing="5" cellpadding="5">
            <center>
            </center>
            <br></br>
            <caption align="center">COLLEGE TIME TABLE-GOKULA KRISHNAN S(26018243)</caption>
            <tr>
                <th bgcolor="beige">Time</th>
                <th bgcolor="beige">8:00-9:30</th>
                <th bgcolor="beige">9:45-11:14</th>
                <th bgcolor="beige">11:30-12:15</th>
                <th bgcolor="beige">1:15-2:45</th>
                <th bgcolor="beige">3:00-4:29</th>
                </tr>
            <tr>
                <td align="center" bgcolor="red">Monday</td>
                <td align="center" bgcolor="red">CA</td>
                <td align="center" bgcolor="red">CALCULAS</td>
                <td align="center" bgcolor="red">MENTOR MEET</td>
                <td align="center" bgcolor="red">-</td>
                <td align="center" bgcolor="red">-</td>
            </tr>
            <tr>
                <td align="center" bgcolor="red">Tuesday</td>
                <td align="center" bgcolor="red">WEB</td>
                <td align="center" bgcolor="red">PYTHON</td>
                <td align="center" bgcolor="red">MENTOR MEET</td>
                <td align="center" bgcolor="red">CALCULAS</td>
                <td align="center" bgcolor="red">-</td>
            </tr>
            <tr>
                <td align="center" bgcolor="red">Wednesday</td>
                <td align="center" bgcolor="red">PYTHON PROGRAM</td>
                <td align="center" bgcolor="red">-</td>
                <td align="center" bgcolor="red">-</td>
                <td align="center" bgcolor="red">MENTOR MEET</td>
                <td align="center" bgcolor="red">-</td>
            </tr>
            <tr>
                <td align="center" bgcolor="red">Thursday</td>
                <td align="center" bgcolor="red">MATHS</td>
                <td align="center" bgcolor="red">-</td>
                <td align="center" bgcolor="red">MENTOR MEET</td>
                <td align="center" bgcolor="red">EDM</td>
                <td align="center" bgcolor="red">-</td>
            </tr>
            <tr>
                <td align="center" bgcolor="red">Friday</td>
                <td align="center" bgcolor="red">CA</td>
                <td align="center" bgcolor="red">-</td>
                <td align="center" bgcolor="red">MENTOR MEET</td>
                <td align="center" bgcolor="red">WEB</td>
                <td align="center" bgcolor="red">PYTHON PROGRAM</td>
            </tr>
            <tr>
                <td align="center" bgcolor="red">SATURDAY</td>
                <td align="center" bgcolor="red">-</td>
                <td align="center" bgcolor="red">WEB</td>
                <td align="center" bgcolor="red">-</td>
                <td align="center" bgcolor="red">WEB</td>
                <td align="center" bgcolor="red">PYTHON PROGRAM</td>
            </tr>
        </table>
        <br>
        <table align="center" border="2" bgcolor="blue" cellspacing="5" cellpadding="5">
            <tr>
                <th bgcolor="red">S.NO</th>
                <th bgcolor="red">Subject Code</th>
                <th bgcolor="red">Subject Name</th>
            </tr>
            <tr>
                <td bgcolor="red">1</td>
                <td bgcolor="red">19CA505</td>
                <td bgcolor="red">Computer Architecture</td>
            </tr>
            <tr>
                <td bgcolor="red">2</td>
                <td bgcolor="red">19MA201</td>
                <td bgcolor="red">calculas and matrics algebra</td>
            </tr>
            <tr>
                <td bgcolor="red">3</td>
                <td bgcolor="red">19AI414</td>
                <td bgcolor="red">Fundamental and Web Application development</td>
            </tr><tr>
                <td bgcolor="red">4</td>
                <td bgcolor="red">19PY909</td>
                <td bgcolor="red">Python programming</td>
            </tr>
            <tr>
                <td bgcolor="red">5</td>
                <td bgcolor="red">3R1-3</td>
                <td bgcolor="red">Communicative English</td>
            </tr>
            <tr>
                <td bgcolor="red">6</td>
                <td bgcolor="red">19AI302</td>
                <td bgcolor="red">Engineering design and modelling</td>
            </tr>
            <tr>
                <td bgcolor="red">7</td>
                <td bgcolor="red">19EE305</td>
                <td bgcolor="red">BEEE</td>
            </tr>
        </table>
    </body>

</html>
```
# OUTPUT
<img width="1920" height="1080" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/db5170ef-4a11-492a-a623-6b74a47c2dcf" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
