To add a new instrument, one can just create a new `inst_*.py` file in the [`src/`](../blob/master/src/) directory of serval. That file is then recognised, when running serval with the `-inst` option.

There are numerous examples; a quite short example is [inst_NEONARVAL.py](../blob/master/src/inst_NEONARVAL.py). Keywords and data structure of the data should be adapted.

I'm would be happy to host your inst file for other instruments in the serval repo. You can make a pull request or sent it to me via email.
I can also assist in the development. When I would get some test files (say ~ 10 spectra, ideally with good S/N and spaced in time), that would help.

### Development tips:

* When developing the inst file, `-pdb` option is quite useful for debugging and inspecting variables.
* Wavelengths are expected to be in vacuum and not corrected for stellar or barycentric velocities. If this is not the case, the corrections could be undo via Doppler shift or the [`airtovac`](https://github.com/mzechmeister/serval/blob/c9016b69fd7dcc35e6bdb610b4d5692d86f4070d/src/read_spec.py#L839) function, resp. Check on orders with telluric lines (`-look`), whether everything is in place.
* The location `obsloc` needs to be set. Sites are listed in http://www.astropy.org/astropy-data/coordinates/sites.json.