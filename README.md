# goit-rdb-hw-04
## 1. Create Schema

<details>

<summary>SQL to setup schema</summary>

```sql
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema LibraryManagement
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema LibraryManagement
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `LibraryManagement` DEFAULT CHARACTER SET utf8 ;
USE `LibraryManagement` ;

-- -----------------------------------------------------
-- Table `LibraryManagement`.`authors`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `LibraryManagement`.`authors` (
  `author_id` INT NOT NULL AUTO_INCREMENT,
  `author_name` VARCHAR(100) NULL,
  PRIMARY KEY (`author_id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `LibraryManagement`.`genres`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `LibraryManagement`.`genres` (
  `genre_id` INT NOT NULL AUTO_INCREMENT,
  `genre_name` VARCHAR(100) NULL,
  PRIMARY KEY (`genre_id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `LibraryManagement`.`books`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `LibraryManagement`.`books` (
  `book_id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NULL,
  `publication_year` YEAR NULL,
  `author_id` INT NULL,
  `genre_id` INT NULL,
  PRIMARY KEY (`book_id`),
  INDEX `book_author_idx` (`author_id` ASC) VISIBLE,
  INDEX `book_genre_idx` (`genre_id` ASC) VISIBLE,
  CONSTRAINT `book_author`
    FOREIGN KEY (`author_id`)
    REFERENCES `LibraryManagement`.`authors` (`author_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `book_genre`
    FOREIGN KEY (`genre_id`)
    REFERENCES `LibraryManagement`.`genres` (`genre_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `LibraryManagement`.`users`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `LibraryManagement`.`users` (
  `user_id` INT NOT NULL AUTO_INCREMENT,
  `username` VARCHAR(100) NULL,
  `email` VARCHAR(50) NULL,
  PRIMARY KEY (`user_id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `LibraryManagement`.`borrowed_books`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `LibraryManagement`.`borrowed_books` (
  `borrow_id` INT NOT NULL AUTO_INCREMENT,
  `book_id` INT NULL,
  `user_id` INT NULL,
  `borrow_date` DATE NOT NULL,
  `return_date` DATE NULL,
  PRIMARY KEY (`borrow_id`),
  INDEX `borrowed_book_id_idx` (`book_id` ASC) VISIBLE,
  INDEX `user_borrowed_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `borrowed_book_id`
    FOREIGN KEY (`book_id`)
    REFERENCES `LibraryManagement`.`books` (`book_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `user_borrowed`
    FOREIGN KEY (`user_id`)
    REFERENCES `LibraryManagement`.`users` (`user_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```

</details>

Also check `p1_diagram` screenshot.

## 2. Fill Schema
### Authors
```sql
INSERT INTO `LibraryManagement`.`authors`
(`author_name`)
VALUES
('George R. R. Martin'),
('John Ronald Reuel Tolkien');
```

### Genres
```sql
INSERT INTO `LibraryManagement`.`genres`
(`genre_name`)
VALUES
('Fantasy');
```

### Books
```sql
INSERT INTO `LibraryManagement`.`books`
(`title`,
`publication_year`,
`author_id`,
`genre_id`)
VALUES
('The Lord of the Rings', 1954, 2, 1),
('A Game of Thrones', 1996, 1, 1);
```

### Users
```sql
INSERT INTO `LibraryManagement`.`users`
(`username`,
`email`)
VALUES
('Volodymyr',
'volodymyr@goit.com');
```

### Borrowed books
```sql
INSERT INTO `LibraryManagement`.`borrowed_books`
(`book_id`,
`user_id`,
`borrow_date`,
`return_date`)
VALUES
(1, 1, '2025-08-03', '2025-08-20'),
(2, 1, '2025-08-01', NULL);
```

Also check `p2_filled_schema` screenshot.


## 3. Joins
### Pivot order details
<details>
<summary>SQL to query some data from all tables</summary>
  
```sql
USE mydb;

SELECT
	orders.id as order_id,
    orders.date as order_date,
    customers.name as customer_name,
    customers.country as customer_country,
    CONCAT(employees.first_name, ' ', employees.last_name) as employee_name,
    shippers.name as shipper_name,
    shippers.phone as shipper_phone,
    products.name as product_name,
    products.price as product_price,
    order_details.quantity as product_quantity,
    suppliers.name as supplier_name,
    suppliers.country as supplier_country,
    categories.name as category_name
FROM orders
	INNER JOIN customers on customers.id = orders.customer_id
    INNER JOIN employees on employees.employee_id = orders.employee_id
    INNER JOIN shippers on shippers.id = orders.shipper_id
    INNER JOIN order_details on order_details.order_id = orders.id
    INNER JOIN products on products.id = order_details.product_id
    INNER JOIN suppliers on suppliers.id = products.supplier_id
    INNER JOIN categories on categories.id = products.category_id
ORDER BY order_id
```
</details>

See also `p3_join_query` screenshot


## 4. Extra tasks
See `p4_` files
