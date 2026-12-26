# Menu-card
This is my first coding project- a simple Menu card for a restarunt

Name = "My Restaurant"
print("Welcome to", Name)

# MENU
Menu = {
    "Noodles": 15,
    "Pizza": 20,
    "Burger": 10,
    "Salad": 12,
}

# CUSTOMER CART
Cart = {}


# DISPLAY MENU
def display_menu():
    print("-------------------- MENU --------------------")

    for item, price in Menu.items():
        print(f"{item}: ${price}")

    print("----------------------------------------------")


# ADD ITEM
def add_item(item, quantity):

    if item in Menu:

        if item in Cart:
            Cart[item] += quantity

        else:
            Cart[item] = quantity

        print(f"{quantity} {item}(s) added to cart.")

    else:
        print(f"{item} is not available in the menu.")


# REMOVE ITEM
def remove_item(item):

    if item in Cart:
        del Cart[item]
        print(f"{item} removed from cart.")

    else:
        print(f"{item} is not in the cart.")


# VIEW CART
def view_cart():

    if Cart:
        print("\nItems in your cart:")

        for item, quantity in Cart.items():
            print(f"{item}: {quantity}")

    else:
        print("Your cart is empty.")


# CHECKOUT AND PAYMENT
def checkout():

    if Cart:
        total = 0

        print("\n--------- BILL ---------")

        for item, quantity in Cart.items():

            price = Menu[item] * quantity
            total += price

            print(f"{item}: {quantity} x ${Menu[item]} = ${price}")

        print("------------------------")
        print(f"Total amount: ${total}")
        print("------------------------")

        # PAYMENT SECTION
        paid = input("Has the customer paid? (yes/no): ").lower()

        if paid == "yes":
            print("Thank you for the payment!")
            Cart.clear()

        elif paid == "no":
            print("Payment pending!")

        else:
            print("Invalid payment response.")

    else:
        print("Your cart is empty!")


# MAIN PROGRAM
def main():

    while True:

        print("\n1. Display Menu")
        print("2. Add item to cart")
        print("3. Remove item from cart")
        print("4. View cart")
        print("5. Checkout")
        print("6. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            display_menu()

        elif choice == "2":
            item = input("Enter item name to add: ").title()
            quantity = int(input("Enter quantity: "))
            add_item(item, quantity)

        elif choice == "3":
            item = input("Enter item name to remove: ").title()
            remove_item(item)

        elif choice == "4":
            view_cart()

        elif choice == "5":
            checkout()

        elif choice == "6":
            print("Thank you for visiting", Name)
            break

        else:
            print("Invalid choice! Please try again.")


# START THE PROGRAM
main()
