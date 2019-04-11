# Joins

### Fields used in joins
It can be the case that a field is never used from the field picker by users however it is often used in joins. By design, Henry considers any field exposed in the field picker but not queried as unused. For example, consider the explore below: 

```
explore: order_items {
  join: users {
    relationship: many_to_one
    sql_on: ${users.id} = ${order_items.user_id} ;;
  }
}
```

With the explore definition above, Looker will expose all fields from both `order_items` and `users` in the field picker, including `users.id` and `order_items.user_id`, unless specific fields were hidden using the `hidden: yes` parameter in their respective view files. 

Even if the `users` view above is heavily used, and `users.id` is never picked from the field picker, it will show as whenever we vacuum the explore. This happens even though it is used every time in the join clause. Such fields should be hidden in their view file or just excluded from this explore (using the `fields:` parameter) if they are used in other explores.

### Intermediate joins
There are times where a join must be included in an explore in order to link two tables. Consider the example below, where there is no directly relationship between `order_items` and `users`, and the two can only be linked via an intermediate table:

```
explore: order_items {
  join: intermediate_table {
    relationship: many_to_one
    sql_on: ${intermediate_table.id} = ${order_items.user_id} ;;
  }
  join: users {
    relationship: one_to_one
    sql_on: ${users.id} = ${intermediate_table.id} ;;
  }
}
```

This explore definition exposes all the fields from `order_items,` the `intermediate_table` as well as `users`. If fields from `intermediate_table` are never picked from the field picker, then `intermediate_table` will show under `unused_joins` in the vacuum command.

Once again, this is because the fields that are being exposed in `intermediate_table` are not being utilised by users and should not be exposed. Since the `hidden` parameter cannot be used at the join level and it is very likely that the fields from the intermediate table are very useful in another context, one can just add `fields: []` in order to hide the view completely from the field picker. 