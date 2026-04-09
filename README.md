USE shopdb;

SELECT 
    order_id,
    product_id,
    quantity,
    (
        SELECT customer_id 
        FROM orders 
        WHERE orders.id = order_details.order_id
    ) AS customer_id
FROM order_details;

SELECT *
FROM order_details
WHERE order_id IN (
    SELECT id 
    FROM orders 
    WHERE shipper_id = 3
);

SELECT 
    order_id,
    AVG(quantity) AS avg_quantity
FROM (
    SELECT * 
    FROM order_details 
    WHERE quantity > 10
) AS temp
GROUP BY order_id;
WITH temp AS (
    SELECT * 
    FROM order_details 
    WHERE quantity > 10
)
SELECT 
    order_id,
    AVG(quantity) AS avg_quantity
FROM temp
GROUP BY order_id;

SELECT 
    quantity,
    divide_values(quantity, 2) AS result
FROM order_details;
