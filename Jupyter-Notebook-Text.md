# Markdown
## Day3 M3-L3-AdvancedAggregations (Under Advanced Statistical Aggregates)
### Issue : 
the following inline html block not processed by Jupyter notebook to be readable:

  <th>Argument Type</th>

  <th>Return Type</th>

  <th>Description</th>
</tr>
  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td>correlation coefficient</td>
</tr>

<tr>
  <td><code class="FUNCTION">covar_pop(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td>population covariance</td>
</tr>

<tr>
  <td><code class="FUNCTION">covar_samp(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td>sample covariance</td>
</tr>

<tr>
  <td><code class="FUNCTION">regr_avgx(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td>average of the independent variable (<tt class="LITERAL">sum(<tt class="REPLACEABLE c3">X</tt>)/<tt class="REPLACEABLE c3">N</tt></tt>)</td>
</tr>

<tr>
  <td><code class="FUNCTION">regr_avgy(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td>average of the dependent variable (<tt class="LITERAL">sum(<tt class="REPLACEABLE c3">Y</tt>)/<tt class="REPLACEABLE c3">N</tt></tt>)</td>
</tr>

<tr>
  <td><code class="FUNCTION">regr_count(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">bigint</tt></td>

  <td>number of input rows in which both expressions are
  nonnull</td>
</tr>

<tr>
  <td><code class="FUNCTION">regr_intercept(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td>y-intercept of the least-squares-fit linear equation
  determined by the (<tt class="REPLACEABLE c3">X</tt>,
  <tt class="REPLACEABLE c3">Y</tt>) pairs</td>
</tr>

<tr>
  <td><code class="FUNCTION">regr_r2(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td>square of the correlation coefficient</td>
</tr>

<tr>
  <td><code class="FUNCTION">regr_slope(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td>slope of the least-squares-fit linear equation
  determined by the (<tt class="REPLACEABLE c3">X</tt>,
  <tt class="REPLACEABLE c3">Y</tt>) pairs</td>
</tr>

<tr>
  <td><code class="FUNCTION">regr_sxx(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="LITERAL">sum(<tt class="REPLACEABLE c3">X</tt>^2) - sum(<tt class="REPLACEABLE c3">X</tt>)^2/<tt class="REPLACEABLE c3">N</tt></tt> (<span class="QUOTE">"sum of
  squares"</span> of the independent variable)</td>
</tr>

<tr>
  <td><code class="FUNCTION">regr_sxy(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="LITERAL">sum(<tt class="REPLACEABLE c3">X</tt>*<tt class="REPLACEABLE c3">Y</tt>) - sum(<tt class="REPLACEABLE c3">X</tt>) * sum(<tt class="REPLACEABLE c3">Y</tt>)/<tt class="REPLACEABLE c3">N</tt></tt> (<span class="QUOTE">"sum of
  products"</span> of independent times dependent
  variable)</td>
</tr>

<tr>
  <td><code class="FUNCTION">regr_syy(<tt class="REPLACEABLE c3">Y</tt>, <tt class="REPLACEABLE c3">X</tt>)</code></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="TYPE">double precision</tt></td>

  <td><tt class="LITERAL">sum(<tt class="REPLACEABLE c3">Y</tt>^2) - sum(<tt class="REPLACEABLE c3">Y</tt>)^2/<tt class="REPLACEABLE c3">N</tt></tt> (<span class="QUOTE">"sum of
  squares"</span> of the dependent variable)</td>
</tr>

<tr>
  <td><code class="FUNCTION">stddev(<tt class="REPLACEABLE c3">expression</tt>)</code></td>

  <td><tt class="TYPE">smallint</tt>, <tt class="TYPE">int</tt>, <tt class="TYPE">bigint</tt>, <tt class="TYPE">real</tt>, <tt class="TYPE">double precision</tt>,
  or <tt class="TYPE">numeric</tt></td>

  <td><tt class="TYPE">double precision</tt> for
  floating-point arguments, otherwise <tt class="TYPE">numeric</tt></td>

  <td>historical alias for <code class="FUNCTION">stddev_samp</code></td>
</tr>

<tr>
  <td><code class="FUNCTION">stddev_pop(<tt class="REPLACEABLE c3">expression</tt>)</code></td>

  <td><tt class="TYPE">smallint</tt>, <tt class="TYPE">int</tt>, <tt class="TYPE">bigint</tt>, <tt class="TYPE">real</tt>, <tt class="TYPE">double precision</tt>,
  or <tt class="TYPE">numeric</tt></td>

  <td><tt class="TYPE">double precision</tt> for
  floating-point arguments, otherwise <tt class="TYPE">numeric</tt></td>

  <td>population standard deviation of the input
  values</td>
</tr>

<tr>
  <td><code class="FUNCTION">stddev_samp(<tt class="REPLACEABLE c3">expression</tt>)</code></td>

  <td><tt class="TYPE">smallint</tt>, <tt class="TYPE">int</tt>, <tt class="TYPE">bigint</tt>, <tt class="TYPE">real</tt>, <tt class="TYPE">double precision</tt>,
  or <tt class="TYPE">numeric</tt></td>

  <td><tt class="TYPE">double precision</tt> for
  floating-point arguments, otherwise <tt class="TYPE">numeric</tt></td>

  <td>sample standard deviation of the input values</td>
</tr>

<tr>
  <td><code class="FUNCTION">variance</code>(<tt class="REPLACEABLE c3">expression</tt>)</td>

  <td><tt class="TYPE">smallint</tt>, <tt class="TYPE">int</tt>, <tt class="TYPE">bigint</tt>, <tt class="TYPE">real</tt>, <tt class="TYPE">double precision</tt>,
  or <tt class="TYPE">numeric</tt></td>

  <td><tt class="TYPE">double precision</tt> for
  floating-point arguments, otherwise <tt class="TYPE">numeric</tt></td>

  <td>historical alias for <code class="FUNCTION">var_samp</code></td>
</tr>

<tr>
  <td><code class="FUNCTION">var_pop</code>(<tt class="REPLACEABLE c3">expression</tt>)</td>

  <td><tt class="TYPE">smallint</tt>, <tt class="TYPE">int</tt>, <tt class="TYPE">bigint</tt>, <tt class="TYPE">real</tt>, <tt class="TYPE">double precision</tt>,
  or <tt class="TYPE">numeric</tt></td>

  <td><tt class="TYPE">double precision</tt> for
  floating-point arguments, otherwise <tt class="TYPE">numeric</tt></td>

  <td>population variance of the input values (square of
  the population standard deviation)</td>
</tr>

<tr>
  <td><code class="FUNCTION">var_samp</code>(<tt class="REPLACEABLE c3">expression</tt>)</td>

  <td><tt class="TYPE">smallint</tt>, <tt class="TYPE">int</tt>, <tt class="TYPE">bigint</tt>, <tt class="TYPE">real</tt>, <tt class="TYPE">double precision</tt>,
  or <tt class="TYPE">numeric</tt></td>

  <td><tt class="TYPE">double precision</tt> for
  floating-point arguments, otherwise <tt class="TYPE">numeric</tt></td>

  <td>sample variance of the input values (square of the
  sample standard deviation)</td>
</tr>

### Solution:
Jupyter can display the [table](https://europa.dsa.missouri.edu/user/sc724/notebooks/DBSQL/Day3/labs/M3-L3-TypeI.ipynb) after proper indention:

## Day 3 M3-L3-TypeII (Under Example : Survey Database (again))
### issue : same as above

## Day 4 M3-L4-WindowFunctions (Under  General-Purpose Window Functions)
### issue : same as above 

## Day 4 M3-L5-OrderedSetStatWindowFunctions (Under Ordered-Set Aggregate Functions)
### issue : same as above 

## Day 5  CommonExt (under Geometric Types)
### issue : same as above

# File Path:
## Day5_Lab_Solutions Cell 2
### Err Msg

FileNotFoundError                         Traceback (most recent call last)
<ipython-input-2-57364c8efdef> in <module>
      1 from shutil import copy
      2 
----> 3 copy('../../../datasets/survey.db', './')

/opt/conda/lib/python3.7/shutil.py in copy(src, dst, follow_symlinks)
    243     if os.path.isdir(dst):
    244         dst = os.path.join(dst, os.path.basename(src))
--> 245     copyfile(src, dst, follow_symlinks=follow_symlinks)
    246     copymode(src, dst, follow_symlinks=follow_symlinks)
    247     return dst

/opt/conda/lib/python3.7/shutil.py in copyfile(src, dst, follow_symlinks)
    118         os.symlink(os.readlink(src), dst)
    119     else:
--> 120         with open(src, 'rb') as fsrc:
    121             with open(dst, 'wb') as fdst:
    122                 copyfileobj(fsrc, fdst)

FileNotFoundError: [Errno 2] No such file or directory: '../../../datasets/survey.db'

### Solution : 

use absolute path instead of relative path 

"/dsa/data/all_datasets/survey.db*