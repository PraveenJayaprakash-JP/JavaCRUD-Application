# JavaCRUD-Application

A Java-based CRUD (Create, Read, Update, Delete) application for managing player records using Java Swing for the user interface.

## Description

This is a desktop application built with Java Swing that provides a graphical user interface for managing player data. The application allows users to perform basic database operations including creating new player records, viewing existing records, updating player information, and deleting records.

## Features

- **Create**: Add new player records to the database
- **Read**: View and search existing player records
- **Update**: Modify existing player information
- **Delete**: Remove player records from the database
- User-friendly GUI built with Java Swing
- Form-based data entry and management

## Technologies Used

- **Java**: Core programming language
- **Java Swing**: GUI framework for the user interface
- **NetBeans**: IDE used for development (nbproject directory)

## Project Structure

```
JavaCRUD-Application/
├── src/
│   ├── design/
│   │   ├── Players.form    # Swing form design
│   │   └── Players.java    # Main application logic
│   └── icons/              # Application icons and images
├── build/                  # Compiled class files
├── dist/                   # Distribution files
├── nbproject/              # NetBeans project configuration
├── build.xml               # Ant build script
└── manifest.mf             # JAR manifest file
```

## Prerequisites

- Java Development Kit (JDK) 8 or higher
- NetBeans IDE (recommended) or any Java IDE
- Java Runtime Environment (JRE) to run the application

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/PraveenJayaprakash-JP/JavaCRUD-Application.git
   ```

2. Open the project in NetBeans:
   - Launch NetBeans IDE
   - Go to File > Open Project
   - Navigate to the cloned repository folder
   - Select the project and click Open

3. Build the project:
   - Right-click on the project in the Projects panel
   - Select "Clean and Build"

## Usage

1. Run the application:
   - Right-click on the project in NetBeans
   - Select "Run" or press F6

2. Use the GUI to manage player records:
   - Fill in the form fields to add a new player
   - Click appropriate buttons to Create, Read, Update, or Delete records
   - Navigate through existing records using the provided controls

## Running from JAR

After building the project, you can run the application from the generated JAR file:

```bash
java -jar dist/JavaCRUD-Application.jar
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is available for educational and personal use.

## Author

**Praveen Jayaprakash**
- GitHub: [@PraveenJayaprakash-JP](https://github.com/PraveenJayaprakash-JP)

## Acknowledgments

- Built as a learning project to demonstrate Java Swing and CRUD operations
- Thanks to the Java and NetBeans communities for excellent documentation and support
