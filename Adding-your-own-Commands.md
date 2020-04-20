Since version 1.0.0 of Omnipotent, user have the ability to add their own python commands via the commands.py file

## How to add Commands
1. Start the python IDE of your choice and open the `commands.py` file
2. Define your command within a python function. ie.

```python
import webbrowser  
def openbrowser():  
    webbrowser.open('google.com')
```

3. Add your function to the command list like so
```python
commands.append(command(['prompt 1','prompt 2'],function,['completed message','completed message 2']))
commands.append(command(['open browser','browser'],openbrowser,['opening...','opening web browser...']))  
```
4. Save the file!