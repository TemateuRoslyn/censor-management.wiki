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

### Accelerometers

For each accelerometer, we will need:
- In input of the multiplier and the [interval according to which one must recover (update the accelerometer).
- On output, we just have the figure to update with the data retrieved via API.

A little overview...
For this component, what we do:
The data that we collect, we put it in a table and display just the last 100.
Therefore, we will just need a value each time.

But if possible we review each time a table containing the data to display (we therefore leave the task to the server)

```python 
 @callback(
    Output(acc_id, "figure"),
    Input(interval, "n_intervals"),
    Input(mul, "value"),
)
def update_catpteur(n, mul):
    datas = get_request("/acc2/next")
    x = [
        datetime.now() + timedelta(seconds=i * UPDATE_INTERVAL)
        for i in range(n + 1)
    ]
    if datas is not None:
       value = datas["time "]
       Y.append(int(float(mul) * value))
       return create_figure(y=Y[-100:], x=x, name="Accélérometre")
    return
```

### Data backups

Regarding the backup of data, there will be several parameters to take into account. 

- Entrance:
1. The date range (Start date - End date) in YYYY, MM, DD format
2. A collection of the list of sensors that we want to retrieve the history (In the form of a string array)
3. The size of the data we want to retrieve, the size here is a positive integer.

So we have an exhaustive list of inputs to consider.

- Output:
We would like our return to be a DataFrame so that we can use Pandas to transform to different data formats (CSV, JSON, XML or TXT) and also display the first 5 entries.


### Notifications 

In the notifications section, there will be no input data.

But as output we would like to have an array of objects where each object will have the structure {time, type, title, description}





_There are still parameters, I'm in the process of entering_