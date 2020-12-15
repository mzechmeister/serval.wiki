## SERVAL

### Quick-tips for some SERVAL options

For a complete list type `serval -?`, below or see [serval.py#L2168](https://github.com/mzechmeister/serval/blob/master/src/serval.py#L2168).

* `-look`: set of apertures (orders) to view in the last step of RV fitting (zero based indexing). Examples: `-look` (all orders), `-look 30::2` (every second order starting with order 30), `-look [25,33,35]`.
* `-lookt`: Watch the template creation ("coadding"). Orders can be selected; examples see `-look`.
* `-tplrv`: Absolute RV of the template [km/s]. This is needed only for index measurements to place the windows on the lines. The option `-looki` (indices) can be used to check their correct position.<br>
    The default is `None` for CARM_NIR and otherwise `'auto'`. An explicite value can be specified, too.<br>
  * `None` no measure<br>
  * `'targ'` from catalog target request (simbad)<br>
  * `'auto'` this tries: (1) from header of the observations, (2) target online request. In case the option is used along with `-tpl`, the template header scanned (or put to 0 km/s for `-tpl phoe`)<br>
 See also the `-rvguess` option.
* `-pdb`: Python debugger mode. If the program crashes, it stops at this position instead of exiting. Variables can be inspected.
* `-inst`: each file named `inst_*.py` is handled as an instrument. New instruments can thus be added with a new file. The module is responsible for parsing the header and providing the spectral data.

### srv: Inspecting the RV results
For quick analysis. All gnuplot plot have hypertext.
* `-rv`: RVs as time series
* `-rvo`: RVs as time series + the RVo as time series color-coded by order
* `-rvno`: RVs as time series (top panel) + the RVn as function of wavelengths (order o, bottom panel) 
* `-x`: RV-CRX-dLW cross-correlation plot
* `-dlw`: dLW time series


### Documentation:
`serval -h` list the following options:

```
positional arguments:
  obj                   Tag, output directory and file prefix (e.g. Object name).
  dir_or_inputlist      Directory name with reduced data fits/tar or a file listing the spectra (only suffixes .txt or .lis accepted).

optional arguments:
  -targ TARG            Target name requested in simbad for coordinates, proper motion, parallax and absolute RV.
  -targrade TARGRADE TARGRADE
                        Target coordinates: [ra|hh:mm:ss.sss de|de:mm:ss.sss].
  -targpm TARGPM TARGPM
                        Target proper motion: pmra [mas/yr] pmde [mas/yr].
  -targplx TARGPLX      Target parallax
  -targrv TARGRV        [km/s] Target RV guess (for index measures) [float, "drsspt", "drsmed", "targ", None, "auto"]. None => no measure; targ => from simbad, hdr; auto => first from headers, second from simbad))
  -atmmask ATMFILE      Telluric line mask ( for no masking) (default: auto).
  -atmwgt ATMWGT        Downweighting factor for coadding in telluric regions (default: None).
  -atmspec ATMSPEC      Telluric spectrum  (in fits format, e.g. lib/stdatmos_vis30a090rh0780p000t.fits) to correct spectra by simple division. (default: None).
  -brvref {DRS,MH,WEhtml,WEidl,WE}
                        Barycentric RV code reference
  -msklist MSKLIST      Ascii table with vacuum wavelengths to mask.
  -mskwd MSKWD          [km/s] Broadening width for msklist.
  -mskspec MSKSPEC      Ascii 0-1 spectrum. (default: ).
  -cache                store the spectra in memory instead rereading (intended for few spectra in ascii format)
  -ccf [CCF]            mode ccf [with files]
  -ccfmode [{box,binless,gauss,trapeze}]
                        type for ccf template
  -coadd {post3}        coadd method (default: post3).
  -coset COSET          index for order in coadding (default: oset) (default: None).
  -co_excl CO_EXCL      orders to exclude in coadding (default: o_excl)
  -ckappa CKAPPA [CKAPPA ...]
                        kappa sigma (or lower and upper) clip value in coadding. Zero values for no clipping (default: (4.0, 4.0)).
  -deg DEG              degree for background polynomial
  -distmax [DISTMAX]    [arcsec] Max distance telescope position from target coordinates.
  -driftref DRIFTREF    reference file for drift mode
  -fib {,A,B,AB}        fibre
  -inst {HARPS,HARPN,NEONARVAL,CARM_NIR,ESPRESSO,HARPSpre,FIES_CERES,ESPRESSOv1,HARPSs1d,SOPHIE,NARVAL,MAROONXred,CARM_VIS,MAROONX,ELODIE,FIES,HARPSpost,NARVAL_,HPF}
                        instrument  (default: HARPS).
  -nset NSET, -iset NSET
                        slice for file subset (e.g. 1:10, ::5)
  -n_excl N_EXCL [N_EXCL ...]
                        pattern for files to exclude
  -kapsig KAPSIG        kappa sigma clip value (default: 3.0).
  -last                 use last template (-tpl <obj>/template.fits)
  -look [LOOK]          slice of orders to view the fit [:]
  -looki [{CaH,CaI,CaIRT1,CaIRT1a,CaIRT1b,CaIRT2,CaIRT2a,CaIRT2b,CaIRT3,CaIRT3a,CaIRT3b,CaK,Haleft,Halpha,Harigh,NaD1,NaD2,NaDref1,NaDref2,NaDref3} [{CaH,CaI,CaIRT1,CaIRT1a,CaIRT1b,CaIRT2,CaIRT2a,CaIRT2b,CaIRT3,CaIRT3a,CaIRT3b,CaK,Haleft,Halpha,Harigh,NaD1,NaD2,NaDref1,NaDref2,NaDref3} ...]]
                        list of indices to watch
  -lookt [LOOKT]        slice of orders to view the coadd fit [:]
  -lookp [LOOKP]        slice of orders to view the preRV fit [:]
  -lookssr [LOOKSSR]    slice of orders to view the ssr function [:]
  -lookmlRV [LOOKMLRV]  chi2map and master
  -lookmlCRX [LOOKMLCRX]
                        chi2map and CRX fit 
  -nclip NCLIP          max. number of clipping iterations (default: 2).
  -niter NITER          number of RV iterations (default: 2).
  -oset OSET            index for order subset (e.g. 1:10, ::5) (default: 10:71).
  -o_excl O_EXCL        Orders to exclude (e.g. 1,10,3) (default: []).
  -ofac OFAC            oversampling factor in coadding (default: 1.0).
  -ofacauto             automatic knot spacing with BIC.
  -outchi [OUTCHI]      output of the chi2 map
  -outfmt [{wave,waverest,err,fmod,res,spec,bpmap,ratio} [{wave,waverest,err,fmod,res,spec,bpmap,ratio} ...]]
                        output format of the fits file (default: None; const: fmod err res wave)
  -outsuf OUTSUF        output suffix
  -pmin PMIN            Minimum pixel (default: 300).
  -pmax PMAX            Maximum pixel (default: 3800).
  -pspline [PSPLLAM]    pspline as coadd filter [smooth value]
  -pmu [PMU]            analog to GP mean. Default no GP penalty. Without the mean in each order. Otherwise this value.
  -pe_mu PE_MU          analog to GP mean deviation
  -reana                flag reanalyse only
  -rvwarn RVWARN        [km/s] warning threshold in debug (default: 2.0).
  -safemode [SAFEMODE]  does not pause or stop, optional level 1  2 (reana)
  -skippre              Skip pre-RVs.
  -skymsk SKYFILE       Sky emission line mask ( for no masking) (default: auto).
  -snmin SNMIN          minimum S/N (considered as not bad and used in template building) (default: 10).
  -snmax SNMAX          maximum S/N (considered as not bad and used in template building) (default: 400.0).
  -tfmt [{spec,sig,wave,nmap,ddspec} [{spec,sig,wave,nmap,ddspec} ...]]
                        output format of the template. nmap is a an estimate for the number of good data points for each knot. ddspec is the second derivative for cubic spline reconstruction. (default: spec sig wave)
  -tpl [TPL]            template filename or directory, if None or integer a template is created by coadding, where highest S/N spectrum or the filenr is used as start tpl for the pre-RVs
  -tplrv TPLRV          [km/s] template RV. By default taken from the template header and set to 0 km/s for phoe tpl. [float, "tpl", "drsspt", "drsmed", "targ", None, "auto"]
  -tplvsini TPLVSINI    [km/s] Rotational velocity to broaden template.
  -tset TSET            slice for file subset in template creation
  -verb                 verbose
  -vrange [VRANGE [VRANGE ...]]
                        [km/s] velocity grid around targrv (v_lo, v_hi, v_step) (default: (-5.5, 5.6, 0.1)).
  -vtfix                fix RV in template creation
  -wfix                 fix wavelength solution
  -debug [DEBUG]        debug flag
  -bp [BP [BP ...]]     break points
  -pdb                  debug post_mortem
  -cprofile             profiling
  -?, -h, -help, --help
                        show this help message and exit

   Default parameters are for HARPS.

   usage example:
   serval tag dir_or_filelist -targ gj699 -snmin 10 -oset 40:
```

* `dir_or_inputlist`  Directory name with reduced data fits/tar or a file listing the spectra (only suffixes .txt or .lis accepted). Pipes are also accepted. For an input list, first column should specify the filepath/filename, remaining columns are ignored and can be used for comments. If a listed file is not found, it is ignored (I often put a comment '#' to exclude spectra.)<br>
  Examples:
  * `/data/HARPS/gj699/`
  * `gj699_filtered.lis`
  * `<(grep -v 2008-07 gj699.lis)`
* `-bp`: Breakpoints. A list of break points (line numbers) can be specified. The program will halt at those lines and [python debugger nagivation](https://docs.python.org/3/library/pdb.html#pdbcommand-next) can be used. Note, right after start a `c` (continue) must be entered.

