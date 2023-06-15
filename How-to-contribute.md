The audio should be processed on-the-fly. Therefore, in the full pipeline, the workflow will be:
* Call preprocessing Object initializing with its config
* Load audio (using `librosa` or `soundfile`)
* Call `Object.process(input_signal, sr=16000)` to process audio
* Return will be an `np.ndarray` of the output signal for further process.

The preprocessing Object should be:

```
class Object():
    def __init__(self, config, ...):
        ...
    def process(self, input_signal: np.ndarray, sr=16000) -> np.ndarray:
        ...
        return output_signal

```
## Before commit:
* Write unit test: the test will be conducted automatically by github action with `pytest tests` command. Run the test locally before committing. Test data should be commit also and stored at `tests/data/`
* Add your required packages into `requirements.txt` and commit it with you
* Declare your Object in __init__.py

