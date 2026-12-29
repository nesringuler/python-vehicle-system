# Python Vehicle System

A desktop car rental management app built with Python and Tkinter. The interface is in Turkish.

## Features

- Add vehicles, with license plate format validation
- Update vehicle details
- Rent and return vehicles, with customer name and dates
- Filter by brand and maximum daily price, and search by plate, brand or model
- Color-coded availability and live counts of total, rented and available vehicles
- Rental history with date filtering

## Technologies

- Python 3
- Tkinter
- JSON for data storage

## How to Run

```bash
python main.py
```

No extra packages are needed. On some Linux systems Tkinter is installed separately (`python3-tk`).

## Project Structure

| File | Purpose |
|---|---|
| `main.py` | Entry point |
| `arayuz.py` | User interface and rental logic |
| `islemler.py` | Vehicle operations |
| `data.py` | Data helpers |
| `data.json` | Vehicle records |
| `gecmis.json` | Rental history |

Customer names in the data files are sample values.
