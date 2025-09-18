이화목
```
# 사용량을 기준으로 요금 계산 함수
def calculate_bill(usage):
    if usage<=100:
        return usage*2
    elif 100<usage<=10000:
        return 100*2+(usage-100)*3
    elif 10000<usage<=1000000:
        return 100*2+9900*3+(usage-10000)*5
    else:
        return 100*2+9900*3+990000*5+(usage-1000000)*7

# 요금을 기준으로 사용량 계산 함수
def recalculate_rates(bill):
    arr = [100*2,100*2+9900*3,100*2+9900*3+990000*5]
    if bill<=arr[0]:
        return bill//2
    if bill<=arr[1]:
        return 100+(bill-arr[0])//3
    if bill<=arr[2]:
        return 10000+(bill-arr[1])//5
    return 1000000+(bill-arr[2])//7

# 총 요금이 주어졌을때 상근이의 요금을 찾는 함수
def binary_search(start,end,my):
    total = end
    while True:
        my_rates = (start+end)//2 # 상근이의 요금을 중간값으로 가정
        neighbor_rates = total-my_rates # 이웃의요금 = 전체 요금 - 상근이 요금
        result = calculate_bill(neighbor_rates)-calculate_bill(my_rates) #b 계산 공식

        if result == b: # 결과가 같으면 찾음
            return calculate_bill(my_rates)
        if result>b: # 결과가 더 크면 오른쪽 범위
            start = my_rates
        else:
            end = my_rates # 왼쪽 범위

while True:
    a,b = map(int,input().split())
    if a==0 and b==0:
        break
    total = recalculate_rates(a)
    print(binary_search(1,total,b))
    
```
한유정
```
```
전연수
```
```
차진훈
```
```
최성민
```
```



## 주요 알고리즘 개념
### 이진 탐색 (Binary Search)
사용량이 주어졌을 때 어느 구간에 해당하는지 빠르게 찾는 데 사용:
```
def find_rate_bracket(usage, limits):
    left, right = 0, len(limits) - 1
    
    while left <= right:
        mid = (left + right) // 2
        if usage <= limits[mid]:
            right = mid - 1
        else:
            left = mid + 1
    
    return left
```