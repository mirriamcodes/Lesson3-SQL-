# Lesson3-SQL-
Lesson 3: Complex Queries with AND, OR, and WHERE in SQL
    -- Lesson 3: Complex Queries with AND / OR
    CREATE TABLE exercise_logs (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      type TEXT,
      minutes INTEGER,
      calories INTEGER,
      heart_rate INTEGER
    );

    INSERT INTO exercise_logs VALUES (1, "jumping jacks", 10, 100, 110);
    INSERT INTO exercise_logs VALUES (2, "biking", 30, 105, 90);
    INSERT INTO exercise_logs VALUES (3, "dancing", 15, 200, 120);

    SELECT * FROM exercise_logs WHERE calories > 50 AND minutes < 20;
