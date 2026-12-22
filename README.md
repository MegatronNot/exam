# exam
def add_task(tasks: list[str], text: str) -> None:
    """Добавляет новую задачу в переданный список."""
    tasks.append(text)


def list_tasks(tasks: list[str]) -> None:
    """Выводит пронумерованный список задач."""
    if not tasks:
        print("Список задач пуст.")
        return

    for index, task in enumerate(tasks, start=1):
        print(f"{index}. {task}")


if __name__ == "__main__":
    my_tasks = []
    add_task(my_tasks, "Инициализировать репозиторий")
    add_task(my_tasks, "Добавить модуль todo.py")
    list_tasks(my_tasks)
