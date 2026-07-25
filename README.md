# Hotel-Management-System
import random 
from datetime import datetime
print("____Welcome To Meow Meow Hotel____")

 # Type Of Hotel Rooms
Hotel_Rooms = ["101. Ac Room With 1 bed = 1000" ,
               "\n102. Ac Room With 2 bed = 2500" ,
               "\n103. Super Dulx Ac Room = 3400",
                "\n201. Non Ac Room With 1 Bed = 500" ,
                "\n202. Non Ac Room With 2 Bed = 800 " 
                ]

Room_available = ["101 = Avable",
                  "\n102 = Unavable",
                  "\n103 = Avable",
                  "\n201 = Avable ",
                  "\n202 = Unavable"
                  ]

# Food Menu
Food_Menu = [
"""Starters:
1. Veg Spring Roll = 50
2. Paneer Tikka =75
3. Chicken Lollipop = 120
Main Course (Non-Veg) :
4. Butter Chicken = 230
5. Chicken Curry = 250
6. Chicken Biryani =360
7. Mutton Rogan Josh = 480
8. Fish Curry =110
Desserts:
9. Gulab Jamun = 50
10. Tea = 20
11. Coffee=30
12. Mineral Water = 10 """]

#Customer Id
Customer_Id = ["1345","7658","9484","8484","6464"]
Customerid = random.choice(Customer_Id)

# Global Variables
Customer_Name = ""
Customer_Number = ""
Checkin_Date = ""
Checkout_Date = ""
Room_Number = 0
Food_Choice = 0
Food_Rate = 0 
Room_Price = 0

# Individual Functions
def Room_Booking():
    global Customer_Name, Customer_Number
    global Checkin_Date, Checkout_Date, Room_Number
    global Room_Price

    print("____START YOUR ROOM BOOKING PROCESS____")
    Customer_Name = input("Enter Your Name :")
    Customer_Number= int(input("Enter Your Phone Number :"))
    
#Date Time Calculate

    Checkin_Date  = input("Enter Your Chacking Date (YYYY-MM-DD):")
    Checkout_Date = input("Enter Your Chackout Date (YYYY-MM-DD):")
    
    try:
        Checkin_Date = datetime.strptime(Checkin_Date, "%Y-%m-%d")
        Checkout_Date = datetime.strptime(Checkout_Date, "%Y-%m-%d")
        
    except ValueError :
        print("Invalid date format! Please use (YYYY-MM-DD)")
        return
    
    print("____ALL ROOMS____")
    for Rooms in Hotel_Rooms:
        print(Rooms)
    print("____AVAILABLE ROOMS____")
    for available in Room_available:
        print(available)
        
    try:
        Room_Number = int(input("Enter Your Room Number To Book :"))
        
        if Room_Number == 101:
            Room_Price = 1000
            print("ROOM BOOKED SUCCESFULLY!")
        elif Room_Number == 102:
            Room_Price = 2500
            print("ROOMS ARE NOT UNAVAILABLE!")
        elif Room_Number == 103:
            Room_Price = 3400
            print("ROOM BOOKED SUCCESFULLY!")
        elif Room_Number == 201:
            Room_Price = 500
            print("ROOM BOOKED SUCCESFULLY!")
        elif Room_Number == 202:
            Room_Price = 800
            print("ROOMS ARE NOT UNAVAILABLE!")
        else:
            print("CHOOSE CORRECT ROOM NUMBER")
    except:
        print("ERROR") 
    
def Food_Section() :
    global Food_Choice, Food_Rate
    
    for Menu in Food_Menu:
        print("____MENU____")
        print(Menu)
    try:
        Food_Choice = int(input("Enter Your Food Number (1-12) :"))
    
        if Food_Choice == 1:
            print("Veg Spring Added Roll In Cart")
            Food_Rate = 50
        elif Food_Choice == 2:
            print("Paneer Tikka In Cart")
            Food_Rate = 75
        elif Food_Choice == 3:
            print("Chicken Lollipop Added In Cart")
            Food_Rate = 120
        elif Food_Choice == 4:
            print("Butter Chicken Added In Cart")
            Food_Rate = 230
        elif Food_Choice == 5:
            print("Chicken Curry Added In Cart")
            Food_Rate = 250
        elif Food_Choice == 6:
            print("Chicken Biryani Added In Cart")
            Food_Rate = 360
        elif Food_Choice == 7:
            print("Mutton Rogan Josh Added In Cart")
            Food_Rate = 480
        elif Food_Choice == 8:
            print("Fish Curry Added In Cart")
            Food_Rate = 110
        elif Food_Choice == 9:
            print("Gulab Jamun Added In Cart")
            Food_Rate = 50
        elif Food_Choice == 10:
            print("Tea Added In Cart")
            Food_Rate = 20
        elif Food_Choice == 11:
            print("Coffee Added In Cart")
            Food_Rate = 30
        elif Food_Choice == 12:
            print("Mineral Water Added In Cart")
            Food_Rate = 10
        else:
            print("Wrong Choice !!")
    except :
        print ("Type Correct Number")
        
    print("DO YOU WANT TO ADD ANY ITEM ? (YES/NO)")
    Choice = input("Enter Your Choice :")
    
    if Choice.upper() == "YES":
        Food_Section()
    else:
        print("Order Confirmed.")

def Payment():
    Total_Bill =  Room_Price + Food_Rate
    print("____FINAL BILL____")
    print("Customer_id : ",Customerid)
    print("Customer Name : ",Customer_Name)  
    print("Customer Number : ",Customer_Number) 
    print("Checking_date : ", Checkin_Date )
    print("Checkout_date : ", Checkout_Date) 
    print("Room_Number : ",Room_Number)  
    print("Room Rate :",Room_Price)
    print("Food : ",Food_Choice)
    print("Food Rate : ",Food_Rate)
    print("Total Bill : ",Total_Bill)
    
def Exit():
    print("THANK YOU TO CHOOSING MEOW MEOW HOTEL")
    
#System Function
while True:
    print("1. Room_Booking")
    print("2. Food_Section")
    print("3. Payment")
    print("4. Exit")
    Customer_choice = int(input("Enter Your Choice (1-4) :"))

#Conditions
    try:

        if Customer_choice == 1:
            Room_Booking()
        elif Customer_choice == 2:
            Food_Section()
        elif Customer_choice == 3:
            Payment()
        elif Customer_choice == 4:
            Exit()
            break
        else:
            print("Wrong Choice")
    except:
        print("invalid Number!")
