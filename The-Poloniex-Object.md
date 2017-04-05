#### `poloniex.Poloniex(Key='', Secret='', timeout=3, coach=True, loglevel=False, jsonNums=False)`:  
##### An instance of the `poloniex.Poloniex` class is used to make api calls to poloniex.com and return the decoded json message. The `Poloniex` class has the following parameters (_all parameters are optional_):

- `Key`: str, api key supplied by poloniex.com [_optional_ if making _public_ api calls]  
- `Secret`: str, corresponding `Key` secret hash [_optional_ if making _public_ api calls]  
- `timeout`: int, time in seconds to wait for a response from poloniex before raising `requests.exceptions.Timeout`  
- `coach`: obj or bool, a call limiter that restricts calls to 6 calls per second. [default: internal coach is used]  
- `loglevel`: obj, logging level to set the `Poloniex` object (and `requests` module)  
- `jsonNums`: obj, data type to use for parsing floats and ints [default:str]  

### Example Uses:

#### Using the defaults:
By default, the `Poloniex` object has no `Key` or `Secret` defined (so it can be used for _only public commands_).

```python
import poloniex
poloniex.Poloniex().returnTicker() # returns ticker
poloniex.Poloniex().returnBalances() # ValueError: "A Key and Secret needed!"
poloniex.Poloniex(Key='my-api-key', Secret='superlongsecrethashforyourkey').returnBalances() # returns balances
```

### Using the `Coach`:
Each instance of the `Poloniex` class will have a `poloniex.Coach` created on init. If you wish to create multiple `Poloniex` objects that are using the same `Coach` instance, you can pass an instance of `Coach` as an argument, and the `Poloniex` object will use that coach.

```python
from poloniex import Poloniex, Coach
myCoach = Coach(timeFrame=1.0, callLimit=6) # create a coach
polo1 = Poloniex(coach=myCoach) # pass myCoach to each
polo2 = Poloniex(coach=myCoach) 
# now both 'polo1' and 'polo2' will use 'myCoach' to restrict api calls
```
99.99% of known api commands are 'mapped' into the `Poloniex` object (with the exception of the _public_ `returnTradeHistory` which is named `marketTradeHist`).