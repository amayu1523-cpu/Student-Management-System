# Student-Management-System
import os

FILE_NAME = "students.txt"

def clear():
    os.system('cls' if os.name == 'nt' else 'clear')

def add_student():
    print("\n--- Add Student ---")
    roll = input("Enter Roll No: ")
    name = input("Enter Name: ")
    age = input("Enter Age: ")
    grade = input("Enter Grade: ")

    with open(FILE_NAME, "a") as file:
        file.write(f"{roll},{name},{age},{grade}\n")

    print("✅ Student Added Successfully!\n")

def view_students():
    print("\n--- Student List ---")
    
    try:
        with open(FILE_NAME, "r") as file:
            records = file.readlines()

            if not records:
                print("No records found.\n")
                return

            print("-" * 60)
            print(f"{'Roll No':<10}{'Name':<20}{'Age':<10}{'Grade':<10}")
            print("-" * 60)

            for record in records:
                roll, name, age, grade = record.strip().split(",")
                print(f"{roll:<10}{name:<20}{age:<10}{grade:<10}")

            print("-" * 60)

    except FileNotFoundError:
        print("No records found.\n")

def update_student():
    print("\n--- Update Student ---")
    roll_to_update = input("Enter Roll No to Update: ")

    updated = False
    records = []

    try:
        with open(FILE_NAME, "r") as file:
            records = file.readlines()

        with open(FILE_NAME, "w") as file:
            for record in records:
                roll, name, age, grade = record.strip().split(",")

                if roll == roll_to_update:
                    name = input("Enter New Name: ")
                    age = input("Enter New Age: ")
                    grade = input("Enter New Grade: ")
                    updated = True

                file.write(f"{roll},{name},{age},{grade}\n")

        if updated:
            print("✅ Student Updated Successfully!\n")
        else:
            print("❌ Student Not Found!\n")

    except FileNotFoundError:
        print("No records found.\n")

def delete_student():
    print("\n--- Delete Student ---")
    roll_to_delete = input("Enter Roll No to Delete: ")

    deleted = False
    records = []

    try:
        with open(FILE_NAME, "r") as file:
            records = file.readlines()

        with open(FILE_NAME, "w") as file:
            for record in records:
                roll, name, age, grade = record.strip().split(",")

                if roll != roll_to_delete:
                    file.write(record)
                else:
                    deleted = True

        if deleted:
            print("✅ Student Deleted Successfully!\n")
        else:
            print("❌ Student Not Found!\n")

    except FileNotFoundError:
        print("No records found.\n")

def main_menu():
    while True:
        print("=" * 60)
        print("        STUDENT MANAGEMENT SYSTEM")
        print("=" * 60)
        print("1. Add Student")
        print("2. View Students")
        print("3. Update Student")
        print("4. Delete Student")
        print("5. Exit")
        print("=" * 60)

        choice = input("Enter your choice: ")

        if choice == "1":
            add_student()
        elif choice == "2":
            view_students()
        elif choice == "3":
            update_student()
        elif choice == "4":
            delete_student()
        elif choice == "5":
            print("Thank You!")
            break
        else:
            print("Invalid Choice! Try Again.\n")

        input("Press Enter to continue...")
        clear()

main_menu()
