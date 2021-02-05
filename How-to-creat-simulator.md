To creat a simulator, you need first import the stepspy and then create simulator with the STEPS class in stepspy.

Here are some demo codes:
```python
from stepspy import STEPS
simulator1 = STEPS() # create a default simulator
simulator2 = STEPS(is_default=False) # create a non-default simulator
simulator3 = STEPS(is_default=False, log_file="demo.log") # create a non-default simulator, and export log to file demo.log
simulator4 = STEPS(is_default=False, log_file="blackhole") # create a non-default simulator, and disable all logs
```