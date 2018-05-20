Make sure that you have the Sonic Pi up and running. Then import all the things from the package python-sonic:
```python
from psonic import *
```
The function `play()` makes Sonic Pi play a note, while the function `sleep()` tells Sonic Pi to rest. For example:
```python
play(72)
sleep(0.5)
play(75)
```
You should hear Sonic Pi play MIDI note 72, followed by half a second of rest, followed by MIDI note 75.

While this may seem trivial, it opens up the possibility for using sound to perform data analysis. To illustrate this, let's create a sequence of random numbers. The code below randomly generates a list of 30 numbers, using a Normal distribution with mean of 0 and standard deviation of 1. 
```python
## Make a list of random numbers based on Normal distribution

list_of_nums = [np.random.normal(0,1) for i in range(0,31)]
```
We can loop through this list of numbers, and play MIDI note 72 if the a number is greater than 1 standard deviation from the mean of 0.
```python
## Play sounds: If number is beyond 1 std dev, play a note.

for num in list_of_nums:
    if abs(num) > 1:
        play(72)
    sleep(0.5)
```