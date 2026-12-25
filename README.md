# vechile-rental-system-made-using-c-
Happy to share a mini project that we have made using c++ programming language, It was a great experience solving a real life problem with the help of class , inheritance and the programing launguage .It helped me understand the oopm concept and to build  logic more intelligently and to write better codes .
#include <iostream>
#include <string>
#include <vector>
#include <iomanip>
#include <limits>
#include <cctype>
#include <conio.h>  

using namespace std;

// Helper function to hide password input
string getHiddenPassword() {
    string password;
    int ch;

    while ((ch = _getch()) != '\r') {  // Read until Enter is pressed
        if (ch == '\b') {              // Handle Backspace
            if (!password.empty()) {
                password.pop_back();
            }
        } else if (ch != 0 && ch != -32) { // Ignore special keys
            password += static_cast<char>(ch);
        }
    }

    cout << endl;
    return password;
}

// Helper function for safe integer input
int readInt(const string& prompt) {
    int value;
    while (true) {
        cout << prompt;
        if (cin >> value) {
            return value;
        }
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
        cout << "[!] Invalid input. Please enter a valid number.\n";
    }
}

// Class 1: Represents a Car
class Car {
public:
    int carID;
    string model;
    double pricePerDay;
    bool isAvailable;

    Car(int id, string m, double price)
        : carID(id), model(m), pricePerDay(price), isAvailable(true) {}
};

// Represents one car line-item inside a multi-car bill
struct RentalItem {
    int carID;
    string model;
    double pricePerDay;
    int days;
    double subtotal;
};

// Class 2: Represents a Customer & their Multi-Car Booking Bill
class Customer {
private:
    static int nextID; // Static variable for auto-incrementing ID
public:
    int customerID;
    string name;
    int age;
    string licenseID;
    string startDate;
    vector<RentalItem> items;
    double totalAmount;
    bool isCancelled;

    Customer(string n, int a, string lic, string date, const vector<RentalItem>& rentedItems) {
        customerID = nextID++; // Auto-increment ID
        name = n;
        age = a;
        licenseID = lic;
        startDate = date;
        items = rentedItems;
        totalAmount = 0.0;
        for (const auto& item : items) {
            totalAmount += item.subtotal;
        }
        isCancelled = false;
    }

    void displayBill() const {
        cout << "\n======================================================\n";
        cout << "                  RENTAL BILL                         \n";
        cout << "======================================================\n";
        cout << "Customer ID   : " << customerID << endl;
        cout << "Status        : " << (isCancelled ? "CANCELLED" : "ACTIVE") << endl;
        cout << "Customer Name : " << name << endl;
        cout << "Age           : " << age << endl;
        cout << "License ID    : " << licenseID << endl;
        cout << "Booking Date  : " << startDate << endl;
        cout << "------------------------------------------------------\n";
        cout << left << setw(6) << "ID"
             << setw(22) << "Car Booked"
             << setw(7) << "Days"
             << setw(9) << "Rate"
             << "Subtotal\n";
        cout << "------------------------------------------------------\n";
        for (const auto& item : items) {
            cout << left << setw(6) << item.carID
                 << setw(22) << item.model
                 << setw(7) << item.days
                 << setw(9) << fixed << setprecision(0) << item.pricePerDay
                 << "Rs. " << fixed << setprecision(2) << item.subtotal << endl;
        }
        cout << "------------------------------------------------------\n";
        cout << "Total Amount  : Rs. " << fixed << setprecision(2) << totalAmount << endl;
        cout << "======================================================\n";
    }
};

// Initialize static member starting from 1001
int Customer::nextID = 1001;

// Class 3: Main Management System
class CarRentalSystem {
private:
    vector<Car> cars;
    vector<Customer> bookings;
    const string adminPassword = "admin"; // Default Admin Password

