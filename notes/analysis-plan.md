# Analysis plan

| # | Question | Tables | Key columns | Trap from the case |
|---|---|---|---|---|
| 1 | Orders, revenue and ticket per month | orders, order_payments | order_purchase_timestamp, payment_value | more than one payment per order |
| 2 | Customers who buy again | customers, orders | customer_unique_id, customer_id, order_status | customer_id changes with every purchase, so use customer_unique_id + remove canceled orders before counting |
| 3 | Late deliveries by state | customers, orders | customer_state, customer_id, order_delivered_customer_date, order_estimated_delivery_date | connect the two tables through customer_id; late = delivered after the estimated date |
| 4 | Delay vs review score | orders, order_reviews | order_id, order_delivered_customer_date, order_estimated_delivery_date, review_score (I can reuse the query from question 3 to get the late orders) | connect the tables through order_id; group the delay into ranges (on time, 1–3, 4–7, 7+ days); some orders have no review and some may have more than one |
| 5 | Month-over-month growth |  |  |  |
| 6 | Best and worst sellers |  |  |  |
| 7 | Cohorts |  |  |  |
| 8 | Payment types and installments |  |  |  |

## Doubts
-
