Садюхина А.А. ПРИ-О-23/1 
Задание 5
Создание БД и заполнение данными:
CREATE TABLE users (
    user_id        SERIAL PRIMARY KEY,
    full_name      VARCHAR(100) NOT NULL,
    email          VARCHAR(150) UNIQUE NOT NULL,
    phone          VARCHAR(20),
    registration_date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE hotels (
    hotel_id       SERIAL PRIMARY KEY,
    hotel_name     VARCHAR(150) NOT NULL,
    city           VARCHAR(100) NOT NULL,
    star_rating    SMALLINT CHECK (star_rating BETWEEN 1 AND 5),
    provider_name  VARCHAR(100)
);

CREATE TABLE bookings (
    booking_id     SERIAL PRIMARY KEY,
    user_id        INT REFERENCES users(user_id) ON DELETE CASCADE,
    hotel_id       INT REFERENCES hotels(hotel_id) ON DELETE CASCADE,
    check_in_date  DATE NOT NULL,
    check_out_date DATE NOT NULL,
    total_price    NUMERIC(10,2) NOT NULL,
    status         VARCHAR(20) DEFAULT 'confirmed',
    created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE payments (
    payment_id     SERIAL PRIMARY KEY,
    booking_id     INT REFERENCES bookings(booking_id) ON DELETE CASCADE,
    amount         NUMERIC(10,2) NOT NULL,
    payment_method VARCHAR(30),
    status         VARCHAR(20) DEFAULT 'success',
    paid_at        TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (full_name, email, phone) VALUES
('Анастасия Садюхина', 'anastasia@example.com', '+79001112233'),
('Иван Петров',       'ivan@example.com',      '+79004445566'),
('Мария Сидорова',    'maria@example.com',     '+79007778899'),
('Алексей Иванов',    'alex@example.com',      '+79001234567'),
('Елена Синицына',     'elena@example.com',     '+79009876543');

INSERT INTO hotels (hotel_name, city, star_rating, provider_name) VALUES
('Moscow Marriott',      'Москва',   5, 'Booking.com'),
('Hilton Garden Inn',    'Санкт-Петербург', 4, 'Ostrovok'),
('Ibis Moscow',          'Москва',   3, 'Booking.com'),
('Radisson Blu',         'Сочи',     4, 'Яндекс Путешествия'),
('Four Seasons',         'Санкт-Петербург', 5, 'Booking.com');

INSERT INTO bookings (user_id, hotel_id, check_in_date, check_out_date, total_price, status) VALUES
(1, 1, '2026-12-01', '2026-12-05', 45000.00, 'confirmed'),
(1, 3, '2026-11-15', '2026-11-18', 12000.00, 'confirmed'),
(2, 2, '2026-12-10', '2026-12-15', 38000.00, 'confirmed'),
(3, 4, '2026-12-20', '2026-12-27', 56000.00, 'pending'),
(4, 5, '2026-11-25', '2026-11-28', 90000.00, 'confirmed'),
(5, 1, '2026-12-01', '2026-12-03', 22000.00, 'cancelled'),
(2, 3, '2026-11-20', '2026-11-22', 8000.00,  'confirmed');

INSERT INTO payments (booking_id, amount, payment_method, status) VALUES
(1, 45000.00, 'card',      'success'),
(2, 12000.00, 'card',      'success'),
(3, 38000.00, 'card',      'success'),
(4, 28000.00, 'card',      'pending'),   -- предоплата 50%
(5, 90000.00, 'card',      'success'),
(6, 0.00,     'card',      'refunded'),  -- возврат
(7, 8000.00,  'hotel',     'success');   -- оплата в отеле
CREATE TABLE users (
    user_id        SERIAL PRIMARY KEY,
    full_name      VARCHAR(100) NOT NULL,
    email          VARCHAR(150) UNIQUE NOT NULL,
    phone          VARCHAR(20),
    registration_date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE hotels (
    hotel_id       SERIAL PRIMARY KEY,
    hotel_name     VARCHAR(150) NOT NULL,
    city           VARCHAR(100) NOT NULL,
    star_rating    SMALLINT CHECK (star_rating BETWEEN 1 AND 5),
    provider_name  VARCHAR(100)
);

CREATE TABLE bookings (
    booking_id     SERIAL PRIMARY KEY,
    user_id        INT REFERENCES users(user_id) ON DELETE CASCADE,
    hotel_id       INT REFERENCES hotels(hotel_id) ON DELETE CASCADE,
    check_in_date  DATE NOT NULL,
    check_out_date DATE NOT NULL,
    total_price    NUMERIC(10,2) NOT NULL,
    status         VARCHAR(20) DEFAULT 'confirmed',
    created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE payments (
    payment_id     SERIAL PRIMARY KEY,
    booking_id     INT REFERENCES bookings(booking_id) ON DELETE CASCADE,
    amount         NUMERIC(10,2) NOT NULL,
    payment_method VARCHAR(30),
    status         VARCHAR(20) DEFAULT 'success',
    paid_at        TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (full_name, email, phone) VALUES
('Анастасия Садюхина', 'anastasia@example.com', '+79001112233'),
('Иван Петров',       'ivan@example.com',      '+79004445566'),
('Мария Сидорова',    'maria@example.com',     '+79007778899'),
('Алексей Иванов',    'alex@example.com',      '+79001234567'),
('Елена Синицына',     'elena@example.com',     '+79009876543');

INSERT INTO hotels (hotel_name, city, star_rating, provider_name) VALUES
('Moscow Marriott',      'Москва',   5, 'Booking.com'),
('Hilton Garden Inn',    'Санкт-Петербург', 4, 'Ostrovok'),
('Ibis Moscow',          'Москва',   3, 'Booking.com'),
('Radisson Blu',         'Сочи',     4, 'Яндекс Путешествия'),
('Four Seasons',         'Санкт-Петербург', 5, 'Booking.com');

INSERT INTO bookings (user_id, hotel_id, check_in_date, check_out_date, total_price, status) VALUES
(1, 1, '2026-12-01', '2026-12-05', 45000.00, 'confirmed'),
(1, 3, '2026-11-15', '2026-11-18', 12000.00, 'confirmed'),
(2, 2, '2026-12-10', '2026-12-15', 38000.00, 'confirmed'),
(3, 4, '2026-12-20', '2026-12-27', 56000.00, 'pending'),
(4, 5, '2026-11-25', '2026-11-28', 90000.00, 'confirmed'),
(5, 1, '2026-12-01', '2026-12-03', 22000.00, 'cancelled'),
(2, 3, '2026-11-20', '2026-11-22', 8000.00,  'confirmed');

INSERT INTO payments (booking_id, amount, payment_method, status) VALUES
(1, 45000.00, 'card',      'success'),
(2, 12000.00, 'card',      'success'),
(3, 38000.00, 'card',      'success'),
(4, 28000.00, 'card',      'pending'),   -- предоплата 50%
(5, 90000.00, 'card',      'success'),
(6, 0.00,     'card',      'refunded'),  -- возврат
(7, 8000.00,  'hotel',     'success');   -- оплата в отеле

CREATE TABLE users (
    user_id        SERIAL PRIMARY KEY,
    full_name      VARCHAR(100) NOT NULL,
    email          VARCHAR(150) UNIQUE NOT NULL,
    phone          VARCHAR(20),
    registration_date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE hotels (
    hotel_id       SERIAL PRIMARY KEY,
    hotel_name     VARCHAR(150) NOT NULL,
    city           VARCHAR(100) NOT NULL,
    star_rating    SMALLINT CHECK (star_rating BETWEEN 1 AND 5),
    provider_name  VARCHAR(100)
);

CREATE TABLE bookings (
    booking_id     SERIAL PRIMARY KEY,
    user_id        INT REFERENCES users(user_id) ON DELETE CASCADE,
    hotel_id       INT REFERENCES hotels(hotel_id) ON DELETE CASCADE,
    check_in_date  DATE NOT NULL,
    check_out_date DATE NOT NULL,
    total_price    NUMERIC(10,2) NOT NULL,
    status         VARCHAR(20) DEFAULT 'confirmed',
    created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE payments (
    payment_id     SERIAL PRIMARY KEY,
    booking_id     INT REFERENCES bookings(booking_id) ON DELETE CASCADE,
    amount         NUMERIC(10,2) NOT NULL,
    payment_method VARCHAR(30),
    status         VARCHAR(20) DEFAULT 'success',
    paid_at        TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (full_name, email, phone) VALUES
('Анастасия Садюхина', 'anastasia@example.com', '+79001112233'),
('Иван Петров',       'ivan@example.com',      '+79004445566'),
('Мария Сидорова',    'maria@example.com',     '+79007778899'),
('Алексей Иванов',    'alex@example.com',      '+79001234567'),
('Елена Синицына',     'elena@example.com',     '+79009876543');

INSERT INTO hotels (hotel_name, city, star_rating, provider_name) VALUES
('Moscow Marriott',      'Москва',   5, 'Booking.com'),
('Hilton Garden Inn',    'Санкт-Петербург', 4, 'Ostrovok'),
('Ibis Moscow',          'Москва',   3, 'Booking.com'),
('Radisson Blu',         'Сочи',     4, 'Яндекс Путешествия'),
('Four Seasons',         'Санкт-Петербург', 5, 'Booking.com');

INSERT INTO bookings (user_id, hotel_id, check_in_date, check_out_date, total_price, status) VALUES
(1, 1, '2026-12-01', '2026-12-05', 45000.00, 'confirmed'),
(1, 3, '2026-11-15', '2026-11-18', 12000.00, 'confirmed'),
(2, 2, '2026-12-10', '2026-12-15', 38000.00, 'confirmed'),
(3, 4, '2026-12-20', '2026-12-27', 56000.00, 'pending'),
(4, 5, '2026-11-25', '2026-11-28', 90000.00, 'confirmed'),
(5, 1, '2026-12-01', '2026-12-03', 22000.00, 'cancelled'),
(2, 3, '2026-11-20', '2026-11-22', 8000.00,  'confirmed');

INSERT INTO payments (booking_id, amount, payment_method, status) VALUES
(1, 45000.00, 'card',      'success'),
(2, 12000.00, 'card',      'success'),
(3, 38000.00, 'card',      'success'),
(4, 28000.00, 'card',      'pending'),   -- предоплата 50%
(5, 90000.00, 'card',      'success'),
(6, 0.00,     'card',      'refunded'),  -- возврат
(7, 8000.00,  'hotel',     'success');   -- оплата в отеле

![](screen1.jpg)
![](screen2.jpg)
![](screen3.jpg)
![](screen4.jpg)
![](screen5.jpg)

Создание запросов:
Запрос 1. Агрегатная функция
Задание: Посчитать общую сумму всех успешных платежей.
 SELECT 
       SUM(amount) AS total_revenue,
       COUNT(*)    AS payments_count,
       AVG(amount) AS avg_payment
   FROM payments
   WHERE status = 'success';
![Запрос1](screen6.jpg)

Запрос 2. JOIN между тремя таблицами
Задание: Вывести имя пользователя, название отеля и сумму бронирования для всех подтверждённых броней.
SELECT 
    u.full_name,
    h.hotel_name,
    h.city,
    b.total_price,
    b.check_in_date
FROM users u
JOIN bookings b ON u.user_id = b.user_id
JOIN hotels   h ON b.hotel_id = h.hotel_id
WHERE b.status = 'confirmed'
ORDER BY b.check_in_date;
![Запрос2](screen7.jpg)

Запрос 3. Оператор GROUP BY
Задание: Посчитать количество бронирований и среднюю цену по каждому городу.
SELECT 
    h.city,
    COUNT(b.booking_id)  AS bookings_count,
    ROUND(AVG(b.total_price), 2) AS avg_price
FROM hotels h
JOIN bookings b ON h.hotel_id = b.hotel_id
GROUP BY h.city
ORDER BY bookings_count DESC;
![Запрос3](screen8.jpg)

Запрос 4. Вложенный запрос (подзапрос)
Задание: Найти пользователей, которые бронировали отели дороже среднего по всем бронированиям.
SELECT 
    u.full_name,
    u.email,
    b.total_price
FROM users u
JOIN bookings b ON u.user_id = b.user_id
WHERE b.total_price > (
    SELECT AVG(total_price) 
    FROM bookings
)
ORDER BY b.total_price DESC;
1[Запрос4](screen9.jpg)

Запрос 5. Условный оператор (CASE)
Задание: Вывести статус платежа на русском языке с категоризацией суммы.
SELECT 
    p.payment_id,
    b.booking_id,
    u.full_name,
    p.amount,
    p.payment_method,
    CASE 
        WHEN p.status = 'success'  THEN 'Оплачено'
        WHEN p.status = 'pending'  THEN 'Ожидает оплаты'
        WHEN p.status = 'refunded' THEN 'Возврат'
        ELSE 'Неизвестно'
    END AS payment_status_ru,
    CASE 
        WHEN p.amount < 10000  THEN 'Эконом'
        WHEN p.amount < 50000  THEN 'Стандарт'
        ELSE 'Премиум'
    END AS price_category
FROM payments p
JOIN bookings b ON p.booking_id = b.booking_id
JOIN users u    ON b.user_id = u.user_id
ORDER BY p.amount DESC;
![Запрос5](screen10.jpg)