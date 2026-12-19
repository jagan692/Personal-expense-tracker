# Personal-expense-tracker
expenses = []

def add_expense():
    name = input("Enter expense name: ")
    category = input("Enter category: ")
    amount = float(input("Enter amount: "))

    if amount <= 0:
        print("Enter a valid amount!")
        return

    expenses.append({
        "name": name,
        "category": category,
        "amount": amount
    })

    print("Expense added successfully!")

def view_expenses():
    if not expenses:
        print("No expenses recorded.")
        return

    for item in expenses:
        print(item)

def total_expenses():
    total = sum(item["amount"] for item in expenses)
    print("Total spending: Rs.", total)

while True:
    print("\n--- EXPENSE TRACKER ---")
    print("1. Add Expense")
    print("2. View Expenses")
    print("3. Total Expenses")
    print("4. Exit")

    choice = input("Enter choice: ")

    if choice == "1":
        add_expense()
    elif choice == "2":
        view_expenses()
    elif choice == "3":
        total_expenses()
    elif choice == "4":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
