# Sum-of-Digits-Until-Number-Reduces-to-a-Single-Digit-Correct-Code
number = int(input("Enter number: "))
step = 1

while number > 9:
    total_sum = 0
    while number > 0:
        total_sum += number % 10
        number //= 10

    print(f"Step-{step} Sum: {total_sum}")
    number = total_sum
    step += 1

Output:
Enter number: 99999999999
Step-1 Sum: 99
Step-2 Sum: 18
Step-3 Sum: 9
