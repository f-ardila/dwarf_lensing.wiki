
Mostly run on graymalking and saved to my computer (Chia): run with printing in realtime (unbuffered) piping to log file and allow for disconnecting from graymalkin:
  - `nohup python -u MCMC/run_dee_emcee.py -config 4 --GM > MCMC/logs/run4.log &`
__________________________________________________________________________________

* shared memory: `joblib`

10/1: `h5py.highlevel` is deprecated. modified `/Users/fardila/anaconda/lib/python2.7/site-packages/astropy/io/misc/hdf5.py` to remove all `highlevel`

9/18: make sure to install packages with conda. h5py conda installation in environment should match root.

9/14:
Bins for the signal:

range = [0.01,1.0]  #Correlation range

nbins = 8     #Number of bins

5/9:
* matching mass distribution of bol-planck galaxies (1190828) to COSMOS dwarf sample (6876)

################################
* 50 loops over full bol-planck galaxy sample (within dwarf mass range)
* subsample: 343800
* remaining mock galaxies (after the 50 loops): 847028
* Ks_2sampResult(statistic=0.0011256544502618038, pvalue=0.99999999999999956)
* 36266.2361679  seconds (~10 hours)

################################
* 30 loops
* subsample: 206280
* total mock galaxies: 1190633
* remaining mock galaxies: 984353
* Ks_2sampResult(statistic=0.00079988365328675926, pvalue=0.99999999999999967)
* 22461.697803  seconds

################################
* 10 loops
* subsample: 68760
* total mock galaxies: 1189897
* remaining mock galaxies: 1121137
* Ks_2sampResult(statistic=0.00043630017452001013, pvalue=0.99999999999999889)
* 8112.81762409  seconds

################################
* 5
* subsample: 34380
* total mock galaxies: 1190063
* remaining mock galaxies: 1155683
* Ks_2sampResult(statistic=0.00040721349621875014, pvalue=0.99999999999999889)
* 3952.97882581  seconds

################################
* 1 loop
* subsample: 6876
* total mock galaxies: 1189438
* remaining mock galaxies: 1182562
* Ks_2sampResult(statistic=0.00058173356602675419, pvalue=0.99999999999999967)
* 854.659765005  seconds