Make sure that you have the Sonic Pi up and running. Then import all the things from the package python-sonic:
```python
from psonic import *
```
The function `play()` makes Sonic Pi play a note, while the function `sleep()` tells Sonic Pi to rest. For example:
```
play(72)
sleep(0.5)
play(71)
```