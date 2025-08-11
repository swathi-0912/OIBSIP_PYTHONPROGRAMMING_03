# OIBSIP_PYTHONPROGRAMMING_03
RANDOM PASSWORD GENERATOR

import tkinter as tk
from tkinter import messagebox
import string
import random

def get_selected_sets():
    sets = []
    if var_uppercase.get():
        sets.append(uppercase_set)
    if var_lowercase.get():
        sets.append(lowercase_set)
    if var_digits.get():
        sets.append(digit_set)
    if var_symbols.get():
        sets.append(symbol_set)
    return sets

def evaluate_strength(password):
    score = 0
    if len(password) >= 8: score += 1
    if any(c.islower() for c in password): score += 1
    if any(c.isupper() for c in password): score += 1
    if any(c.isdigit() for c in password): score += 1
    if any(c in string.punctuation for c in password): score += 1

    if score <= 2:
        strength_label.config(text="Strength: Weak", fg="red")
        strength_bar.config(bg="red", width=100)
    elif score <= 4:
        strength_label.config(text="Strength: Moderate", fg="orange")
        strength_bar.config(bg="orange", width=180)
    else:
        strength_label.config(text="Strength: Strong", fg="green")
        strength_bar.config(bg="green", width=250)

def generate_password():
    try:
        length = int(length_entry.get())
        selected_sets = get_selected_sets()

        if length < len(selected_sets):
            raise ValueError("Length too short for selected sets.")

        characters = ''
        mandatory = []

        for charset in selected_sets:
            characters += charset
            mandatory.append(random.choice(charset))

        if not characters:
            messagebox.showwarning("Selection Error", "Select at least one character set!")
            return

        remaining = length - len(mandatory)
        password = mandatory + [random.choice(characters) for _ in range(remaining)]
        random.shuffle(password)

        final_password = ''.join(password)
        result_var.set(final_password)
        evaluate_strength(final_password)

    except ValueError as ve:
        messagebox.showerror("Input Error", str(ve))

def copy_to_clipboard():
    password = result_var.get()
    if password:
        root.clipboard_clear()
        root.clipboard_append(password)
        root.update()  # Keeps clipboard data after app closes
        messagebox.showinfo("Copied", "Password copied to clipboard!")


def toggle_theme():
    global bg_color, fg_color, entry_bg, chk_color, btn_color
    dark = var_theme.get()
    if dark:
        bg_color = "#121212"
        fg_color = "#ffffff"
        entry_bg = "#1e1e1e"
        chk_color = "#1a1a1a"
        btn_color = "#2e7d32"
    else:
        bg_color = "#f4f4f4"
        fg_color = "#000000"
        entry_bg = "#ffffff"
        chk_color = "#eeeeee"
        btn_color = "#4CAF50"

    root.configure(bg=bg_color)
    for widget in root.winfo_children():
        if isinstance(widget, (tk.Label, tk.Checkbutton)):
            widget.configure(bg=bg_color, fg=fg_color)
        elif isinstance(widget, tk.Entry):
            widget.configure(bg=entry_bg, fg=fg_color, insertbackground=fg_color)
        elif isinstance(widget, tk.Button):
            widget.configure(bg=btn_color, fg="white")

confusing = "l1I0Oo"
uppercase_set = ''.join([c for c in string.ascii_uppercase if c not in confusing])
lowercase_set = ''.join([c for c in string.ascii_lowercase if c not in confusing])
digit_set = ''.join([c for c in string.digits if c not in confusing])
symbol_set = ''.join([c for c in string.punctuation if c not in confusing])

root = tk.Tk()
root.title("Secure Password Generator")
root.geometry("430x520")
root.resizable(False, False)

bg_color = "#f4f4f4"
fg_color = "#000000"
entry_bg = "#ffffff"
chk_color = "#eeeeee"
btn_color = "#4CAF50"
toggle_theme_font = ("Segoe UI", 9)

result_var = tk.StringVar()
var_uppercase = tk.BooleanVar(value=True)
var_lowercase = tk.BooleanVar(value=True)
var_digits = tk.BooleanVar(value=True)
var_symbols = tk.BooleanVar(value=False)
var_theme = tk.BooleanVar(value=False)

tk.Label(root, text="Secure Password Generator", font=("Segoe UI", 15, "bold"), bg=bg_color, fg=fg_color).pack(pady=10)

tk.Label(root, text="Password Length:", font=("Segoe UI", 11), bg=bg_color, fg=fg_color).pack()
length_entry = tk.Entry(root, font=("Segoe UI", 11), justify="center", bg=entry_bg)
length_entry.pack(pady=5)
length_entry.insert(0, "12")

tk.Checkbutton(root, text="Include Uppercase (A-Z)", variable=var_uppercase, bg=chk_color).pack(pady=2)
tk.Checkbutton(root, text="Include Lowercase (a-z)", variable=var_lowercase, bg=chk_color).pack(pady=2)
tk.Checkbutton(root, text="Include Digits (0-9)", variable=var_digits, bg=chk_color).pack(pady=2)
tk.Checkbutton(root, text="Include Symbols (!@#$)", variable=var_symbols, bg=chk_color).pack(pady=2)
tk.Checkbutton(root, text="Enable Dark Mode", variable=var_theme, bg=chk_color, command=toggle_theme).pack(pady=8)

tk.Button(root, text="Generate Password", font=("Segoe UI", 10, "bold"), bg=btn_color, fg="white",
          command=generate_password, relief="flat", padx=10, pady=5).pack(pady=10)

tk.Entry(root, textvariable=result_var, font=("Segoe UI", 12), justify="center", state="readonly", width=32).pack(pady=5)

strength_label = tk.Label(root, text="", font=("Segoe UI", 10, "bold"), bg=bg_color)
strength_label.pack()

strength_bar = tk.Label(root, bg="gray", height=1, width=200)
strength_bar.pack(pady=5)

tk.Button(root, text="Copy to Clipboard", font=("Segoe UI", 10, "bold"), bg="#2196F3", fg="white",
          command=copy_to_clipboard, relief="flat", padx=10, pady=5).pack(pady=10)

toggle_theme()
root.mainloop()

