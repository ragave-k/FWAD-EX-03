Ex 03 - CRUD Web Application Development Using Django

Date : 25/10/2026

AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

PROGRAM

templates\math.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cylinder Surface Area</title>

    <style>
        body {
            margin: 0;
            min-height: 100vh;
            background-color: #00ff11;
            font-family: Arial, sans-serif;
        }

        .edge {
            width: 100%;
            padding-top: 100px;
            text-align: center;
        }

        .box {
            display: inline-block;
            width: min(500px, 85%);
            min-height: 300px;
            padding: 20px;
            border: thick dashed white;
            border-radius: 12px;
            background-color: rgb(23, 53, 222);
            font-size: 20px;
        }

        h1 {
            padding-top: 10px;
            color: rgb(227, 176, 11);
        }

        .formelt {
            margin: 12px 0;
            color: white;
        }

        input {
            width: 110px;
            padding: 7px;
            font-size: 16px;
        }

        button {
            margin: 12px;
            padding: 10px 20px;
            font-size: 17px;
            cursor: pointer;
        }

        .error {
            color: #ffe1e1;
        }
    </style>
</head>

<body>
    <div class="edge">
        <main class="box">
            <h1>Surface Area of a Right Cylinder</h1>

            <form method="post">
                {% csrf_token %}

                <div class="formelt">
                    <label for="radius">Radius (m):</label>
                    <input id="radius" type="number" name="radius"
                           min="0" step="any" value="{{ r }}" required>
                </div>

                <div class="formelt">
                    <label for="height">Height (m):</label>
                    <input id="height" type="number" name="height"
                           min="0" step="any" value="{{ h }}" required>
                </div>

                <button type="submit">Calculate</button>
            </form>

            {% if error %}
                <p class="error">{{ error }}</p>
            {% endif %}

            <div class="formelt">
                Area: {{ area }} m<sup>2</sup>
            </div>
        </main>
    </div>
</body>
</html>
```
mathapp/views.py
```
from django.shortcuts import render


def surfacearea(request):
    context = {
        'area': '0.00',
        'r': '',
        'h': '',
        'error': '',
    }

    if request.method == 'POST':
        radius_text = request.POST.get('radius', '').strip()
        height_text = request.POST.get('height', '').strip()

        context['r'] = radius_text
        context['h'] = height_text

        try:
            radius = float(radius_text)
            height = float(height_text)

            if radius <= 0 or height <= 0:
                context['error'] = 'Enter a radius and height greater than zero.'
            else:
                area = 2 * 3.14 * radius * (height + radius)
                context['area'] = f'{area:.2f}'

        except ValueError:
            context['error'] = 'Enter valid numbers for radius and height.'

    return render(request, 'math.html', context)
```
mathproject/urls.py
```
from django.contrib import admin
from django.urls import path
from mathapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('areaofsurface/', views.surfacearea, name='areaofsurface'),
    path('', views.surfacearea, name='areaofsurfaceroot'),
]
```
OUTPUT
<img width="1920" height="1020" alt="Screenshot 2026-12-11 154250" src="https://github.com/user-attachments/assets/ae69bca3-d7ab-41ae-923a-b0a37ac7b5e2" />


RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

