# Welcome to the sensor-management wiki !


### Home

For each analog input, we will need:
- Entrance :

Just the time interval with which to recover (09 - 10 seconds by default).

- As an output, we will need:
1. **The state**, on or off. boolean type
2. **The value** which is of type real,
3. _A text_ (Active or inactive). Note that this is optional, because with state #1 we can easily determine it,
4. _The color_ (Red or green). The latter is also optional because with state #1 we can also determine it.

```python
@callback(
   [
       Output(output_etat, "on"),
       Output(output_valeur, "children"),
       Output(output_actif, "children"),
       Output(output_color, "color"),
   ],
   Input("ai_interval", "n_intervals"),
   prevent_initial_call=True,
)
```