    bool readYesNo(const string& prompt) {
        while (true) {
            string input;
            cout << prompt;
            cin >> input;
            char ch = static_cast<char>(tolower(static_cast<unsigned char>(input[0])));
            if (ch == 'y') return true;
            if (ch == 'n') return false;
            cout << "[!] Please enter 'y' or 'n'.\n";
        }
    }

public:
    CarRentalSystem() {
        // Pre-loaded fleet with increased daily prices (+Rs. 1,000 to +Rs. 5,000)
        cars.push_back(Car(1, "Maruti Swift", 3000.0));
        cars.push_back(Car(2, "Hyundai Creta", 5500.0));
        cars.push_back(Car(3, "Toyota Innova Crysta", 9500.0));
        cars.push_back(Car(4, "Mahindra Thar", 7500.0));
        cars.push_back(Car(5, "Honda City", 4000.0));
    }

    void displayAllCars() {
        cout << "\n--- Car Fleet Status ---\n";
        cout << left << setw(8) << "ID"
             << setw(25) << "Model"
             << setw(15) << "Price/Day"
             << "Status" << endl;
        cout << "------------------------------------------------------------\n";
        for (const auto& car : cars) {
            cout << left << setw(8) << car.carID
                 << setw(25) << car.model
                 << "Rs. " << setw(11) << fixed << setprecision(0) << car.pricePerDay
                 << (car.isAvailable ? "Available" : "Unavailable (Booked)") << endl;
        }
        cout << "------------------------------------------------------------\n";
    }

    void addCar() {
        string model;
        double pricePerDay;

        cin.ignore(numeric_limits<streamsize>::max(), '\n');
        cout << "\nEnter Car Model Name      : ";
        getline(cin, model);

        if (model.empty()) {
            cout << "\n[!] Car model name cannot be empty.\n";
            return;
        }

        cout << "Enter Price Per Day (Rs.) : ";
        if (!(cin >> pricePerDay) || pricePerDay <= 0) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "\n[!] Invalid price. Please enter a positive amount.\n";
            return;
        }

        int nextCarID = 1;
        for (const auto& car : cars) {
            if (car.carID >= nextCarID) {
                nextCarID = car.carID + 1;
            }
        }

