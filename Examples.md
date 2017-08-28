## Translator
```python
from pyLinguist import Translator
import os


t = Translator(os.environ.get("KEY_FOR_TRANSLATOR_API"))
t.ok  # check api key is correct
# True
t.translate("Hello", 'es')  # get simple translation
# {'lang': 'en-es', 'detected': {'lang': 'en'}, 'text': ['Hola']}

```

## Vocabulary
```python
from pyLinguist import Vocabulary
import os


v = Vocabulary(os.environ.get("KEY_FOR_DICTIONARY_API"))
v.ok
# True
v.lookup("Hello", 'en-es')
# {'def': [{'ts': '\u02c8he\u02c8l\u0259\u028a', 'tr': [{'pos': 'verb', 'text': 'saludar', 'mean': [{'text': 'greeting'}]}], 'pos': 'noun', 'text': 'hello'}]}

```

## Predictor
```python
from pyLinguist import Predictor
import os

p = Predictor(os.environ.get("KEY_FOR_PREDICTOR_API"))
p.ok
# True
p.complete("en", "pyth", limit=5)
# {'pos': -4, 'text': ['python'], 'endOfWord': False}

```

## Speller
```python
from pyLinguist import Speller

s = Speller()
s.ok
# True
s.check_text("hella")
# [{'code': 1, 'pos': 0, 'row': 0, 'col': 0, 'len': 5, 'word': 'hella', 's': ['hello']}]
```