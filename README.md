queue = []

def add_student(name):
    queue.append(name)
    print(name, "added to admission queue")

def admit_student():
    if len(queue) == 0:
        print("No students in queue")
    else:
        s = queue.pop(0)
        print(s, "got admission")

def display():
    if len(queue) == 0:
        print("Queue is empty")
    else:
        print("Students waiting:", queue)

add_student("Anu")
add_student("Ravi")
add_student("Priya")

display()

admit_student()

display()# Sanjanadevi-program-24
