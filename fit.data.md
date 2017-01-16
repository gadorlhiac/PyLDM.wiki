# \_\_init\_\_(f_in)
f_in is the path to the file to load.  Loading will store the data, set bounds to the nominal 0 time, and all wavelengths.  The SVD is also stored.

# truncData(wLSVs)
Will perform a low rank approximation to the data based on the SVD.  wLSVs is a list of singular vector indices.  If there is only a single entry, e.g. [5], all the vectors upto, but not including that index, will be included in the approximation.  Otherwise, the specific vectors corresponding to all indices in the list will be included in the approximation.

# display()
Plots the *entire* data set as a filled contour plot using a symlog plot for the time axis.

# updateBounds(wl_lb, wl_ub, t0, t)
Updates the bounds for the working dataset such that the lower and upper bound wavelength *indices* are wl_lb and wl_ub.  The corresponding upper and lower bound time indices are t0 and t.

# updateIRF(order, fwhm, munot, lamnot)
Updates the IRF parameters, with order corresponding to chirp order, fwhm being full-width half-max, munot being the middle of the IRF dominated window in the time domain, and lamnot being the middle of IRF dominated window in the wavelength domain.