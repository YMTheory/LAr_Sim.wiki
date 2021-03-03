Welcome to the LAr_Sim wiki!

[toc]

## FITTER
Fitter is the directory where the fitter programs are.

### 1st fitting strategy
LArRindex, LArGroupVelocity, LArTrans are dataset from 1st fitting version. In this version, we combined Sinnock 1969 refindex data, Neumeier 2012 transmission data and Babicz 2020 group velocity data to get final fitting results. In LArChiFunction we use TMinuit to minimize combined chi2 to get final parameters fitting results. LarMathMinimizer uses the MathMinimizer to do same thing, the only reason here I use it is to output Hessian / Error Matrix directly, which I failed to obtain from TMinuit (Maybe due to my misoperation).

### 2nd fitting strategy
LArRindex_new, LArTrans_new and LArMathMinimizer_new are 2nd fitting version. In this version, considering different conditions (temperature) in 3 experiments, we have change our analysis strategy. We dumped group velocity in our fitting instead use the Babicz fitting values directly. Then we adapt Sinnock refindex between 83.81-88 K to represent curves in transmission measurement condition (84-97K at 1 atm). The only variable in refindex fitting is effective density scaling (from Lorentz-Lorenz formula). Then we combine Sinnock 1969 and Neumeier 2012 in fitting.