def ticket_app():
    a_ticket_avialable = 10
    b_ticket_avialable = 10
    c_ticket_avialable = 10
    password = "kdb"

    while True:
        print("\nchoose what you want to do by clicking the number of choice")
        print("1. Select journey")
        print("2. print available tickets")
        print("3. add more seats")
        print("4. exit")

        choice = int(input("What is your choice: "))

        if choice == 1:
            print("1. Mumbai to Goa")
            print("2. Mumbai to pune")
            print("3. Chennai to Bhopal")

            journey = int(input("Select one of the journey's: "))

            if journey == 1:
                book = int(input("would you like to book a ticket select 1 for yes 2 for no: "))
                if book == 1:
                    tic = int(input("How many tickets would you like to book? "))
                    if a_ticket_avialable - tic >= 0:
                        print("tickets have been booked enjoy your journey")
                        a_ticket_avialable -= tic
                    else:
                        print("sorry tickets are unavailable")

            if journey == 2:
                book = int(input("would you like to book a ticket select 1 for yes 2 for no: "))
                if book == 1:
                    tic = int(input("How many tickets would you like to book? "))
                    if b_ticket_avialable - tic >= 0:
                        print("tickets have been booked enjoy your journey")
                        b_ticket_avialable -= tic
                    else:
                        print("sorry tickets are unavailable")

            if journey == 3:
                book = int(input("would you like to book a ticket select 1 for yes 2 for no: "))
                if book == 1:
                    tic = int(input("How many tickets would you like to book? "))
                    if c_ticket_avialable - tic >= 0:
                        print("tickets have been booked enjoy your journey")
                        c_ticket_avialable -= tic
                    else:
                        print("sorry tickets are unavailable")

        elif choice == 2:
            print("available tickets for mumbai to goa is ", a_ticket_avialable)
            print("available tickets for mumbai to pune is ", b_ticket_avialable)
            print("available tickets for chennai to bhopal is ", c_ticket_avialable)

        elif choice == 3:
            pas = input("this choice is only for the manager enter the password to add tickets: ")
            if pas == password:
                print("1. Mumbai to Goa")
                print("2. Mumbai to pune")
                print("3. Chennai to Bhopal")

                journey = int(input("for what journey do you want to add the ticket: "))
                add = int(input("how many tickets do you want to add: "))

                if journey == 1:
                    a_ticket_avialable += add
                if journey == 2:
                    b_ticket_avialable += add
                if journey == 3:
                    c_ticket_avialable += add
                else:
                    print("pls select an appropriate choice")
            else:
                print("wrong password")

        elif choice == 4:
            break

        else:
            print("pls select the appropriate choice")


# entry point for GitHub
if __name__ == "__main__":
    ticket_app()
