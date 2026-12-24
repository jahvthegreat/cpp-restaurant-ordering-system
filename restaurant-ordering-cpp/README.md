# Restaurant checkout source

[Build instructions and sample order](../README.md)

- [main.cpp](main.cpp) handles the order menu, bill review and exit confirmation.
- [Menu.cpp](Menu.cpp) displays the available options and reads a selection.
- [Ordering.cpp](Ordering.cpp) loads [foods.csv](foods.csv) and [drinks.csv](drinks.csv), keeps track of ordered items and saves receipts.
- [Food.cpp](Food.cpp) and [Drink.cpp](Drink.cpp) implement the [Billable](Billable.h) interface with their own pricing rules.

Run the executable from this folder so the CSV paths resolve. The program saves receipts here as `bill_001.txt`, `bill_002.txt` and so on.
