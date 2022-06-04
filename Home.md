## In-depth information

### What is the part that loops forever when converting Decimal to Binary ?
If you don't know how to convert from Decimal to Binary, read [this article](https://en.wikipedia.org/wiki/Binary_number#Decimal_to_Binary)

When we convert from Decimal to Binary, there are some cases where we **_can't represent decimals in binary whose value is equal to the value of the original decimal_**. So we can just **_represent the decimal whose value is closest to the original_** but that will **_create a binary loop to represent that decimal_**.

See this image:

![image](https://user-images.githubusercontent.com/87893636/171868949-5d9d8e02-c318-4dff-9bba-67627b8176bd.png)

***

### What is the input limit in Free Pascal's console ?
Normally, Pascal always limits the length of strings to 255 characters. That's why when the length of the input string is longer than 255 characters, you can't type anything anymore.

#### So, how to solve this ?
It's quite easy, this is how:

![image](https://user-images.githubusercontent.com/87893636/171978392-10a5d6fd-d5a3-472a-87e8-ca78f500969e.png)

For example:

![image](https://user-images.githubusercontent.com/87893636/171979070-20b119c6-8517-467d-8e18-2a45ee68a5c4.png)









