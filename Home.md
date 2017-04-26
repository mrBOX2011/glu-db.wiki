# glu-pr2-db help

Application is used to store a list of orders.

# Commands

### add
This command is used to call out a order creation dialog.

Syntax:
```
add
```
Example:
```
> add

Creating order.
Enter customer first name: a  
Enter customer last name: b
Enter customer middle name: c
Enter shipping address: 1234
Enter total: 200
Enter discount: 5
Is data correct? (y/n): y
Successfully created order.
```

### ls
This command is used to list orders.

Syntax:
```
ls
```
Example:
```
> ls

Printing 1 order(s):

1. a c b
Address: 1234
Total: 200 RUB - 5% discount = 190 RUB
```

### save
Exporting order data into JSON file.

Syntax:
```
save
```
Example
```
> save

File name (path): test.json
Exported 1 order(s).
```

### load
Load order data from JSON file.

Syntax:
```
load
```
Example:
```
> load

File name (path): test.json
Imported 1 order(s).
```