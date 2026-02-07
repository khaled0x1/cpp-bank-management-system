# Bank Management System

A terminal-based bank management system built in C++ that allows users to manage client accounts, perform transactions, and handle administrative operations with user authentication and permissions.

## Features

### Client Management
- **View All Clients**: Display a list of all registered clients with their account details
- **Add New Clients**: Register new clients with account number, PIN, name, phone, and initial balance
- **Find Client**: Search for a specific client by account number
- **Update Client**: Modify existing client information
- **Delete Client**: Remove client accounts from the system

### Transaction Management
- **Deposit**: Add funds to a client's account
- **Withdraw**: Remove funds from a client's account
- **Transfer Money**: Transfer funds between two client accounts
- **Check Account Balance**: View the current balance of an account

### User Management & Security
- **User Authentication**: Login system with username and password
- **Permission System**: Different permission levels for users:
  - View client list
  - Manage clients (add, update, delete)
  - Perform transactions
  - Manage users and permissions
- **User Management**: Administrative interface to add and modify user accounts

## Project Structure

```
.
├── bank_V2.cpp          # Main application source code
├── Clients.txt          # Data file storing client information
├── Users.txt            # Data file storing user credentials and permissions
├── README.md            # Project documentation (this file)
└── bank_V2             # Compiled executable
```

## Data Format

### Clients.txt
Stores client data with the delimiter `#//#`:
```
AccountNumber#//#PinCode#//#Name#//#Phone#//#Balance
```

### Users.txt
Stores user credentials and permissions with the same delimiter:
```
Username#//#Password#//#Permissions
```

## Getting Started

### Prerequisites
- C++ compiler (g++ 9.0 or later)
- Linux/Unix environment or compatible system

### Compilation

Using the included build task:
```bash
g++ -fdiagnostics-color=always -g bank_V2.cpp -o bank_V2
```

Or manually:
```bash
g++ -o bank_V2 bank_V2.cpp
```

### Running the Application

```bash
./bank_V2
```

The application will start with a login screen. Enter your username and password to proceed.

## Usage

1. **Login**: Start the application and authenticate with your credentials
2. **Main Menu**: Navigate through options based on your permissions
3. **Transactions Menu**: Access transaction-related operations
4. **Manage Clients**: Add, update, delete, or view client information
5. **Logout**: Return to the main menu or exit the application

## Data Persistence

All client and user information is automatically saved to text files:
- Changes to client accounts are persisted in `Clients.txt`
- User accounts and settings are stored in `Users.txt`

## Technical Details

### Data Structures

**sClient**: Stores client information
- Account Number
- PIN Code
- Full Name
- Phone Number
- Account Balance
- Delete flag (for soft deletion)

**sUser**: Stores user credentials
- Username
- Password
- Permissions (integer-based permission flags)

### Key Functions

- `SplitString()`: Parses delimited data from files
- `ConvertLinetoRecord()`: Converts file data to client structure
- `ConvertRecordToLine()`: Converts client structure back to file format
- `ClientExistsByAccountNumber()`: Validates client existence
- `ShowMainMenue()`: Displays primary navigation menu
- `ShowTransactionsMenue()`: Displays transaction options

## Security Considerations

- PINs are stored as plain text (consider adding encryption for production use)
- Passwords are not encrypted (implement hashing for production)
- File-based storage (consider upgrading to a database for scalability)

## Future Enhancements

- Password encryption and hashing
- Database integration (SQLite, MySQL)
- Transaction history and logging
- Interest calculation
- Scheduled transfers
- Mobile or web interface
- Automated backups

## License

This project is for educational purposes.

## Author

Developed as a learning project for C++ fundamentals and file I/O operations.
