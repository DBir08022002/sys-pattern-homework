### Домашнее задание к занятию "Расширенные возможности SQL" - `Бирюков Данила`

База данных: `sakila` (MySQL 8.0).

---

### Задание 1

Одним запросом получил информацию о магазине, в котором обслуживается более 300 покупателей: фамилию и имя сотрудника, город и количество покупателей.

```sql
SELECT s.last_name           AS 'Familia',
       s.first_name          AS 'Imya',
       ci.city               AS 'Gorod',
       COUNT(cu.customer_id) AS 'Pokupateley'
FROM   store    st
JOIN   staff    s   ON s.store_id   = st.store_id
JOIN   address  a   ON a.address_id = st.address_id
JOIN   city     ci  ON ci.city_id   = a.city_id
JOIN   customer cu  ON cu.store_id  = st.store_id
GROUP  BY st.store_id, s.staff_id, s.last_name, s.first_name, ci.city
HAVING COUNT(cu.customer_id) > 300;
```

Магазин соединяю с сотрудником, адресом и городом, а также с закреплёнными за магазином покупателями. Группирую по магазину и оставляю только те группы, где покупателей больше 300. Фильтр по агрегатной функции возможен только в `HAVING`, так как `COUNT()` считается уже после группировки.

Результат: магазин в городе Lethbridge, сотрудник Mike Hillyer, 326 покупателей. Второй магазин условие не прошёл — в нём 273 покупателя.

![Задание 1](img/task1.png)

---

### Задание 2

Определил количество фильмов, длительность которых больше средней длительности всех фильмов в базе.

```sql
SELECT COUNT(*) AS 'Filmov_dlysche_srednego'
FROM   film
WHERE  length > (SELECT AVG(length) FROM film);
```

Используется вложенный запрос-скаляр: подзапрос в `WHERE` сначала вычисляет одно число — среднюю длительность по всем фильмам, — а внешний запрос считает строки, где `length` больше этого значения.

Результат: 867 фильмов при средней длительности 115.27 минуты.

![Задание 2](img/task2.png)

Тот же запрос через оконную функцию:

```sql
SELECT COUNT(*) AS 'Filmov_dlysche_srednego'
FROM (
    SELECT length, AVG(length) OVER () AS avg_len
    FROM   film
) AS f
WHERE f.length > f.avg_len;
```

---

### Задание 3

Определил месяц с максимальной суммой платежей и количество аренд за этот месяц.

```sql
WITH pay AS (
    SELECT DATE_FORMAT(payment_date, '%Y-%m') AS month,
           SUM(amount)                         AS total_amount
    FROM   payment
    GROUP  BY month
),
rent AS (
    SELECT DATE_FORMAT(rental_date, '%Y-%m') AS month,
           COUNT(*)                          AS rentals
    FROM   rental
    GROUP  BY month
)
SELECT pay.month        AS 'Mesyac',
       pay.total_amount AS 'Summa_platezhey',
       rent.rentals     AS 'Kolichestvo_aren'
FROM   pay
LEFT JOIN rent USING (month)
ORDER  BY pay.total_amount DESC
LIMIT  1;
```

Агрегаты считаю раздельно для каждой таблицы и только потом соединяю по месяцу. Если соединить `payment` и `rental` напрямую по месяцу, внутри месяца получится декартово произведение: каждый платёж умножится на количество аренд, и сумма окажется кратно больше реальной.

Результат: июль 2005, сумма платежей 28368.91, количество аренд 6709.

![Задание 3](img/task3.png)
