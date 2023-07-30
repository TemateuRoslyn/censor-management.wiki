# Welcome to the sensor-management wiki !


### Analogics Inputs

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
def update_analogique_input(n):
    result_ai = get_request("/analogic-input")
    etat = result_ai["etat"]
    valeur = result_ai["valeur"]

    return [
       etat,
       "NaN" if valeur == 0 else valeur,
       "Inactif" if etat == False else "Actif",
       "red" if etat == False else "green",
    ]
```

_I suppose that in the request (get_request("/")) we must specify the analog input that we want to have its state._

### Sensor
For each sensor, it's a little simpler.
- As input, we will just need its recovery interval as well as the multiplier.
- As output, we need the value to which we have already applied the multiplication.

```python
@callback(
    Output(capteur_id, "value"),
    Input(capteur_interval, "n_intervals"),
    Input(capteur_mul, "value"),
    prevent_initial_call=True,
)
def update_capteur(n, mul: int):
    datas = get_request("/acc2/next")
    value: int = datas["time "]
    return int(float(mul) * value)
```

_We therefore assume that in the function call (get_request("")), we must specify whether it is a simple sensor or whether it is a GPS sensor._