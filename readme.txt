DROP DATABASE IF EXISTS mybank;
CREATE DATABASE mybank;
USE mybank;

CREATE TABLE admin (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(50) UNIQUE,
    username VARCHAR(50) UNIQUE,
    password VARCHAR(50) NOT NULL
);

INSERT INTO admin (email, username, password)
VALUES ('admin@gmail.com', 'admin', 'admin123');

CREATE TABLE customers (
    accno BIGINT PRIMARY KEY,
    name VARCHAR(50),
    mobile BIGINT,
    email VARCHAR(50) UNIQUE,
    password VARCHAR(50),
    balance DOUBLE DEFAULT 0
);

CREATE TABLE transactions (
    tid INT AUTO_INCREMENT PRIMARY KEY,
    accno BIGINT,
    type VARCHAR(30),
    amount DOUBLE,
    balance DOUBLE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (accno)
        REFERENCES customers (accno)
        ON DELETE CASCADE
);
