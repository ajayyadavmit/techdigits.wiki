Python Code outline
~~~python
# Run the function
if __name__ == "__main__":
    create_student_database()
~~~


```python
print("Hello, World!")
```


```html
	<head>
		<title>Massively by HTML5 UP</title>
		<meta charset="utf-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" />
		<link rel="stylesheet" href="assets/css/main.css" />
		<noscript><link rel="stylesheet" href="assets/css/noscript.css" /></noscript>
	</head>
```

```python 
def create_student_database():
    """Create a SQLite database with student table"""
    
    # Connect to database (creates file if doesn't exist)
    conn = sqlite3.connect('school.db')
    cursor = conn.cursor()
    
    # SQL LANGUAGE - This is SQL, not Python!
    create_table_sql = """
    CREATE TABLE IF NOT EXISTS students (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        age INTEGER,
        grade TEXT,
        email TEXT UNIQUE,
        enrolled_date DATE DEFAULT CURRENT_DATE
    );
    """
    
    # Execute the SQL
    cursor.execute(create_table_sql)
    print("✅ Table 'students' created successfully!")
    
    # Insert some sample data (more SQL!)
    insert_sql = """
    INSERT INTO students (name, age, grade, email) 
    VALUES 
        ('Ram Sharma', 20, 'A', 'ram@example.com'),
        ('Shyam Gurung', 22, 'B+', 'shyam@example.com'),
        ('Hari Thapa', 19, 'A-', 'hari@example.com');
    """
    
    cursor.execute(insert_sql)
    print("✅ 3 sample students added!")
    
    # Commit and close
    conn.commit()
    
    # Query to verify (SQL SELECT statement)
    print("\n📋 Current students in database:")
    cursor.execute("SELECT * FROM students;")
    
    # Fetch and display results
    students = cursor.fetchall()
    for student in students:
        print(f"ID: {student[0]}, Name: {student[1]}, Age: {student[2]}, Grade: {student[3]}")
    
    # Close connection
    conn.close()
    print("\n✅ Database connection closed.")
```

* These are the codes. You can copy and paste in the Code Editors. 