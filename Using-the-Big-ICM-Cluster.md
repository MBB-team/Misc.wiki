You are tired of the limited capacity of your computer? Have your matlab program run on the big ICM cluster instead  !

To do this you need to use the parallel toolbox with Matlab **2014**.

Once you have the parallel toolbox installed on your PC, you anly have to declare the ICM cluster as a profile 
# Creating the Cluster Profile
1. Open matlab. On your "Home" tab click on "Parallel"  (bottom second to the right)
2. Click on manage Profile, you should at least see "local" (this is the 8 processors of your computer) in the left column "Cluster Profile"
3. Click on "Add" (top left). It creates a profile, you just have to edit the first to cases : write "cluster-icm" 
then click on validate, every thing should turn green.

# Basics on how to use the parallel toolbox

There are several way you can send work to the cluster, we will focus on two of them  the interactive session and the batch/job. These two modes both can be used with the parfor loop. We start by recalling how it works and then describe how to use the interactive mode and the batch mode.
## Parfor:
Using parfor is a way to parallelize your computation. Basically, it operates independently the computation of each iteration of a "for" loop on different processors.
Since the computation are done simultaneously and independently, your code should be adpated to it.
Here are two scenarios of why you might want to use parfor. 

1. Data analysis: You want to analyse the data of an fMRI study. Your code already uses a parfor loop over the 20 subjects. Instead of doing the analysis sequentially you want to do them simultaneously using the ICM. It is not a problem since they are independent. 

**Initial code**

```matlab
%data is a big matrix with the subjects in column
for sub=1:20
    Res.An(1).Sub(sub)=myfunAnalysis1(data(:,sub));
    Res.An(2).Sub(sub)=myfunAnalysis2(data(:,sub));
end
```

To be able to use the parallel toolbox you cannot just change the "for" into a "parfor" in this exampel
there are several problems in the code
* "data" is a sliced input variable (different slices of the matrix are sent to the different workers) the running index of the parfor loop should be the first dimension (sub should be on line and not on column).

* The output variable Res is also sliced but not correctly used, again the indexing should be at the first level.

**Parfor code**
```matlab
%data is a big matrix with the subjects in column
data2=data'; %data2 is correctly sliced
parfor sub=1:20
   Sub(sub).An(1).res=myfunAnalysis1(data2(sub,:));
   Sub(sub).An(2).res=myfunAnalysis2(data2(sub,:));
end
```

2. MCMC simulations: you want to make plenty of simulations with different values of parameters. All your simulations are independent.

**Initial code**
```matlab
par1range=1:10;
par2range=1:100;
for par1=par1range
  for par2=par2range
    Par1(par1).Par2(par2).res= myfunsimu(par1,par2);
  end
end
```
Here the trick is that you can't put a "parfor" inside a "for" or a "parfor", if you want to parallelize as much as possible you need to change the structure of your code:

**Parfor code**
```matlab
par1range=1:10;
par2range=1:100;
k=1; % index for total number of parameter values combinations
for par1=par1range
  for par2=par2range
      Valuepar(k).Par1=par1;
      Valuepar(k).Par2=par2;
      k=k+1;
  end
end
NCombi=k-1; %should be equal to length(par1range) * length(par2range)
parfor k=1:NCombi
      Res(k).simu= myfunsimu( Valuepar(k).Par1,Valuepar(k).Par2)
end
```


## Interactive session: parpool 

to be continued...

##  batch