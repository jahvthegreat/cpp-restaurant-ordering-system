# Restaurant Ordering System

A **C++17** checkout application that loads food and drink menus from CSV files. A cashier can customize items, review the bill with 13% tax and save a numbered receipt before starting the next order.

## A sample order

An adult veggie burger costs $14.50. The base price for coffee is $5.00, and a medium costs 75% of that price. Here's the bill the program saved for this order.

```text
Bill # 001 =============================
Veggie Burger...............Adult  14.50
Coffee......................MID..   3.75
                     Total:           18.25
                     Tax:               2.37
                     Total+Tax:       20.62
========================================
```

## Build and run

Start in the repository root with a C++17 compiler. You can use `clang++` in place of `g++`.

```bash
cd restaurant-ordering-cpp
g++ -std=c++17 -Wall -Wextra -pedantic \
  main.cpp Billable.cpp Drink.cpp Food.cpp Menu.cpp Ordering.cpp Utils.cpp \
  -o restaurant
./restaurant
```

Run the program from this directory so it can read [foods.csv](restaurant-ordering-cpp/foods.csv) and [drinks.csv](restaurant-ordering-cpp/drinks.csv).

1. Choose **Order**, then **Food**, **Veggie Burger** and **Adult**. Enter a special instruction such as `No onions` or press Enter to skip it.
2. Choose **Drink**, **Coffee** and **Medium**. Enter `0` to return to the main menu.
3. Choose **Print Bill** to review the total. Special instructions appear on screen.
4. Choose **Start a New Bill** to save `bill_001.txt` and clear the order. Enter `0` to exit.

Bill numbering restarts at 001 each time the application launches. Move any receipts you want to keep before running it again.

## How pricing works

[Ordering.cpp](restaurant-ordering-cpp/Ordering.cpp) stores food and drinks on one bill through the [Billable interface](restaurant-ordering-cpp/Billable.h). Each item calculates its own price. A child portion costs half the base price in [Food.cpp](restaurant-ordering-cpp/Food.cpp), while [Drink.cpp](restaurant-ordering-cpp/Drink.cpp) applies a multiplier for the selected size.

The checkout loop asks each item for its price, then applies the [tax rate](restaurant-ordering-cpp/constants.h) to the subtotal. The same printing function writes to the terminal and to the receipt file.

Developed over five milestones as C++ coursework at Seneca Polytechnic.
