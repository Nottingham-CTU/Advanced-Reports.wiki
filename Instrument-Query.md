Additional guidance for instrument queries.

## Count rows in a group

When using the grouping feature of instrument queries, you can output a count for each group by using the *sum* function with a column logic of `1`.

![](images/instq_count.png)

## Limit rows to user's DAG

The following logic can be added to the condition so that users will only see rows in their DAG (change `form_name` to an instrument/alias in the report).<br>
Users not assigned to a DAG will see all rows.

`([user-dag-name] = '' or [form_name][redcap_data_access_group] = [user-dag-name])`

## Link to instrument page

Enter the following logic for a column to link to the instrument page. Change `form_name` to an instrument/alias in the report, and change `record_id` to the record ID field name if different (or replace `[form_name][record_id]` with other text/data). To link to a survey page, replace `redcap_form_url` with `redcap_survey_url`.

`concat('<a href="',[form_name][redcap_form_url],'">',[form_name][record_id],'</a>')`

## Link to record home

Enter the following logic for a column to link to the record home page. Change `form_name` to an instrument/alias in the report, and change `record_id` to the record ID field name if different. If you are using multiple arms, change `arm=1` to a different number if you want to link to a different arm.

`concat('<a href="',[redcap-version-url],'DataEntry/record_home.php?pid=',[project-id],'&arm=1&id=',[form_name][record_id],'">',[form_name][record_id],'</a>')`