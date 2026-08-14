# Electricity_Bill
# ============================================================
#          ELECTRICITY BILL MANAGEMENT SYSTEM
# ============================================================

customers = []


# ------------------------------------------------------------
# Calculate Electricity Bill
# ------------------------------------------------------------
def calculate_bill(units):
    if units <= 100:
        amount = units * 3
    elif units <= 200:
        amount = (100 * 3) + ((units - 100) * 5)
    elif units <= 300:
        amount = (100 * 3) + (100 * 5) + ((units - 200) * 7)
    else:
        amount = (100 * 3) + (100 * 5) + (100 * 7) + ((units - 300) * 10)

    fixed_charge = 50
    total = amount + fixed_charge

    return total


# ------------------------------------------------------------
# Generate Customer ID
# ------------------------------------------------------------
def generate_id():
    if len(customers) == 0:
        return 1
    return customers[-1]["id"] + 1


# ------------------------------------------------------------
# Add Customer
# ------------------------------------------------------------
def add_customer():
    try:
        print("\n========== ADD CUSTOMER ==========")

        name = input("Enter customer name: ").strip()

        if name == "":
            raise ValueError("Customer name cannot be empty.")

        address = input("Enter address: ").strip()

        if address == "":
            raise ValueError("Address cannot be empty.")

        phone = input("Enter phone number: ").strip()

        if not phone.isdigit() or len(phone) != 10:
            raise ValueError("Phone number must contain 10 digits.")

        units = float(input("Enter electricity units consumed: "))

        if units < 0:
            raise ValueError("Units cannot be negative.")

        bill = calculate_bill(units)

        customer = {
            "id": generate_id(),
            "name": name,
            "address": address,
            "phone": phone,
            "units": units,
            "bill": bill,
            "status": "Unpaid"
        }

        customers.append(customer)

        print("\nCustomer added successfully!")
        print("Customer ID:", customer["id"])
        print("Bill Amount: ₹", round(bill, 2))

    except ValueError as e:
        print("\nError:", e)
    except Exception as e:
        print("\nSomething went wrong:", e)


# ------------------------------------------------------------
# View All Customers
# ------------------------------------------------------------
def view_customers():
    print("\n========== CUSTOMER LIST ==========")

    if len(customers) == 0:
        print("No customer records found.")
        return

    print("-" * 95)
    print(f"{'ID':<5}{'Name':<20}{'Phone':<15}{'Units':<10}"
          f"{'Bill':<15}{'Status':<10}")
    print("-" * 95)

    for customer in customers:
        print(f"{customer['id']:<5}"
              f"{customer['name']:<20}"
              f"{customer['phone']:<15}"
              f"{customer['units']:<10}"
              f"₹{customer['bill']:<14.2f}"
              f"{customer['status']:<10}")

    print("-" * 95)


# ------------------------------------------------------------
# Search Customer
# ------------------------------------------------------------
def search_customer():
    try:
        print("\n========== SEARCH CUSTOMER ==========")

        customer_id = int(input("Enter Customer ID: "))

        found = False

        for customer in customers:
            if customer["id"] == customer_id:
                print("\nCustomer Found!")
                print("--------------------------------")
                print("Customer ID :", customer["id"])
                print("Name        :", customer["name"])
                print("Address     :", customer["address"])
                print("Phone       :", customer["phone"])
                print("Units       :", customer["units"])
                print("Bill Amount :", "₹", round(customer["bill"], 2))
                print("Status      :", customer["status"])
                print("--------------------------------")

                found = True
                break

        if not found:
            print("Customer not found.")

    except ValueError:
        print("Please enter a valid Customer ID.")
    except Exception as e:
        print("Error:", e)


# ------------------------------------------------------------
# Generate Bill
# ------------------------------------------------------------
def generate_bill():
    try:
        print("\n========== ELECTRICITY BILL ==========")

        customer_id = int(input("Enter Customer ID: "))

        for customer in customers:

            if customer["id"] == customer_id:

                print("\n")
                print("=" * 45)
                print("          ELECTRICITY BILL")
                print("=" * 45)

                print("Customer ID :", customer["id"])
                print("Name        :", customer["name"])
                print("Address     :", customer["address"])
                print("Phone       :", customer["phone"])
                print("-" * 45)
                print("Units Used  :", customer["units"])
                print("Bill Amount :", "₹", round(customer["bill"], 2))
                print("Status      :", customer["status"])
                print("=" * 45)

                return

        print("Customer not found.")

    except ValueError:
        print("Please enter a valid Customer ID.")
    except Exception as e:
        print("Error:", e)


