## SERVAL

### Tips for some SERVAL options

For a complete list type `serval -?` or see [serval.py#L2168](https://github.com/mzechmeister/serval/blob/master/src/serval.py#L2168).

* `-look`: set of apertures (orders) to view in the last step of RV fitting (zero based indexing). Examples: `-look` (all orders), `-look 30::2` (every second order starting with order 30), `-look 25,33,35`.
* `-lookt`: Watch the template creation ("coadding"). Orders can be selected; examples see `-look`.
* `-tplrv`: Absolute RV of the template [km/s]. This is needed only for index measurements to place the windows on the lines. The option `-looki` (indices) can be used to check their correct position.<br>
    The default is `None` for CARM_NIR and otherwise `'auto'`. An explicite value can be specified, too.<br>
  * `None` no measure<br>
  * `'targ'` from catalog target request (simbad)<br>
  * `'auto'` this tries: (1) from header of the observations, (2) target online request. In case the option is used along with `-tpl`, the template header scanned (or put to 0 km/s for `-tpl phoe`)<br>
 See also the `-rvguess` option.
* `-pdb`: Python debugger mode. If the program crashes, it stops at this position instead of exiting. Variables can be inspected.
* `-bp`: Breakpoints. A list of break points (line numbers) can be specified. The program will halt at those lines and [python debugger nagivation](https://docs.python.org/3/library/pdb.html#pdbcommand-next) can be used. Note, right after start a `c` (continue) must be entered.

### srv: Inspecting the RV results
For quick analysis. All gnuplot plot have hypertext.
* `-rv`: RVs as time series
* `-rvo`: RVs as time series + the RVo as time series color-coded by order
* `-rvno`: RVs as time series (top panel) + the RVn as function of wavelengths (order o, bottom panel) 
* `-x`: RV-CRX-dLW cross-correlation plot
* `-dlw`: dLW time series