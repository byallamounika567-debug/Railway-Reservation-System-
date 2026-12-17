# Railway-Reservation-System-
trains = {
    101: {"name": "Express", "seats": 50},
    102: {"name": "Superfast", "seats": 40},
    103: {"name": "Passenger", "seats": 30}
}

bookings = {}
pnr = 1001

def view_trains():
    print("\nAvailable Trains")
    for number, details in trains.items():
        print(number, details["name"],
              "Seats:", details["seats"])

def book_ticket():
    global pnr

    name = input("Enter passenger name: ")
    train_no = int(input("Enter train number: "))

    if train_no in trains:
        if trains[train_no]["seats"] > 0:
            bookings[pnr] = {
                "name": name,
                "train": train_no
            }

            trains[train_no]["seats"] -= 1

            print("Ticket booked successfully!")
            print("Your PNR number:", pnr)

            pnr += 1
        else:
            print("No seats available!")
    else:
        print("Invalid train number!")

def view_booking():
    number = int(input("Enter PNR number: "))

    if number in bookings:
        print("Passenger:", bookings[number]["name"])
        print("Train:", trains[bookings[number]["train"]]["name"])
    else:
        print("Booking not found!")

def cancel_ticket():
    number = int(input("Enter PNR number: "))

    if number in bookings:
        train_no = bookings[number]["train"]
        trains[train_no]["seats"] += 1

        del bookings[number]

        print("Ticket cancelled successfully!")
    else:
        print("Invalid PNR number!")

while True:
    print("\n===== RAILWAY RESERVATION SYSTEM =====")
    print("1. View Trains")
    print("2. Book Ticket")
    print("3. View Booking")
    print("4. Cancel Ticket")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        view_trains()
    elif choice == "2":
        book_ticket()
    elif choice == "3":
        view_booking()
    elif choice == "4":
        cancel_ticket()
    elif choice == "5":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