# ------------------------------------------------------------
# Pay Bill
# ------------------------------------------------------------
def pay_bill():
    try:
        print("\n========== PAY ELECTRICITY BILL ==========")

        customer_id = int(input("Enter Customer ID: "))

        for customer in customers:

            if customer["id"] == customer_id:

                if customer["status"] == "Paid":
                    print("Bill is already paid.")
                    return

                print("\nBill Amount: ₹", round(customer["bill"], 2))

                choice = input("Do you want to pay the bill? (yes/no): ").lower()

                if choice == "yes":
                    customer["status"] = "Paid"
                    print("Payment successful!")
                    print("Bill status updated to PAID.")

                elif choice == "no":
                    print("Payment cancelled.")

                else:
                    print("Invalid choice.")

                return

        print("Customer not found.")

    except ValueError:
        print("Please enter a valid Customer ID.")
    except Exception as e:
        print("Error:", e)


# ------------------------------------------------------------
# Update Customer
# ------------------------------------------------------------
def update_customer():
    try:
        print("\n========== UPDATE CUSTOMER ==========")

        customer_id = int(input("Enter Customer ID: "))

        for customer in customers:

            if customer["id"] == customer_id:

                print("\nCustomer found.")

                name = input("Enter new name: ").strip()
                address = input("Enter new address: ").strip()
                phone = input("Enter new phone number: ").strip()

                units = float(input("Enter new electricity units: "))

                if name == "":
                    raise ValueError("Name cannot be empty.")

                if address == "":
                    raise ValueError("Address cannot be empty.")

                if not phone.isdigit() or len(phone) != 10:
                    raise ValueError("Phone number must contain 10 digits.")

                if units < 0:
                    raise ValueError("Units cannot be negative.")

                customer["name"] = name
                customer["address"] = address
                customer["phone"] = phone
                customer["units"] = units
                customer["bill"] = calculate_bill(units)
                customer["status"] = "Unpaid"

                print("\nCustomer updated successfully!")
                print("New Bill: ₹", round(customer["bill"], 2))

                return

        print("Customer not found.")

    except ValueError as e:
        print("Error:", e)
    except Exception as e:
        print("Error:", e)


# ------------------------------------------------------------
# Delete Customer
# ------------------------------------------------------------
def delete_customer():
    try:
        print("\n========== DELETE CUSTOMER ==========")

        customer_id = int(input("Enter Customer ID: "))

        for customer in customers:

            if customer["id"] == customer_id:

                confirm = input(
                    "Are you sure you want to delete this customer? (yes/no): "
                ).lower()

                if confirm == "yes":
                    customers.remove(customer)
                    print("Customer deleted successfully.")

                else:
                    print("Delete operation cancelled.")

                return

        print("Customer not found.")

    except ValueError:
        print("Please enter a valid Customer ID.")
    except Exception as e:
        print("Error:", e)


# ------------------------------------------------------------
# Main Menu
# ------------------------------------------------------------
def main():

    while True:

        print("\n")
        print("=" * 50)
        print("       ELECTRICITY BILL MANAGEMENT SYSTEM")
        print("=" * 50)

        print("1. Add Customer")
        print("2. View Customers")
        print("3. Search Customer")
        print("4. Generate Bill")
        print("5. Pay Bill")
        print("6. Update Customer")
        print("7. Delete Customer")
        print("8. Exit")

        print("=" * 50)

        try:
            choice = int(input("Enter your choice: "))

            if choice == 1:
                add_customer()

            elif choice == 2:
                view_customers()

            elif choice == 3:
                search_customer()

            elif choice == 4:
                generate_bill()

            elif choice == 5:
                pay_bill()

            elif choice == 6:
                update_customer()

            elif choice == 7:
                delete_customer()

            elif choice == 8:
                print("\nThank you for using Electricity Bill Management System!")
                print("Program ended.")
                break

            else:
                print("\nInvalid choice! Please select 1-8.")

        except ValueError:
            print("\nInvalid input! Please enter a number from 1 to 8.")

        except Exception as e:
            print("\nUnexpected error:", e)


# ------------------------------------------------------------
# Start Program
# ------------------------------------------------------------
if __name__ == "__main__":
    main()
