Welcome to the pyifu wiki!


# Interactive plotting in the notebook.
It may happen that the interactive plot has some trouble inside notebook. printing issue is 
expected if you did not install ipympl.

Do so: `pip install ipympl` 

then run:

`jupyter nbextension enable --py --sys-prefix ipympl`

Restart you jupyter notebook and make sure your import sequence is:
```
import ipympl
import matplotlib
import matplotlib.pyplot as mpl
```
Do not `%matplotlib notebook` since this might change your backend