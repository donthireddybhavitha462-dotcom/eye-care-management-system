import datetime

patients = []

print("=" * 70)
print("              EYE CARE MANAGEMENT SYSTEM")
print("=" * 70)

while True:

    print("\n========== MAIN MENU ==========")
    print("1. Register Patient")
    print("2. Eye Vision Test")
    print("3. Eye Disease Check")
    print("4. Eye Care Tips")
    print("5. View Patient Records")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":

        name = input("Enter Patient Name: ")
        age = int(input("Enter Age: "))
        gender = input("Enter Gender: ")
        phone = input("Enter Phone Number: ")

        patients.append({
            "Name": name,
            "Age": age,
            "Gender": gender,
            "Phone": phone
        })

        print("Patient Registered Successfully!")

    elif choice == "2":

        left = float(input("Enter Left Eye Vision (6/x): "))
        right = float(input("Enter Right Eye Vision (6/x): "))

        print("\n----- Vision Report -----")

        if left <= 6 and right <= 6:
            print("Vision Status : Excellent")
        elif left <= 12 and right <= 12:
            print("Vision Status : Good")
        elif left <= 18 and right <= 18:
            print("Vision Status : Moderate")
        else:
            print("Vision Status : Poor")
            print("Recommendation : Visit an Eye Specialist")

    elif choice == "3":

        redness = input("Redness (yes/no): ").lower()
        pain = input("Eye Pain (yes/no): ").lower()
        blur = input("Blurred Vision (yes/no): ").lower()

        print("\n----- Eye Health Report -----")

        if redness == "yes" or pain == "yes" or blur == "yes":
            print("Possible Eye Problem Detected")
            print("Please Consult an Eye Doctor.")
        else:
            print("Eyes Look Healthy.")

    elif choice == "4":

        print("\n========== EYE CARE TIPS ==========")
        print("1. Follow the 20-20-20 rule.")
        print("2. Eat foods rich in Vitamin A.")
        print("3. Wear UV-protection sunglasses.")
        print("4. Limit screen time.")
        print("5. Get enough sleep.")
        print("6. Drink plenty of water.")
        print("7. Schedule regular eye check-ups.")

    elif choice == "5":

        print("\n========== PATIENT RECORDS ==========")

        if len(patients) == 0:
            print("No Records Available.")

        else:
            count = 1
            for patient in patients:
                print("--------------------------------")
                print("Patient :", count)
                print("Name    :", patient["Name"])
                print("Age     :", patient["Age"])
                print("Gender  :", patient["Gender"])
                print("Phone   :", patient["Phone"])
                count += 1

        print("\nReport Generated On:",
              datetime.datetime.now())

    elif choice == "6":
        print("\nThank You for Using Eye Care Management System.")
        break

    else:
        print("Invalid Choice.")
