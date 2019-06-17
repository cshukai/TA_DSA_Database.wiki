# Python Package
## Day 5  M4-L4-DatabaseLoading Cell 1
### issue : can't find openpyxl package
### Err Msg
---------------------------------------------------------------------------
ModuleNotFoundError                       Traceback (most recent call last)
<ipython-input-1-9ac2dab28d54> in <module>
----> 1 import openpyxl as xl
      2 import pandas as pd
      3 wb = xl.load_workbook(filename='../../../datasets/Module4Data.xlsx')
      4 
      5 print (xl.__version__)  # This needs to be openPyXL 2.4.0 or later

ModuleNotFoundError: No module named 'openpyxl'

