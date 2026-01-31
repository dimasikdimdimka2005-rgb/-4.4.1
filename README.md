from tkinter import *

root = Tk()
root.geometry('400x300')
root.title("Порівняння властивостей поля")

entry = Entry(width=25, bg='yellow', fg='blue', font='Arial 14', bd=3)
entry.pack(pady=20)

entry.insert(0, 'Вивчаємо властивості поля')

root.mainloop()
