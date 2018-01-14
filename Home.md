1. def createCounter():
1.     l = [0]
1.     def count():
1.         l[0] = l[0] + 1
1.         return l[0]
1.     return count
1. counterA = createCounter()
1. print(counterA(), counterA(), counterA(), counterA(), counterA())
1. ##################################################################
1. def createCounter():
1.     l = 0
1.     def count():
1.         l = l + 1
1.         return l
1.     return count

1. counterA = createCounter()
1. print(counterA(), counterA(), counterA(), counterA(), counterA())

