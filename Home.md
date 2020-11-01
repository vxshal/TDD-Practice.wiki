## Unit test plan

### Describe sum

- it should return 9 when adding 6 and 3
- it should return -9 when adding -6 and -3
- it should return -4 when adding 1 and -5
- it should return 1 when adding 1 and 0


### Describe product

- it should return 9 when multiplying 3 by 3
- it should return 1 when multiplying 1 by 1
- it should return 0 when any number multiplying by 0 (i.e, 1 by 0 , 2 by 0 and so on)
- it should return -4 when multiplying 2 by -2
- it should return 4 when multiplying -2 by -2


### Describe min

- it should return 5 when comparing 5 and 10
- it should return 0 when comparing 0 and 1
- it should return -5 when comparing -5 and 5
- it should return -7 when comparing -5 and -7


### Describe max

- it should return 7 when comparing 5 and 7
- it should return 4 when comparing 4 and 2
- it should return -5 when comparing -5 and -8
- it should return -7 when comparing -10 and -7


### Describe head

- it should return 0 if array is [0,5,10]
- it should return apple if array is ["apple","orange","grapes"]
- it should return null when array is empty i.e, []


### Describe tail

- it should return 8 if array is [2,4,8]
- it should return tomato if array is ["onion","carrot","tomato"]
- it should return null when array is empty i.e, []


### Describe mid

- it should return 3 if array is [1,3,5]
- it should return jag if array is ["major","jag","mark"]
- it should return null when array is empty i.e, []
- it should return ["fan","air"], if the array is ["mobile","fan","air","call"]


### Describe total

- it should return 20 if the array is [5,7,8]
- it should return 0 if the array is empty i.e, []
- it should return 6 if the array is [-1,2,5]
- it should return 0 if the array is [-3,3,0]


### Describe average

- it should return 10 if the array is [10,10,10]
- it should return 5 if the array is [2,3,7,8]
- it should return null if the array is empty
- it should return 2 if the array is [-2,5,3]


### Describe smallest

- it should return 4 if the array is [5,4,8]
- it should return -5 if the array is [10,5,-5]
- it should return -6 if the array is [-2,-4,-6]


### Describe largest

- it should return 4 if the array is [0,2,4]
- it should return -2 if the array is [-6,-2,-5] 
- it should return null if the array is empty


### Describe merge

- if arr1 is [1,3] and arr2 is [2,4] then it should return [1,2,3,4]
- if arr1 is ["strawberry","mango"] and arr2 is ["tommy hilfiger","calvin klein"] then it should return ["strawberry","tommy hilfiger","mango","calvin klein"] 
- if arr1 is [6,3] and arr2 is ["mercedes benz","audi"] then it should return [6,"mercedes benz",3,"audi"]
- if both arrays are empty ,the function should return null.
- if one array is empty, the function should return the other array.
