1. 
def createCounter():
    l = [0]
    def count():
        l[0] = l[0] + 1
        return l[0]
    return count
counterA = createCounter()
print(counterA(), counterA(), counterA(), counterA(), counterA())
##################################################################
def createCounter():
    l = 0
    def count():
        l = l + 1
        return l
    return count

counterA = createCounter()
print(counterA(), counterA(), counterA(), counterA(), counterA())
