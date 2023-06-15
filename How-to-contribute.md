The Ojbect should be:

```
class Object():
    def __init__(self, config, ...):
        ...
    def process(self, input_signal: np.ndarray, ouput_signal: np.ndarray, sr=16000):
        ...
```
The audio should be processed on-the-fly