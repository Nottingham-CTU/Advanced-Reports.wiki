Additional guidance for instrument queries.

## Count rows in a group

When using the grouping feature of instrument queries, you can output a count for each group by using the *sum* function with a column logic of `1`.

![](images/instq_count.png)

## Limit rows to user's DAG

The following logic can be added to the condition so that users will only see rows in their DAG (change `form_name` to an instrument/alias in the report).<br>
Users not assigned to a DAG will see all rows.

`([user-dag-name] = '' or [demographics][redcap_data_access_group] = [user-dag-name])`