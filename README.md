# Ex01 Django ORM Web Application
## Date: 11-02-2026


## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).

## ENTITY RELATIONSHIP DIAGRAM
![alt text](<Screenshot 2026-02-24 190208.png>)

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
### admin.py
```python
from django.contrib import admin
from .models import Employee
admin.site.register(Employee);

class EmployeeAdmin(admin.ModelAdmin): 
        list_display=( 'OrderID','UserID','OrderDate','ItemName','OrderQty','UnitPrice','TotalAmount','DeliveryAddress')a
```

### models.py
```python
from django.db import models
class Employee(models.Model):
    OrderID = models.IntegerField(primary_key=True)
    UserID = models.CharField(max_length=100)
    OrderDate = models.DateField()
    ItemName = models.CharField()
    OrderQty =models.IntegerField()
    UnitPrice = models.FloatField()
    TotalAmount = models.FloatField()
    DeliveryAddress = models.CharField()


```


## OUTPUT
![alt text](<Screenshot 2026-02-24 190026.png>)

## RESULT
Thus the program for creating a database using ORM hass been executed successfully
