# Лабораторна робота 2. Створення складних SQL запитів

## Загальна інформація

**Здобувач освіти:** Остапчук Богдан
**Група:** ІПЗ-31
**Обраний рівень складності:** 2

## Виконання завдань

### Рівень 1

#### 1. З'єднання таблиць

**Завдання 1.1:** INNER JOIN - список товарів з категоріями та постачальниками

```sql
-- Отримання списку товарів з назвами категорій та постачальників
SELECT
    p.product_id,
    p.product_name,
    c.category_name,
    s.company_name AS supplier_name,
    p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY p.product_id;
```

**Результат виконання:**
![Результат 1.1](<screenshots/screen (1).png>)

**Пояснення:** Запит об'єднує три таблиці (`products`, `categories` та `suppliers`) за зовнішніми ключами `category_id` і `supplier_id`. Оскільки використано `INNER JOIN`, у вибірку потрапляють лише ті товари, для яких існують відповідні записи в обох пов'язаних таблицях.



**Завдання 1.2:** LEFT JOIN - клієнти з кількістю замовлень

```sql
-- Виведення всіх клієнтів та кількості їхніх замовлень
SELECT
    cu.customer_id,
    cu.contact_name,
    cu.city,
    COUNT(o.order_id) AS orders_count
FROM customers cu
LEFT JOIN orders o ON cu.customer_id = o.customer_id
GROUP BY cu.customer_id, cu.contact_name, cu.city
ORDER BY orders_count DESC, cu.contact_name;
```

**Результат виконання:**
![Результат 1.2](<screenshots/screen (2).png>)

**Пояснення:** `LEFT JOIN` зберігає в результаті **усі** рядки з лівої таблиці (`customers`), навіть якщо клієнт ще не зробив жодного замовлення (тоді `COUNT(o.order_id)` поверне `0`). На відміну від нього, `INNER JOIN` відкинув би клієнтів без замовлень, показавши лише тих, хто має хоча б один запис у таблиці `orders`.



**Завдання 1.3:** Множинне з'єднання - детальна інформація про замовлення

```sql
-- Детальна інформація про замовлення із залученням 5 таблиць
SELECT
    o.order_id,
    o.order_date,
    o.order_status,
    cu.contact_name AS customer_name,
    e.last_name || ' ' || e.first_name AS employee_name,
    p.product_name,
    oi.quantity,
    oi.unit_price,
    ROUND(oi.quantity * oi.unit_price * (1 - oi.discount), 2) AS line_total
FROM orders o
INNER JOIN customers cu ON o.customer_id = cu.customer_id
LEFT JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
INNER JOIN products p ON oi.product_id = p.product_id
ORDER BY o.order_id, p.product_name;
```

**Результат виконання:**
![Результат 1.3](<screenshots/screen (3).png>)

**Аналіз складності:** Запит має середньо-високу складність через об'єднання 5 таблиць (`orders`, `customers`, `employees`, `order_items`, `products`) та обчислення суми позиції зі знижкою. Спочатку до замовлень приєднуються дані клієнта (`customers`) і відповідального співробітника (`employees` через `LEFT JOIN`, щоб не втратити замовлення без призначеного менеджера), далі — позиції замовлення (`order_items`) і назви товарів (`products`).



#### 2. Агрегатні функції

**Завдання 2.1:** Статистика товарів за категоріями

```sql
-- Агрегована статистика цін і кількості товарів за категоріями
SELECT
    category_id,
    COUNT(*) AS products_count,
    ROUND(AVG(unit_price), 2) AS avg_price,
    MIN(unit_price) AS min_price,
    MAX(unit_price) AS max_price
FROM products
GROUP BY category_id
ORDER BY category_id;
```

**Результат виконання:**
![Результат 2.1](<screenshots/screen (4).png>)

**Завдання 2.2:** Продажі за регіонами з використанням HAVING

```sql
-- Сума продажів за регіонами клієнтів з фільтрацією через HAVING
SELECT
    r.region_name,
    COUNT(DISTINCT o.order_id) AS orders_count,
    ROUND(SUM(oi.quantity * oi.unit_price * (1 - oi.discount)), 2) AS total_sales
FROM regions r
INNER JOIN customers cu ON r.region_id = cu.region_id
INNER JOIN orders o ON cu.customer_id = o.customer_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY r.region_id, r.region_name
HAVING SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) > 50000
ORDER BY total_sales DESC;
```

**Результат виконання:**
![Результат 2.2](<screenshots/screen (5).png>)

**Завдання 2.3:** Постачальники з кількістю товарів більше 2

```sql
-- Постачальники, які постачають понад 2 товари
SELECT
    s.supplier_id,
    s.company_name,
    COUNT(p.product_id) AS products_count
FROM suppliers s
INNER JOIN products p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name
HAVING COUNT(p.product_id) > 2
ORDER BY products_count DESC, s.company_name;
```

**Результат виконання:**
![Результат 2.3](<screenshots/screen (6).png>)



#### 3. Базові підзапити

**Завдання 3.1:** Товари з ціною вище середньої по категорії

```sql
-- Товари, ціна яких вища за середню в межах своєї категорії
SELECT
    p.product_id,
    p.product_name,
    p.category_id,
    p.unit_price
FROM products p
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
)
ORDER BY p.category_id, p.unit_price DESC;
```

**Результат виконання:**
![Результат 3.1](<screenshots/screen (7).png>)

**Завдання 3.2:** Клієнти з замовленнями у 2024 році

```sql
-- Клієнти, які оформлювали замовлення у 2024 році
SELECT
    customer_id,
    contact_name,
    city,
    email
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id
    FROM orders
    WHERE EXTRACT(YEAR FROM order_date) = 2024
)
ORDER BY contact_name;
```

