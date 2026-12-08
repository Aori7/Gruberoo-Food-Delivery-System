# Gruberoo – Food Delivery Management System

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-green?style=flat-square)

## Overview

Gruberoo is a C# console-based food delivery management system developed as a Programming 2 (PRG2) group assignment at Ngee Ann Polytechnic.

The application simulates basic food delivery operations, including restaurant browsing, order management, order processing and financial reporting.

The project focuses on applying object-oriented programming principles, data structures and file handling in C#.

## Key Features

- List restaurants and their menu items
- View existing customer orders
- Create new orders
- Process restaurant orders
- Modify existing orders
- Cancel existing orders
- Bulk process unprocessed orders
- Calculate order amounts, refunds and platform earnings

## Technologies Used

| Technology | Purpose |
|---|---|
| C# | Main programming language |
| .NET 8.0 | Application framework |
| Visual Studio | Development environment |
| CSV | File-based data storage |

## Programming Concepts

The project applies the following programming concepts:

- Object-oriented programming (OOP)
- Classes and objects
- Encapsulation
- Inheritance
- Method overriding
- Lists, queues and stacks
- CSV file handling
- Input validation and exception handling

## Project Structure

```text
Gruberoo/
├── Program.cs
├── Customer.cs
├── Restaurant.cs
├── Menu.cs
├── FoodItem.cs
├── OrderedFoodItem.cs
├── Order.cs
├── SpecialOffer.cs
├── customers.csv
├── restaurants.csv
├── fooditems.csv
├── orders.csv
├── specialoffers.csv
├── PRG2_ASG_Gruberoo-Del-System.csproj
└── PRG2_ASG_Gruberoo-Del-System.sln
```

## Team Contributions

### Adawiyah

- Loading customer and order data
- Listing restaurants and menu items
- Creating new orders
- Modifying existing orders
- Calculating order amounts, refunds and platform earnings

### Rui Min

- Loading restaurant and food item data
- Listing existing orders
- Processing orders
- Cancelling existing orders
- Bulk processing unprocessed orders

## Getting Started

### Prerequisites

- .NET 8.0 SDK
- Visual Studio 2022 or Visual Studio Code

### Option 1: Visual Studio

1. Clone or download the repository.
2. Open the `.sln` file in Visual Studio.
3. Build the solution.
4. Run the application.

### Option 2: Command Line

Navigate to the project directory and run:

```bash
dotnet restore
dotnet build
dotnet run
```

Ensure that the required CSV files are present in the project directory.

## Data Storage

Gruberoo uses CSV files to store and load application data instead of a relational database.

| File | Description |
|---|---|
| customers.csv | Customer records |
| restaurants.csv | Restaurant information |
| fooditems.csv | Restaurant menu items |
| orders.csv | Existing customer orders |
| specialoffers.csv | Available special offers |

## Acknowledgements

Developed as part of the Programming 2 module under the Diploma in Information Technology at Ngee Ann Polytechnic.

This project was created for educational purposes.
