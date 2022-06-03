## In-depth information

### What is the part that loops forever when converting Decimal to Binary ?
If you don't know how to convert from Decimal to Binary, read [this article](https://en.wikipedia.org/wiki/Binary_number#Decimal_to_Binary)

When we convert from Decimal to Binary, there are some cases where we **_can't represent decimals in binary whose value is equal to the value of the original decimal_**. So we can just **_represent the decimal whose value is closest to the original_** but that will **_create a binary loop to represent that decimal_**.

See this image:

![image](https://user-images.githubusercontent.com/87893636/171868949-5d9d8e02-c318-4dff-9bba-67627b8176bd.png)

