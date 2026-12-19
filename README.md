# Discount Calculator

A Python project that compares discount strategies and returns the lowest applicable price for a product and customer tier.

## Features
- Represent products with a name and price.
- Define a common abstract interface for discount strategies.
- Implement percentage, fixed-amount, and premium-user discounts.
- Check whether each strategy is applicable.
- Calculate the lowest price among the original price and eligible discounts.

## Concepts demonstrated
- Abstract base classes (ABC and @abstractmethod)
- Inheritance and polymorphism
- Separate strategy classes for discount rules
- Lists and iteration
- A DiscountEngine that compares calculated prices
- A main-entry-point guard

## Requirements
- Python 3.8 or later
- No third-party packages

## Run
```bash
python discount_calculator.py
```

## Example
The included demonstration uses a $50.00 product and a Premium customer. The engine evaluates the configured strategies and prints the lowest eligible price.

## Project structure
```text
discount_calculator/
├── discount_calculator.py
└── README.md
```

## Scope and assumptions
This is a learning implementation, not a production pricing system. The discount eligibility rules are intentionally simple and are defined in each strategy class.
