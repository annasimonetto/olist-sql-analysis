# Analysis plan

| # | Question | Tables | Key columns | Trap from the case |
|---|---|---|---|---|
| 1 | Orders, revenue and ticket per month | orders, order_payments | order_purchase_timestamp, payment_value | more than one payment per order |
| 2 | Customers who buy again | customers, orders | customer_unique_id, customer_id, order_status | customer_id changes with every purchase, so use customer_unique_id + remove canceled orders before counting |
| 3 | Late deliveries by state | customers, orders | customer_state, customer_id, order_delivered_customer_date, order_estimated_delivery_date | connect the two tables through customer_id; late = delivered after the estimated date |
| 4 | Delay vs review score | orders, order_reviews | order_id, order_delivered_customer_date, order_estimated_delivery_date, review_score (I can reuse the query from question 3 to get the late orders) | connect the tables through order_id; group the delay into ranges (on time, 1–3, 4–7, 7+ days); some orders have no review and some may have more than one |
| 5 | Month-over-month growth | orders, order_reviews | order_purchase_timestamp, order_status, order_id (in both), review_score, review_comment_message | first, consider only delivered purchases + it would be nice to use the reviews to check the progress not only in quantity but also in quality, and decide what's best to do; maybe also some cleaning of the review text, because people sometimes say something is amazing and give 1 star; also filter the time range to make sure I only get complete months |
| 6 | Best and worst sellers | sellers, order_reviews, order_items | seller_id, price, review_score | i would need a count distinct to make sure im getting different ids of order, put the limit at 10 for order by at asc and desc and also choose a minimum of 30 orders for that seller so it's an accurate analysis |
| 7 | Cohorts | orders, customers | order_purchase_timestamp, order_status, customer_id | use the column customer_unique_id and compare it with customer_id somehow |
| 8 | Payment types and installments | order_payments | payment_type, payment_installments, payment_value | I would have to do a SELECT COUNT here to know the numbers, and also check the numbers when there is more than 1 installment and compare them with upfront payments |

## Doubts
-
