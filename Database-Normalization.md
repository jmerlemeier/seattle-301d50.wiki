### : is a process used to organize a database into tables and columns.

***

Lena E's Lecture
* Normalization is needed to keep data organized.
* It eliminated repetitive data - makes it more efficient. 

### How to:
1. Create new table called 'bookshelves.'
2. Populate the Bookshelves table with the unique bookshelves data from books.
3. Add 'bookshelf_id' to our existing books table.
4. Populate the 'bookshelf_id' column in books from the bookshelf table.
5. Delete bookshelf column from original books table.

***

1. Query 1: create bookshelves table 
     `CREATE TABLE bookshelves (id SERIAL PRIMARY KEY, name VARCHAR(255));`
2. Query 2: Select Distinct bookshelves from the books table and insert the bookshelves table. 
     `INSERT INTO bookshelves(name) SELECT DISTINCT bookshelf FROM books;`
3. Query 3: Alter the books table to include a field for bookshelf id.
     `ALTER TABLE books ADD COLUMN bookshelf_id INT;`
4. Query 4: Retrieve the primary key on each bookshelf and fills in the bookshelf id field in the books table. Sub query in a query.
     `UPDATE books SET bookshelf_id=shelf.id FROM (SELECT * FROM bookshelves) AS shelf WHERE books.bookshelf = shelf.name;`
5. Query 5: Retrieves the primary key on each bookshelf and fills in the bookshelf id field in the books table.
     `ALTER TABLE books DROP COLUMN bookshelf;`
6. Query 6: Set the bookshelf_id as the foreign key of the books table.
     `ALTER TABLE books ADD CONSTRAINT fk_bookshelves FOREIGN KEY (bookshelf_id) REFERENCES bookshelves(id);`