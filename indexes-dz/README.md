# Домашнее задание к занятию "Индексы" - Кучин Виталий



### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в чате учебной группы и/или в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1
1) SELECT ROUND(100.0 * SUM(index_length) / SUM(data_length + index_length), 2) AS index_to_total_ratio_percent FROM information_schema.tables 
WHERE table_schema = DATABASE() AND table_type = 'BASE TABLE';   
2) В системной таблице information_schema.tables MySQL содержатся метаданные всех таблиц.     
   SUM(index_length)               -общий размер всех индексов
   SUM(data_length)                -общий размер данных таблиц  
   SUM(data_length + index_length) -общий размер БД  
   100.0 * индексы / всего         - процентное отношение и округление до 2-х знаков



Скриншоты.  
![Задание 1. Скриншот 1](screenshots/scr1_1.png)  

### Задание 2

1) EXPLAIN ANALYZE SELECT DISTINCT CONCAT(c.last_name, ' ', c.first_name), SUM(p.amount) OVER (partition by c.customer_id, f.title) FROM payment p, rental r, customer c, inventory i, film f WHERE date(p.payment_date) = '2005-07-30' AND p.payment_date = r.rental_date AND r.customer_id = c.customer_id AND i.inventory_id = r.inventory_id;
2)
| # | Проблема                       | Доказательство                  | Влияние                    |
| - | ------------------------------ | ------------------------------- | -------------------------- |
| 1 | FROM p,r,c,i,f                 | Inner hash join (no condition)  | ДЕКАРТОВО 16K×1K=16M строк |
| 2 | DATE(p.payment_date)           | cast(p.payment_date as date)    | Нет индекса! Полный скан |
| 3 | p.payment_date = r.rental_date | НЕПРАВИЛЬНЫЙ JOIN!            | Логическая ошибка          |
| 4 | DISTINCT + WINDOW              | Temporary table + deduplication | 4GB+ временных таблиц      |
| 5 | Sort 642K строк                | Sort: c.customer_id, f.title    | 1.6 сек сортировки         |

3)EXPLAIN ANALYZE SELECT CONCAT(c.last_name, ' ', c.first_name) AS customer_name, SUM(p.amount) AS total_amount FROM payment p JOIN rental r ON p.rental_id = r.rental_id JOIN customer c ON r.customer_id = c.customer_id JOIN inventory i ON r.inventory_id = i.inventory_id JOIN film f ON i.film_id = f.film_id WHERE p.payment_date >= '2005-07-30 00:00:00' AND p.payment_date <'2005-07-31 00:00:00' GROUP BY c.customer_id, c.first_name, c.last_name, f.title ORDER BY total_amount DESC;  
4)  
Сравнение запросов.  
| # | Метрика          | Исходный      | Оптимизированный | Ускорение |
| - | ---------------- | ------------- | ---------------- | --------- |
| 1 | Время выполнения | 4.11 сек      | 0.04 сек         | 100x      |
| 2 | Обработано строк | 642,000       | 634              | 1014x     |
| 3 | Temp таблицы     | Да (огромные) | Да (минимальные) | OK        |
| 4 | Сортировка       | 1.6 сек       | 0.04 сек         | 40x       |
| 5 | Table Scan       | payment (16K) | payment (16K)    | NOT!      |  


![Задание 2. Скриншот 1](screenshots/scr2_1.png)  
![Задание 2. Скриншот 2](screenshots/scr2_2.png)
![Задание 2. Скриншот 3](screenshots/scr2_3.png)
![Задание 2. Скриншот 4](screenshots/scr2_4.png)    

### Задание 3*

Индексы PostgreSQL, которых нет в MySQL:

| Тип индекса                      | Описание                                                | Зачем нужен                            |
| -------------------------------- | ------------------------------------------------------- | -------------------------------------- |
| GIN (Generalized Inverted Index) | Для массивов, JSONB, full-text search (tsvector)        | Массовые операции @@, @>, &&           |
| GiST (Generalized Search Tree)   | Геометрия, полнотекстовый поиск, NoSQL-подобные запросы | Пространственные данные, триграммы     |
| SP-GiST (Space-Partitioned GiST) | Кластеризованные данные (квадродеревья, kd-деревья)     | GPS координаты, иерархии               |
| BRIN (Block Range INdex)         | Для очень больших отсортированных таблиц                | Архивы, timeseries (1% размера данных) |
| Bloom                            | Пробабилистический фильтр (false positives)             | Масштабные JOIN'ы, много колонок       |

***Эти индексы делают PostgreSQL лидером для сложных запросов и больших данных ***  

