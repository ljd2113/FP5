import tkinter as tk
from tkinter import ttk, messagebox
import sqlite3
import re
from datetime import date

# --- 1. Database Management Functions ---

DATABASE_NAME = 'customer_info.db'

def create_table():
    """Connects to the database and creates the customer table if it doesn't exist."""
    try:
        conn = sqlite3.connect(DATABASE_NAME)
        cursor = conn.cursor()
        
        # SQL statement to create the table
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS customers (
                id INTEGER PRIMARY KEY,
                name TEXT NOT NULL,
                birthday TEXT,
                email TEXT,
                phone TEXT,
                address TEXT,
                contact_method TEXT
            )
        """)
        conn.commit()
    except sqlite3.Error as e:
        messagebox.showerror("Database Error", f"An error occurred during database setup: {e}")
    finally:
        if conn:
            conn.close()

def insert_customer_data(data):
    """Inserts a new customer record into the database."""
    try:
        conn = sqlite3.connect(DATABASE_NAME)
        cursor = conn.cursor()
        
        # The data tuple must match the order of fields in the table
        sql_insert = """
            INSERT INTO customers (name, birthday, email, phone, address, contact_method)
            VALUES (?, ?, ?, ?, ?, ?)
        """
        cursor.execute(sql_insert, data)
        conn.commit()
        return True
    except sqlite3.Error as e:
        messagebox.showerror("Database Error", f"Failed to submit data to the database: {e}")
        return False
    finally:
        if conn:
            conn.close()

# --- 2. GUI Logic and Helper Functions ---

def validate_data(name, birthday, email, phone):
    """Performs basic data validation for required fields and common formats."""
    
    # Check for required fields
    if not name.strip() or not email.strip():
        messagebox.showwarning("Validation Error", "Name and Email are required fields.")
        return False

    # Email format validation
    # This is a simple regex check
    email_regex = r'^[a-z0-9]+[\._]?[a-z0-9]+[@]\w+[.]\w{2,3}$'
    if not re.fullmatch(email_regex, email):
        messagebox.showwarning("Validation Error", "Please enter a valid email address.")
        return False

    # Birthday format validation (assuming YYYY-MM-DD)
    if birthday.strip():
        try:
            # Check if it can be parsed as a date
            date.fromisoformat(birthday)
        except ValueError:
            messagebox.showwarning("Validation Error", "Please use the format YYYY-MM-DD for the birthday.")
            return False
            
    # Phone number check (just ensuring it contains only digits and common separators)
    if phone.strip() and not re.match(r'^[\d\s\-\(\)\+]*$', phone):
        messagebox.showwarning("Validation Error", "Please enter a valid phone number (digits and common separators only).")
        return False

    return True

def clear_form(entries, contact_var):
    """Clears all entry fields and resets the preferred contact method."""
    for entry in entries:
        entry.delete(0, tk.END)
    # Reset the dropdown to the default option
    contact_var.set('Email') 
    messagebox.showinfo("Success", "Customer information submitted and form cleared.")


def submit_data(entries, contact_var):
    """
    Retrieves data from GUI fields, validates it, inserts it into the database,
    and clears the form upon success.
    """
    # Order of fields: name, birthday, email, phone, address
    name = entries[0].get()
    birthday = entries[1].get()
    email = entries[2].get()
    phone = entries[3].get()
    address = entries[4].get()
    contact_method = contact_var.get()
    
    if validate_data(name, birthday, email, phone):
        # Data tuple for insertion
        customer_data = (name, birthday, email, phone, address, contact_method)
        
        if insert_customer_data(customer_data):
            # Only clear the form if the database insertion was successful
            clear_form(entries, contact_var)
            
# --- 3. Main GUI Application ---

def main():
    # 1. Setup the database table
    create_table()
    
    # 2. Create the main window
    root = tk.Tk()
    root.title("Customer Information Management")
    root.geometry("450x400")
    
    # Use a style for better appearance
    style = ttk.Style()
    style.configure("T.Label", font=("Arial", 10))
    style.configure("T.Entry", font=("Arial", 10))

    # Frame for better layout management
    main_frame = ttk.Frame(root, padding="15")
    main_frame.pack(fill='both', expand=True)

    # Dictionary of field labels and a list to hold the Entry widgets
    fields = [
        "Name (*)", 
        "Birthday (YYYY-MM-DD)", 
        "Email (*)", 
        "Phone Number", 
        "Address"
    ]
    entry_widgets = []
    
    # Create Labels and Entry fields
    for i, field_text in enumerate(fields):
        label = ttk.Label(main_frame, text=field_text + ":")
        label.grid(row=i, column=0, sticky='w', pady=5, padx=5)
        
        entry = ttk.Entry(main_frame, width=40)
        entry.grid(row=i, column=1, sticky='ew', pady=5, padx=5)
        entry_widgets.append(entry)

    # Preferred Contact Method Dropdown
    row_num = len(fields)
    ttk.Label(main_frame, text="Preferred Contact Method:").grid(
        row=row_num, column=0, sticky='w', pady=5, padx=5
    )
    
    # Variable to store the dropdown selection
    contact_var = tk.StringVar(root)
    contact_options = ['Email', 'Phone', 'Mail']
    contact_var.set(contact_options[0]) # Set default value

    # Create the Dropdown (OptionMenu or Combobox)
    contact_dropdown = ttk.Combobox(
        main_frame, 
        textvariable=contact_var, 
        values=contact_options, 
        state='readonly', # Makes it non-editable
        width=38
    )
    contact_dropdown.grid(row=row_num, column=1, sticky='ew', pady=5, padx=5)

    # Submit Button
    # Pass the list of entries and the contact_var to the submit function
    submit_btn = ttk.Button(
        main_frame, 
        text="Submit Information", 
        command=lambda: submit_data(entry_widgets, contact_var)
    )
    submit_btn.grid(row=row_num + 1, column=0, columnspan=2, pady=20)

    # Configure grid columns to expand nicely
    main_frame.grid_columnconfigure(1, weight=1)

    # Start the Tkinter event loop
    root.mainloop()

if __name__ == "__main__":
    main()