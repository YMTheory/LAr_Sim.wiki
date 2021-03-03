Welcome to the LAr_Sim wiki!

## FITTER
Fitter is the directory where the fitter programs are.

LArRindex, LArGroupVelocity, LArTrans are dataset from 1st fitting version. In this version, we combined Sinnock 1969 refindex data, Neumeier 2012 transmission data and Babicz 2020 group velocity data to get final fitting results. In LArChiFunction we use TMinuit to minimize combined chi2 to get final parameters fitting results. LarMathMinimizer uses the MathMinimizer to do same thing, the only reason here I use it is to output Hessian / Error Matrix directly, which I failed to obtain from TMinuit (Maybe due to my misoperation).
