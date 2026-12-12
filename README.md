def search():
    arr = [1, 2, 3, 2, 4, 2,]
    n = 2
    count = 0

    for num in arr:
        if num == n:
            count += 1
    print(count)
