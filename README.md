students = {}

while True:
    print("\n1.Add Student")
    print("2.Search Student")
    print("3.Update Student")
    print("4.Delete Student")
    print("5.Show All Students")
    print("6.Exit")
    choice = input("Enter your choice: ")
    if choice == "1":
        roll = input("Enter Roll Number: ")
        name = input("Enter Name: ")
        course = input("Enter Course: ")
        students[roll] = {"name": name, "course": course}

  elif choice == "2":
        roll = input("Enter Roll Number to search: ")
        if roll in students:
            print("Name:", students[roll]["name"])
            print("Course:", students[roll]["course"])
        else:
            print("Student not found")
  elif choice == "3":
        roll = input("Enter Roll Number to update: ")
        if roll in students:
            name = input("Enter new name: ")
            course = input("Enter new course: ")
            students[roll] = {"name": name, "course": course}
  else:
            print("Student not found")
  elif choice == "4":
        roll = input("Enter Roll Number to delete: ")
        if roll in students:
            del students[roll]
            print("Student deleted")
        else:
            print("Student not found")
            elif choice == "5":
        for roll, data in students.items():
            print("Roll:", roll, "Name:", data["name"], "Course:", data["course"])
    elif choice == "6":
        break
    else:
        print("Invalid choice")
        