        cars.push_back(Car(nextCarID, model, pricePerDay));
        cout << "\nAdded " << model << " (ID: " << nextCarID
             << ", Rs. " << fixed << setprecision(0) << pricePerDay
             << "/day) to the fleet.\n";
    }

    void bookCar() {
        string name, licenseID, startDate;
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
        cout << "\nEnter Customer Name            : ";
        getline(cin, name);

        int age = readInt("Enter Age                      : ");
        if (age < 18) {
            cout << "\n[!] Customer must be at least 18 years old to rent a car.\n";
            return;
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');
        cout << "Enter Driving License ID       : ";
        getline(cin, licenseID);
        cout << "Enter Booking Date (DD/MM/YYYY): ";
        getline(cin, startDate);

        vector<RentalItem> selectedItems;
        vector<int> reservedCarIndices;

        while (true) {
            displayAllCars();
            int choice = readInt("\nEnter Car ID to add to bill : ");
            if (choice == 0) break;

            int carIndex = -1;
            for (size_t i = 0; i < cars.size(); i++) {
                if (cars[i].carID == choice) {
                    carIndex = static_cast<int>(i);
                    break;
                }
            }

            if (carIndex == -1) {
                cout << "\n[!] Invalid Car ID.\n";
                continue;
            }

            if (!cars[carIndex].isAvailable) {
                cout << "\n[!] Sorry, " << cars[carIndex].model << " is currently UNAVAILABLE.\n";
                continue;
            }

            int days = readInt("Enter Number of Days for this car: ");
            if (days <= 0) {
                cout << "\n[!] Number of days must be at least 1.\n";
                continue;
            }

            double subtotal = cars[carIndex].pricePerDay * days;
            cars[carIndex].isAvailable = false;
            reservedCarIndices.push_back(carIndex);

            selectedItems.push_back({
                cars[carIndex].carID,
                cars[carIndex].model,
                cars[carIndex].pricePerDay,
                days,
                subtotal
            });

            cout << "Added " << cars[carIndex].model << " (Rs. "
                 << fixed << setprecision(2) << subtotal << ") to bill.\n";

            if (!readYesNo("Do you want to add another car to this bill? (y/n): ")) {
                break;
            }
        }

        if (selectedItems.empty()) {
            // Release any temporary holds (none expected here, but safe)
            for (int idx : reservedCarIndices) {
                cars[idx].isAvailable = true;
            }
            cout << "\n[!] Booking cancelled. No cars were added.\n";
            return;
        }

        Customer newCustomer(name, age, licenseID, startDate, selectedItems);
        bookings.push_back(newCustomer);

        cout << "\nMulti-car booking confirmed!\n";
        newCustomer.displayBill();
    }

    void cancelBooking() {
        if (bookings.empty()) {
            cout << "\n[!] No bookings found.\n";
            return;
        }

        int customerID = readInt("\nEnter your Customer ID: ");
        string licenseID;
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
        cout << "Enter your Driving License ID: ";
        getline(cin, licenseID);

        for (auto& booking : bookings) {
            if (booking.customerID == customerID && booking.licenseID == licenseID) {
                if (booking.isCancelled) {
                    cout << "\n[!] This booking has already been cancelled.\n";
                    return;
                }

                booking.isCancelled = true;
                for (const auto& item : booking.items) {
                    for (auto& car : cars) {
                        if (car.carID == item.carID) {
                            car.isAvailable = true;
                            break;
                        }
                    }
                }

                cout << "\nBooking #" << booking.customerID
                     << " (" << booking.items.size() << " car has been cancelled.\n";
                cout << "All associated cars are now Available again.\n";
                return;
            }
        }

        cout << "\n[!] No matching booking found for that Customer ID and License ID.\n";
    }

    void adminLogin() {
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
        cout << "\nEnter Admin Password (input is hidden): ";
        string enteredPassword = getHiddenPassword();

        if (enteredPassword == adminPassword) {
            cout << "\nLogin Successful!\n";
            adminMenu();
        } else {
            cout << "\n[!] Incorrect Password! Access Denied.\n";
        }
    }

    void adminMenu() {
        int choice;
        do {
            cout << "\n========== ADMIN DASHBOARD ==========\n";
            cout << "1. View All Cars & Availability\n";
            cout << "2. View All Bookings & Bills\n";
            cout << "3. Return a Car (Make Available)\n";
            cout << "4. Add a New Car\n";
            cout << "5. Logout\n";
            choice = readInt("Enter choice: ");

            switch (choice) {
                case 1:
                    displayAllCars();
                    break;
                case 2:
                    if (bookings.empty()) {
                        cout << "\nNo bookings have been made yet.\n";
                    } else {
                        for (const auto& b : bookings) {
                            b.displayBill();
                        }
                    }
                    break;
                case 3: {
                    displayAllCars();
                    int id = readInt("Enter Car ID to mark as Available: ");
                    bool found = false;
                    for (auto& car : cars) {
                        if (car.carID == id) {
                            car.isAvailable = true;
                            cout << "[+] " << car.model << " is now Available.\n";
                            found = true;
                            break;
                        }
                    }
                    if (!found) cout << "[!] Car ID not found.\n";
                    break;
                }
                case 4:
                    addCar();
                    break;
                case 5:
                    cout << "Logging out...\n";
                    break;
                default:
                    cout << "Invalid choice!\n";
            }
        } while (choice != 5);
    }

    void run() {
        int choice;
        do {
            cout << "\n=====================================\n";
            cout << "      CAR RENTAL MANAGEMENT SYSTEM   \n";
            cout << "=====================================\n";
            cout << "1. View All Cars & Status\n";
            cout << "2. Book Car\n";
            cout << "3. Cancel a Booking\n";
            cout << "4. Admin Login\n";
            cout << "5. Exit\n";
            choice = readInt("Enter your choice: ");

            switch (choice) {
                case 1:
                    displayAllCars();
                    break;
                case 2:
                    bookCar();
                    break;
                case 3:
                    cancelBooking();
                    break;
                case 4:
                    adminLogin();
                    break;
                case 5:
                    cout << "\nThank you for using Car Rental System!\n";
                    break;
                default:
                    cout << "\nInvalid choice. Please try again.\n";
            }
        } while (choice != 5);
    }
};

int main() {
    CarRentalSystem system;
    system.run();
    return 0;
}
