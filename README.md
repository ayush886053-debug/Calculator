# Calculator
A very basic Calculator that work on 2 variable integer inputs with 4 operations of them i.e. (+, -, x, /)
x = int(input("Enter first number: "))
y = int(input("Enter second number: "))
z = input("Enter operator (+, -, x, /): ")

if z == "+":
    print(x + y)

elif z == "-":
    print(x - y)

elif z == "x":
    print(x * y)

elif z == "/":
    if y != 0:
        print(x / y)
    else:
        print("Cannot divide by zero")

else:
    print("Invalid operator")
