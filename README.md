## Домашнее задание к занятию «`Индексы`» - ` Игонин В.А.`

# Задание 1

Напишите запрос к учебной базе данных, который вернёт процентное отношение общего размера всех индексов к общему размеру всех таблиц.

# Решение 1

![alt text](https://github.com/Sayward-k8/sdb-hw-12-05/blob/main/img/1.png)

# Задание 2

Выполните explain analyze следующего запроса:
```sql
select distinct concat(c.last_name, ' ', c.first_name), sum(p.amount) over (partition by c.customer_id, f.title)
from payment p, rental r, customer c, inventory i, film f
where date(p.payment_date) = '2005-07-30' and p.payment_date = r.rental_date and r.customer_id = c.customer_id and i.inventory_id = r.inventory_id
```
- перечислите узкие места;
- оптимизируйте запрос: внесите корректировки по использованию операторов, при необходимости добавьте индексы.

# Решение 2

  - Убрал избыточные запросы к таблицам inventory i, film f
  - Сделал индексы
```sql
CREATE INDEX idx_payment_date ON payment(payment_date);
CREATE INDEX idx_rental_customer_date ON rental(customer_id, rental_date);
```
  - И использовал INNER JOIN для получения соответствующих записей в обеих таблицах

![alt text](https://github.com/Sayward-k8/sdb-hw-12-05/blob/main/img/2.png)

# Задание 3*

Самостоятельно изучите, какие типы индексов используются в PostgreSQL. Перечислите те индексы, которые используются в PostgreSQL, а в MySQL — нет.

*Приведите ответ в свободной форме.*

# Решение 3

**Типы индексов в PostgreSQL:**

*Общие:*
  - B-tree (дерево) — для сортировки, сравнений, диапазонов
  - Hash — для точного равенства (=)

**Уникальные для PostgreSQL:**
  - GIN (Generalized Inverted Index) — массивы, полнотекст, JSONB
  - GiST (Generalized Search Tree) — геоданные, полнотекст, IP-адреса
  - SP-GiST — для нерегулярных структур данных
  - BRIN — для больших упорядоченных таблиц (хранит диапазоны блоков)
  - Bloom — многоколоночная фильтрация по наличию значений
  - Expression indexes — индексы по выражениям без виртуальных колонок
  - Partial indexes — индексы только для части строк (с WHERE)
  - Covering indexes (INCLUDE) — добавочные колонки без сортировки

**Типы индексов в MySQL:**

*Общие:* 
  - B-tree — основной тип
  - Hash — только для MEMORY таблиц, транзакционно не безопасен

**Уникальные для MySQL:**
  - R-tree (SPATIAL) — только для геоданных (MyISAM, InnoDB)
  - FULLTEXT — специализированный полнотекстовый поиск (MyISAM, InnoDB)
  - Prefix indexes — индексы по части строки (первые N символов)
  - Descending indexes — явное указание направления (с MySQL 8.0)


