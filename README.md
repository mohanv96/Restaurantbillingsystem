# Restaurant Billing System

A Python desktop application for selecting restaurant items, calculating bills, generating receipts, saving bills to text files, and sending bill details by SMS.

## Features

- Select food, drinks, and cake items with quantities
- Calculate category totals, subtotal, fixed service tax, and final cost
- Generate a numbered receipt with the current date
- Save receipts as `.txt` files
- Send bill details through a Fast2SMS integration
- Built-in calculator for quick arithmetic
- Reset the order and clear displayed totals

## Requirements

- Python 3
- Tkinter
- `requests`

Tkinter is included with many standard Python installations. On some Linux distributions, it must be installed separately.

## Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/Menagasivakumar/Restaurantbillingsystem.git
cd Restaurantbillingsystem
```

Install the Python dependency:

```bash
python -m pip install requests
```

## Running the Application

```bash
python restaurantbillingsystem/main.py
```

On systems where `python` points to Python 2, use:

```bash
python3 restaurantbillingsystem/main.py
```

## Using the Application

1. Select items in the **Food**, **Drinks**, or **Cakes** sections.
2. Enter the quantity for each selected item.
3. Select **Total** to calculate:
   - Cost of food
   - Cost of drinks
   - Cost of cakes
   - Subtotal
   - Service tax
   - Final cost
4. Select **Receipt** to create a bill with a receipt reference number and date.
5. Use **Save** to write the receipt to a text file.
6. Use **Reset** to clear the order and totals.

The fixed service tax used by the application is **50 Rs**.

## Menu and Pricing

| Category | Items |
| --- | --- |
| Food | Roti, Daal, Fish, Sabji, Kebab, Chawal, Mutton, Paneer, Chicken |
| Drinks | Lassi, Coffee, Faluda, Shikanji, Jaljeera, Roohafza, Masala Tea, Badam Milk, Cold Drinks |
| Cakes | Oreo, Apple, Kitkat, Vanilla, Banana, Brownie, Pineapple, Chocolate, Black Forest |

Prices are maintained directly in `restaurantbillingsystem/main.py`.

## SMS Sending

The **Send** action opens a bill-details window and uses Fast2SMS to send the receipt summary.

Before using this feature, replace the placeholder credentials and API configuration in the `send()` function in `main.py` with a valid Fast2SMS authorization key and sender settings. Keep API credentials private and do not commit them to the repository.

## Project Structure

```text
Restaurantbillingsystem/
└── restaurantbillingsystem/
    └── main.py
```

## Platform Notes

This is a graphical application and requires a desktop session. It will not run in a terminal-only environment without a display or graphical bridge.
