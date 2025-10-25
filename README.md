# Evaluation of Radar Range Using Scilab
---

## Aim
To calculate the **maximum range of a radar system** using the **Radar Range Equation** and verify the results through **Scilab programming**.

---

## Theory
The **Radar Range Equation** is a key relationship used in radar system design to determine the maximum distance (**range**) at which a radar can detect a target.  

It is expressed as:

<img width="665" height="329" alt="image" src="https://github.com/user-attachments/assets/d8d311e3-5625-4a58-966c-ca75dbb5109d" />

---

## Algorithm

1. Initialize constants:
   - λ (wavelength) = 0.03 m  
   - σ (radar cross section) = 1 m²  

2. Vary each parameter while keeping the others constant:
   - **Pt:** 0.1 → 10  
   - **Gt:** 1 → 10  
   - **Pm:** 1e⁻¹⁴ → 1e¹¹

3. Compute maximum range using:
   R_max = ((Pt * Gt² * λ² * σ) / ((4π)³ * Pm))¼


4. Plot the following:
   - `Pt vs Rmax` 
   - `Gt vs Rmax` 
   - `Pm vs Rmax`
     
---

## Procedure

1. **Refer to the Algorithm** and write the Scilab code for the experiment.  
2. **Open Scilab** on your system.  
3. **Create a New Editor File:**  
   - Go to `File → New → Script`.  
4. **Type Your Code** in the editor window.  
5. **Save the File** with a suitable name (e.g., `radar_range.sce`).  
6. **Execute the Code:**  
   - Press **F5** or click **Execute → File with echo**.  
7. **If Any Errors Occur:**  
   - Review and correct the code.  
   - Save and **run it again** until it executes successfully.

---

##  Code 
```scilab
lambda = 0.03; 
sigma = 1;     
Pt_const = 0.5;
Pt_vals = 0.1:0.1:10;   
Gt_const = 10;   
Gt_vals = 1:1:50;         
Pm_const = 1e-12;        
Pm_vals = logspace(-14, -11, 30); 
Rmax_Pt = ((Pt_vals .* Gt_const.^2 .* lambda.^2 .* sigma) ./ ((4*%pi)^3 .* Pm_const)).^(1/4);
subplot(3,1,1);
plot(Pt_vals, Rmax_Pt);
Rmax_Gt = ((Pt_const .* Gt_vals.^2 .* lambda.^2 .* sigma) ./ ((4*%pi)^3 .* Pm_const)).^(1/4);
subplot(3,1,2);
plot(Gt_vals, Rmax_Gt);
Rmax_Pm = ((Pt_const .* Gt_const.^2 .* lambda.^2 .* sigma) ./ ((4*%pi)^3 .* Pm_vals)).^(1/4);   
subplot(3,1,3);
plot(Pm_vals, Rmax_Pm);


```

## Output

<img width="930" height="485" alt="image" src="https://github.com/user-attachments/assets/4fc16778-ae97-41f2-b53b-1cdc1b4b5083" />

## Manual Calculation

![WhatsApp Image 2025-10-23 at 10 42 07_86afe3da](https://github.com/user-attachments/assets/676cebe1-7c2f-4c49-b0e9-9d5dcf2f8fbc)


## Result

Thus, the maximum range of a radar system calculated using the Radar Range Equation is successfully verified using Scilab programming.

