# Analysis plan

| # | Question | Tables | Key columns | Trap from the case |
|---|---|---|---|---|
| 1 | Orders, revenue and ticket per month | orders, order_payments | purchase date, payment value | more than one payment per order |
| 2 | Customers who buy again | customers | customer_unique_id | there is also customer_id that changes per purchase |
| 3 | Late deliveries by state | customers, orders_dataset | customer_state, customer_id, order_delivered_carrier_date and order_delivered customer_date | how to correlate the data from two different tables |
| 4 | Delay vs review score | orders, order_reviews| order_delivered_carrier_date, order_delivered customer_date (I can just recode the last question to pull the delayed data), review_score | create a way of metrifying this score, how much the delay impacts in the review and other criterias + how to put these data together |
| 5 | Month-over-month growth |  |  |  |
| 6 | Best and worst sellers |  |  |  |
| 7 | Cohorts |  |  |  |
| 8 | Payment types and installments |  |  |  |

## Doubts
-
