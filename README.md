# Student-Result-Management-Systems
def add_student():
    name = input("Enter student name: ")
    marks = list(map(int, input("Enter 3 subject marks: ").split()))
    
    avg = sum(marks) / len(marks)

    with open("students.txt", "a") as f:
        f.write(f"{name},{marks},{avg}\n")

    print("Student added successfully!")

def view_students():
    try:
        with open("students.txt", "r") as f:
            for line in f:
                print(line.strip())
    except:
        print("No records found.")

def main():
    while True:
        print("\n1. Add Student\n2. View Students\n3. Exit")
        choice = input("Enter choice: ")

        if choice == "1":
            add_student()
        elif choice == "2":
            view_students()
        elif choice == "3":
            break
        else:
            print("Invalid choice")

main()
