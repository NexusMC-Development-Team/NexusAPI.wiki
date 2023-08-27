## NexusMCDefault
This is something you can import on our python package and it allows you to lookup a players lobby data. To find out more about Lobby Data go to [here](#).

### The ```get_user_by_uuid(uuid)``` function
To use this function you will need to:

```python
from NexusMC import nexusmc_api
```
and you will also need to:

```python
# Initialize API clients
default_api = nexusmc_api.NexusMCDefault()
```
after this we will define:

```python
uuid = "UUID"
```
and then pull the data from the api:

```python
user_data_by_uuid = default_api.get_user_by_uuid(uuid)
```
We can now print the data that has been pulled.

```python
print(user_data_by_uuid)
```

