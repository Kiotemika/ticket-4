def add_task(tasks, text):
    tasks.append(text)

def list_tasks(tasks):
    for i, task in enumerate(tasks, start=1):
        print(f"{i}. {task}")

tasks = []
add_task(tasks, "Сделать зачёт")
add_task(tasks, "Сходить в столовую")
list_tasks(tasks)




Автор PR (кто писал код): sasha333jett
Ревьюер (кто approved): kiotemika
