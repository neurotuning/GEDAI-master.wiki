# Using the interface

## Import dataset and preparation

After importing your EEG data, go to `Edit -> Channel locations` to import channel labels/locations. 

Make sure that: 
* EEG channel labels (e.g. "Fp1", "Fz", etc without any trailing characters) 

or

* EEG channel locations (e.g. XYZ coordinates) 

are present in the EEG.chanlocs structure.


In this tutorial, we use the example dataset located in the `example data` folder:  [./example data/empirical_NOISE_EOG_EMG.set](https://github.com/neurotuning/GEDAI-master/blob/main/example%20data/empirical_NOISE_EOG_EMG.set), which is already prepared with channel location information. The figure below illustrates the EEG signals from this example dataset.

<img width="802" height="554" alt="data_preview" src="https://github.com/user-attachments/assets/f7d64a75-de40-4a53-8a62-89946d59b104" />

_**Figure 1**. Example data_


## Run the pipeline

Launch the GEDAI plugin by selecting it from the menu, then click OK to proceed.

<img width="472" height="412" alt="inteface" src="https://github.com/user-attachments/assets/ec795c80-a5fa-43aa-a81f-e32668df4e46" />

_**Figure 2**. GEDAI graphical user interface_

### Parameters setting (Optional)

* **Denoising strength**: Variable determining deartifacting strength. 
> 1. **"auto"** _[Default]_
> 2. **"auto+"**: Stronger threshold, might remove more noise at the expense of signal
> 3. **"auto-"**: Milder threshold, might retain more signal at the expense of noise.

* **Leadfield matrix**: Matrix used as a reference for deartifacting.
> 1. **"precomputed"** _[Default]_: Use a BEM leadfield for standard electrode locations precomputed through OPENMEEG (343 electrodes) based on 10-5 system. 
> 2. **"interpolated"**: uses the precomputed leadfield and interpolates it to non-standard electrode locations. 
> 3. Customizing your own covariance matrix: you can input a "custom" covariance matrix (with dimensions channel x channel) via a MATLAB variable; this option is only available when calling the GEDAI function from the command line (see [Using the command line](#using-the-command-line)).

* **Epoch size** _[Default:12]_: Number of wave cycles for each wavelet band.

* **Low-cut frequency** _[Default:0.5]_: High-passing the data when GEDAI denoising is recommended (e.g. set the low-cut frequency = 0.5 Hz).

* **Reject bad epochs** _[Default: false]_: If you prefer to reject very "bad" epochs during denoising (i.e. prevent GEDAI from cleaning them), they can be removed using their ENOVA (Explained Noise Variance), which is bounded between 0 and 1. The ENOVA is the variance explained of the noise removed by GEDAI, expressed as a proportion of the variance of the original EEG data. The default ENOVA threshold (e.g. 0.9 _[Default]_) removes epochs with more than 90% noise variance, while a more aggressive ENOVA threshold (e.g. 0.3) would remove all epochs > 30% noise.

* **Parallel processing** _[Default: true]_: Whether to use parallel ('multicore') processing depends on your computer's performance.

* **Artifact visualization** _[Default: true]_: Whether to pop up the plot after preprocessing. 

# Output

## Plot


After preprocessing is completed, the EEG signal is displayed automatically if the `Artifact visualization` is selected. Blue traces represent the cleaned data, whereas red traces correspond to the original signals.

<img width="802" height="554" alt="data_clean" src="https://github.com/user-attachments/assets/17cdac5d-da47-4c99-b5c1-b508625d56ca" />

_**Figure 3**. Default output plot in mode superposition_

As indicated in the `Keyboard shortcuts`, the noisy part removed by gedai can be visualized by pressing `[d]`; to display the original or the cleaned new data, press `[o]` or `[n]` respectively; Press `[b]` to return to the default superposition view, which allows direct comparison between the original and cleaned signals.

<img width="400" height="270" alt="diff" src="https://github.com/user-attachments/assets/46f235f1-cfcf-42ab-8b62-ac4081854b06" />  <img width="400" height="270" alt="new" src="https://github.com/user-attachments/assets/ac4887c9-10c5-40ae-bbe9-a924ae372eed" />  <img width="400"  height="270" alt="old" src="https://github.com/user-attachments/assets/eca9fccd-6284-48a9-9c72-0297ded4b6dd" />

_**Figure 4**. Output plots in mode difference/cleaned/original_

## SENSAI Score and ENOVA Score

The **SENSAI Score** (% alignment to the theoretical leadfield) and **ENOVA Score** (% noise variance removed) are printed in the Command Window. Both scores serve as quantitative measures of denoised data quality. A detailed explanation of these results can be found in our paper.

<img width="418" height="364" alt="scores" src="https://github.com/user-attachments/assets/ef136a4f-7064-451b-a6a0-d7ec648784e0" />

_**Figure 5**. SENSAI Score and ENOVA Score outputs_

## Clean EEG

The cleaned dataset can be created and saved in EEGLAB data structure via the pop-up window.

<img width="753" height="299" alt="saveset" src="https://github.com/user-attachments/assets/b01c6599-7620-4255-b713-0b30d41cd8fa" />

_**Figure 6**. pop_newset( ) window_

***

# Using the command line

It is simple to use GEDAI from the command line by directly calling the `GEDAI()` function.

* Example 1: Using all default values (and no bad epoch rejection)

> `[EEG] = GEDAI(EEG);`


* Example 2: Defining some parameters

> `[EEG] = GEDAI(EEG, 'auto', 12, 0.5, 'precomputed', true, false, 0.9);`

* Example 3: Using a "custom" [channel x channel] reference matrix 

> `[EEG] = GEDAI(EEG, 'auto', 12, 0.5, your_refCOV);`

More information can be found in the `./GEDAI.m`


