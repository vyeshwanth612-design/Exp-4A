# Design-of-FIR-Filters-using-rectangular-window
#          DESIGN OF FIR DIGITAL FILTERS USING RECTANGULAR WINDOW
# AIM: 
          
  To generate design of low pass FIR digital filter using SCILAB  

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF

```scilab

clc;
clear;
close;

N = 31;
[wft,wfm,fr] = wfir('lp',N,[0.2 0],'re',[0 0]);

disp("LPF Filter Coefficients:");
disp(wft);

plot(2*fr,wfm);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("FIR Low Pass Filter using Rectangular Window");
xgrid();
```

```scilab

clc;
clear;
close;

N = 31;
[wft,wfm,fr] = wfir('hp',N,[0.2 0],'re',[0 0]);

disp("HPF Filter Coefficients:");
disp(wft);

plot(2*fr,wfm);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("FIR High Pass Filter using Rectangular Window");
xgrid();
```
```scilab

clc;
clear;
close;

N = 31;
[wft,wfm,fr] = wfir('bp',N,[0.1 0.3],'re',[0 0]);

disp("BPF Filter Coefficients:");
disp(wft);

plot(2*fr,wfm);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("FIR Band Pass Filter using Rectangular Window");
xgrid();
```
```scilab

clc;
clear;
close;

N = 31;
[wft,wfm,fr] = wfir('sb',N,[0.1 0.3],'re',[0 0]);

disp("BSF Filter Coefficients:");
disp(wft);

plot(2*fr,wfm);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("FIR Band Stop Filter using Rectangular Window");
xgrid();
```



# OUTPUT for LPF,HPF,BPF, BSF

#OUTPUT for LPF:

<img width="757" height="601" alt="image" src="https://github.com/user-attachments/assets/e262bceb-a089-4ae6-8c01-7492a1e4f58b" />

#OUTPUT FOR HPF:

<img width="752" height="620" alt="image" src="https://github.com/user-attachments/assets/46ea99e1-03e5-4fce-88bb-5465508b2027" />

#OUTPUT FOR BPF:

<img width="740" height="607" alt="image" src="https://github.com/user-attachments/assets/1420a2b9-6e83-4df8-b48d-fe3e98c0b78e" />

#OUTPUT FOR BSF:

<img width="762" height="607" alt="image" src="https://github.com/user-attachments/assets/8a872d0e-4684-436e-91fd-fd13c772e629" />


# RESULT

Thus, FIR Low Pass, High Pass, Band Pass and Band Stop filters were successfully designed using the Rectangular Window method in SCILAB.