**Результат виконання:**
![Результат 3.2](<screenshots/screen (8).png>)

**Завдання 3.3:** Товари з загальною кількістю продажів

```sql
-- Товари із загальною проданою кількістю через підзапит у SELECT
SELECT
    p.product_id,
    p.product_name,
    p.unit_price,
    COALESCE((
        SELECT SUM(oi.quantity)
        FROM order_items oi
        WHERE oi.product_id = p.product_id
    ), 0) AS total_sold_quantity
FROM products p
ORDER BY total_sold_quantity DESC, p.product_id;
```

**Результат виконання:**
![Результат 3.3](<screenshots/screen (9).png>)



### Рівень 2

#### 4. Складні з'єднання

**Завдання 4.1:** RIGHT JOIN - аналіз категорій та товарів

```sql
-- Аналіз категорій і товарів за допомогою RIGHT JOIN
SELECT
    c.category_id,
    c.category_name,
    COUNT(p.product_id) AS products_count,
    COALESCE(SUM(p.units_in_stock), 0) AS total_stock
FROM products p
RIGHT JOIN categories c ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY c.category_id;
```

**Результат виконання:**
![Результат 4.1 - частина 1](<screenshots/screen (10).png>)

![Результат 4.1 - частина 2](<screenshots/screen (11).png>)

**Завдання 4.2:** Self-join - співробітники та керівники

```sql
-- Ієрархія співробітників та їхніх безпосередніх керівників (Self-join)
SELECT
    e.employee_id,
    e.last_name || ' ' || e.first_name AS employee_name,
    e.title AS employee_title,
    COALESCE(m.last_name || ' ' || m.first_name, 'Немає керівника') AS manager_name
FROM employees e
LEFT JOIN employees m ON e.reports_to = m.employee_id
ORDER BY e.employee_id;
```

**Результат виконання:**
![Результат 4.2 - частина 1](<screenshots/screen (12).png>)

![Результат 4.2 - частина 2](<screenshots/screen (13).png>)



## Аналіз продуктивності

### Дослідження планів виконання

**Найповільніший запит:**
```sql
-- Запит з множинним з'єднанням та агрегацією по позиціях замовлень
SELECT
    cu.city,
    c.category_name,
    COUNT(o.order_id) AS orders_count,
    SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) AS total_amount
FROM customers cu
JOIN orders o ON cu.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories c ON p.category_id = c.category_id
GROUP BY cu.city, c.category_name
ORDER BY total_amount DESC;
```

**План виконання (EXPLAIN ANALYZE):**
![План виконання EXPLAIN ANALYZE](<screenshots/screen (14).png>)

**Запропоновані оптимізації:**
1. Використання індексів за зовнішніми ключами та полями групування/фільтрації для зменшення повного сканування таблиць (`Seq Scan`).
2. Вибірка лише необхідних стовпців замість зайвих даних та попередня агрегація для важких аналітичних звітів.
3. Актуалізація статистики планувальника (`ANALYZE`) після масового завантаження чи оновлення даних.

#### 5. Віконні функції

**Завдання 5.1:** Ранжування товарів за ціною в категоріях

```sql
-- Ранжування товарів за ціною всередині кожної категорії
SELECT
    product_id,
    product_name,
    category_id,
    unit_price,
    ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY unit_price DESC) AS row_num,
    RANK() OVER (PARTITION BY category_id ORDER BY unit_price DESC) AS price_rank,
    DENSE_RANK() OVER (PARTITION BY category_id ORDER BY unit_price DESC) AS dense_price_rank
FROM products
ORDER BY category_id, unit_price DESC;
```

**Результат виконання:**
![Результат 5.1 - частина 1](<screenshots/screen (15).png>)

![Результат 5.1 - частина 2](<screenshots/screen (16).png>)

**Завдання 5.2:** Порівняння замовлень з попередніми датами

```sql
-- Порівняння дати та суми доставки замовлення з попереднім і наступним замовленням
SELECT
    order_id,
    customer_id,
    order_date,
    LAG(order_date) OVER (ORDER BY order_date, order_id) AS prev_order_date,
    LEAD(order_date) OVER (ORDER BY order_date, order_id) AS next_order_date,
    freight,
    LAG(freight) OVER (ORDER BY order_date, order_id) AS prev_freight
FROM orders
ORDER BY order_date, order_id;
```

**Результат виконання:**
![Результат 5.2 - частина 1](<screenshots/screen (17).png>)

![Результат 5.2 - частина 2](<screenshots/screen (18).png>)

### Створені індекси

**Індекс 1:**
```sql
-- Індекс для прискорення пошуку та групування замовлень за датою
CREATE INDEX idx_orders_order_date ON orders(order_date);
```
**Обґрунтування:** Допомагає швидше виконувати вибірки, фільтрацію за періодами та сортування замовлень за `order_date`.

**Індекс 2:**
```sql
-- Індекс для прискорення з'єднань та пошуку товарів за категорією
CREATE INDEX idx_products_category_id ON products(category_id);
```
**Обґрунтування:** Прискорює `JOIN` між `products` і `categories`, а також групування товарів у межах `category_id`.



## Висновки

**Самооцінка**: 4 (добре)

**Обгрунтування**: У ході лабораторної роботи закріплено навички створення складних SQL-запитів у PostgreSQL на базі «ТехноМарт» у Supabase: виконано завдання з різних типів з'єднань (`INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, self-join, множинні з'єднання), агрегатних функцій із `GROUP BY` і `HAVING`, а також базових підзапитів і аналізу запитів. Завдання 6 не виконувались, тому оцінюю роботу на 4.