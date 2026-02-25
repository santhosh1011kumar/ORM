# Ex01 Django ORM Web Application
## Date: 11-02-2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).

## ENTITY RELATIONSHIP DIAGRAM
<img width="1465" height="530" alt="Screenshot 2026-02-24 190208" src="https://github.com/user-attachments/assets/6c2f3489-48f8-482b-8d3f-4c014bd368ce" />


## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM

```
admin.py

from django.contrib import admin
from .models import movie, movieAdmin
admin.site.register(movie, movieAdmin)


models.py

from django.db import models
from django.contrib import admin
class Employee(models.Model):
    OrderID = models.IntegerField(primary_key=True)
    UserID = models.CharField(max_length=100)
    OrderDate = models.DateField()
    ItemName = models.CharField()
    OrderQty =models.IntegerField()
    UnitPrice = models.FloatField()
    TotalAmount = models.FloatField()
    DeliveryAddress = models.CharField()

class EmployeeAdmin(admin.ModelAdmin): 
        list_display=( 'OrderID','UserID','OrderDate','ItemName','OrderQty','UnitPrice','TotalAmount','DeliveryAddress')

```

## OUTPUT
<img width="1471" height="688" alt="Screenshot 2026-02-24 190026" src="https://github.com/user-attachments/assets/eb3df989-f500-4ed3-9131-2725182379ea" />


## RESULT
Thus the program for creating a database using ORM hass been executed successfully
