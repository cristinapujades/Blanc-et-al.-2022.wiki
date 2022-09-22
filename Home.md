# DAMAKER
## 1. Process
We here include the macros which automatise functions of the Fiji software. They can be implemented just by running the code from the Fiji panel: ``` Plugins > Macros > Edit Macro > Run ```. However, the registration process (detailed in Fig. 1) was not implementable in macro format. After that step, you can use the macros we provide. For example, you can segment the sample stacks with a user-trained algorithm, with the characteristic that each user segments the stack slightly differently, and then average the outputs with the AutoAverage Macro, which will provide a stack representing the shared values among the user-segmented samples. Then, different thresholds can be applied - with the ConsensusThreshold Macro - to isolate the consensus intensity of the signal between the segments. If wanted, another step can be added after registration, the Contextualisation and Intersection Macro (which will provide all calculus options available in the Image Calculator in a batch-friendly macro). In our case, we used the Subtraction operation, which gave as an output a negative imprint of the signal of interest onto the tissue-wide signal selected. With this set of macros, a quantification analysis can also be done. From the thresholded samples, a data sheet with the global quantification values of each stack will be provided in cubic micrometres. In addition, the stacks can also be resliced and analysed to provide a more detailed quantification of each slice along the three body axis. The data sheets obtained, with some slight alterations made, as explained later in this wiki, can be run through the Signal Axis Distribution code (written in R code language) to obtain a plot displaying the signal distribution along the axes. From the same stacks used for the quantification, another average - this time sample-wise and not by users - and threshold can be applied. The purpose of this is to obtain a Model integrated into the atlas with the user bias from the segmentation reduced, which reflects the signal observed from a pool of samples.

## 3. Registration
We here aim to expand and automatise the atlas generation possibilities of Fiji by providing a macro library. To be able to run the pipeline, you should register the stacks following the Fijiyama protocol _(Lowe, et al. 2004)_. We recommend a rigid registration for samples, like in our case, where tissue shape is a characteristic to be analysed - and therefore should not be altered -. This will guarantee that the stacks obtained from the confocal are rotated and translocated to match the position and orientation of the reference sample, but not altered any other way. If in your analysis, tissue shape is not something that needs to be kept unmodified, the non-rigid registration will provide a better fit.

## 3. Graphical User Interface
When most of the macros we provide are executed (like the AutoAverage or ConsensusThreshold), an interface panel (resembling the one on Fig 2.) will appear on the screen. This window contains a file browser where you can select the Input and Output directories for the pipeline to work from, and customise different parameters such as the number of stacks and/or channels that best suit your experiments. Nonetheless, we recommend that the Input and Output file folders share the same directory, as sometimes if they do not match the macros might present some issues when run.

![Fig2_GUI](https://user-images.githubusercontent.com/102226466/191713123-58fe52b2-0c53-4fc3-857b-55f788fd4f26.png)

**Fig 2. Fiji Macro GUI**

## 4. Macros
Along with the macros code provided, a set of coloured boxes around the text inform of the purpose of the selected chunks of code. In an orange box, the interface; in a blue box, inputs of the code; and in a green box, the output of the macros.

### 00. Auto Channel Splitter 
The Auto Channel Splitter Macro takes all multi-channel stacks of a folder directory and splits them into single-channel stacks for each sample.

This macro requires as an Input a folder directory and gives as an Output a set of individual channel stacks named: C + “Channel Number” - “File Name”.tif. In addition, the pipeline can be modified to adjust different numbers of samples and/or trained users. To change it, do so through the GUI that appears after running the macro.

![Fig3_AutoChannelSpliter](https://user-images.githubusercontent.com/102226466/191713212-cd8db499-a0fe-42ca-85db-11fe37750e2a.png)

**Fig 3. Input and Output stacks of the Auto Channel Splitter Macro.** In the left image, we can observe the dual-channel stack of one of the Tg[HuC:GFP; Gad1b:DsRed] embryos we used as an Input. The images on the centre and right are the different channels of signals separated. In the centre (in green) we show channel 1, the isolated HuC signal and to the right (in red), channel 2, the isolated Gad1b signal. The images shown are dorsal maximal intensity projections (dMiP).

![AutochannelSplitter](https://user-images.githubusercontent.com/102226466/180666995-e48d0997-93ed-4f28-aa10-8fd60517a2c4.png)

### 01. AutoSegmentation
The AutoSegmentation Macro segments all multi-channel registered stacks of a folder and leverages the Trainable Weka Segmentation (TWS) 3D _(Arganda-Carreras et al. 2017)_. Each channel going through the pipeline is segmented by all user-trained classifiers, named: C + U + “User Number”.model. This is useful as it isolates a particular signal of interest from all the samples, transforming a stack with pixel values ranging from 0 to 255 to a binary stack consisting of zeros (no signal) and ones (signal) whilst removing background noise from the tissue sample.
As an Input, we have the aligned single-channel stacks, which after going through the pipeline, give back User-Segmented single-channel stacks under the name: User + “User Number” + C + “Channel Number” + “File Name”.tif. Depending on the number of user-trained classifiers wanted or the number of channels in the sample, the settings can be altered through the GUI to suit the necessities.

![Fig4_AutoSegmentation](https://user-images.githubusercontent.com/102226466/191713305-5b8f339f-038b-4cd2-821b-efe5199fbc3a.png)

Fig 4. Input and Output of the AutoSegmentation Macro. What was before a green fluorescent domain with pixel values ranging from 0 to 255, is now a binary stack of an isolated signal generated by one of the four user-trained algorithms. The images shown are dMiP for the raw stack and  dAiP for the segmented stack.

Note that line 43 ``` call(“java.lang.System.gc”); ``` in the code is necessary for it to run, as it clears the memory RAM, avoiding the computer crashing while running the macro.

![AutoSegmentation](https://user-images.githubusercontent.com/102226466/180667007-e0455a13-fbe0-4a61-9b2f-3959584a70ab.png)

### 02. Contextualization and Intersection
The AutoMathOperator Macro allows you to run all Image Calculator functions from a single macro. It contains the operations: Add, Subtract, Multiply, AND, OR, XOR, Min, Max, Average, Difference, Copy and Transparent-zero. They can be selected through a new interface (Fig 5.) which will appear after selecting the regular parameters on the GUI (input and output file directory, number of users, etcetera). In our case, and as shown in Fig 6., we applied the Subtract operation to our samples to obtain a negative imprint of the stack. The macro can only process two stacks at a time. They must be of the same dimensions and not have an inverted LUT (Look up table) for the code to run correctly.

It takes as an input a two-user segmented registered stack, with the first being the Reference channel containing a tissue-wide signal named: User + “User Number”+ C + “Reference Channel Number” + E + “Sample Number”.tif, and the second one a more specific signal strictly located within the first one - the Experimental signal - named: User + “User Number”+ C + “Experimental Channel Number” + E + “Sample Number”.tif. As an output you will get a stack named: User + “User Number” + C + “Output Channel Number” + E + “Sample Number”.tif.

![Fig5_GUI_ContextualisationandIntersection](https://user-images.githubusercontent.com/102226466/191713480-e3e09e1f-c003-4757-8a21-ad996f0846fe.png)

**Fig 5. AutoMathOperator macros Interface. **

![Fig6_Contextualisation](https://user-images.githubusercontent.com/102226466/191713543-0e06d19b-c8ac-4aa3-a1f6-5b2020410265.png)

**Fig 6. Inputs and Output of the AutoMathOperator Macro: Subtraction.** There is now an imprint (within the white domain) where the desired signal (channel 2) overlaps the tissue-wide one (channel 1), the outcome is  the experimental signal subtracted to the reference one. The images are dAiP of the corresponding stacks.

![AutoMathOperator](https://user-images.githubusercontent.com/102226466/180667021-965b87bb-ec75-4034-909a-c4dcb48fcf3c.png)

### 03. User Average
The AutoAverage Macro gives the mean of the different intensities of signal a selection of stacks gives. The averaged stacks are those saved in the folder selected as an Input. The purpose of this is to get a single stack representing the signal of a whole set. It also transforms a binary sample into stacks with pixel values ranging from 0 to 255. 

All the stacks averaged must be of fitting dimensions, resolution and contain a similar number of slices. 

Moreover, this macro allows for two types of averaging processes: When a User Average is wanted, once the GUI appears after running the macro, the number of Users must be introduced (must be above 0). However, if you want to run a Sample Average, the number of users typed into the GUI must always be zero. 

![Fig7_UserAverage](https://user-images.githubusercontent.com/102226466/191713664-31621583-9ea4-48f7-a9f3-5ee787e2ca42.png)

**Fig 7. Input and Output of the AutoAverage Macro: Average among users.** Contextualised stacks from individual user segmentations (left image), become a stack with the average of all the user’s segmentations (right image). As an Input we only show one example of all the stacks introduced to the pipeline, the User1, Channel 3, Sample 3 (User1C3E3.tif).The images are dAiP of the stack.

![Fig8_SampleAverage](https://user-images.githubusercontent.com/102226466/191713722-696d088b-f195-4cc0-86dc-97c7db1d2494.png)

**Fig 8. Outputs of the AutoAverage Macro: Average among samples.** (left image) average of the user segmentation of sample 3. On the right side, the averaged stack obtained from  all user-averaged threshold samples. The images are dAiP of the corresponding stacks.

### 04. Threshold
The ConsensusThreshold Macro applies a threshold to all files within a folder, in order to obtain a stack representing the different levels of consensus selected. You can choose through the interface the number of thresholds to apply to the stacks, and the pipeline will calculate the ranges each threshold encompasses, considering the minimum value 0 and the maximum 255.

This macro is useful when deciding which should be the minimum number of identical signals required to consider a stack valid. By applying different levels of threshold to the same stack, we can compare which consensus suits the analysis best. Moreover, the usefulness of a 4 out of 4 threshold is arguable because, for example, in the case of an averaging among users only the smallest segmentation will be left effectively cancelling the user bias compensation. 

As an input, you should add a file directory containing the stacks and, after running the macro, will have an output of a binary stack representing the different threshold levels. 

![Fig9_Threshold](https://user-images.githubusercontent.com/102226466/191713846-a6ea273b-eb1f-4646-8119-bf84ac8ac2a9.png)

**Fig 9. Outputs of the ConsensusThreshold Macro.** Here are displayed  the dAIP images of the stacks obtained after thresholding the Sample Average Channel 3 stack, each with a different amount of matching signals (ranging from threshold level 1 - just one stack must contain it for it to be shown -, to a consensus of 5 - meaning all of them must share a signal, pixel value of 255 -). As an outcome, the output stack will consecutively display a smaller signal domain (in white) as the threshold levels increase. In the case of a normal signal, the higher the threshold, the more selective we are with the signal. However, as we used a negative imprint of the experimental signal, the logic is inverted. The more selective we are (for example 4.5 threshold) the smaller the white domain will become, and therefore the experimental signal (in black) wins space and becomes more unspecific. 

![Threshold](https://user-images.githubusercontent.com/102226466/180667042-3687076f-2521-4e02-a0d9-31888f87e7ae.png)

### 05. Global Quantification
The Multi Threshold Global Quantification Macro, as the name implies, quantifies the total volume of each stack located in a folder directory. It first establishes a threshold corresponding to the user consensus and then runs the Fiji 3D Object Counter. After, it sums up the volume of each object within the stack and saves the resulting value in a data sheet named: (Consensus level) + “File Name”.xlsx.

The pipeline has as an Input a folder directory containing a series of stack files. In our case, the User-Averaged stack. After running through the algorithm, we obtain (output) a data sheet with a set of values containing the signal’s volume of each stack in cubic micrometres (μm<sup>3</sup>).

You should edit the settings of the 3D object counter to compute only volume measurements before using the macro. Make sure that the parameters found in Analyze > 3D OC Options, match the selection shown in Fig 10. If you leave the parameters as default, the output will be a results table unreadable for the macro. 

![Fig10_3D-OCSetMeasurments](https://user-images.githubusercontent.com/102226466/191714060-1182412a-b0c9-4e7d-b08b-83d550787a4f.png)

**Fig 10. 3D OC Options Panel.** 

![globalQuant1](https://user-images.githubusercontent.com/102226466/180668166-bab065da-4e29-4111-9a8e-333c6c8a7121.png)
![globalQuant2](https://user-images.githubusercontent.com/102226466/180668168-966bb674-6331-48ba-8060-ea68268a5f99.png)

### 06. Slice by Slice Quantification (Axis Distribution)
The Slice-by-slice Quantification Macro quantifies the volume, not of the whole sample but that of all individual slices. It takes the values along the three body axis of each binary stack (oriented in a dorsal view) of a folder, runs them through the Fiji 3D Object Counter and gives back a data sheet with the volume in cubic micrometres (μm<sup>3</sup>) of the signal displayed in each individual slice.

The Fiji 3D Object Counter is unable to run if a slice of it is empty. We provide the settings for the Zebrafish hindbrain observed at 48 hpf and 72 hpf. If the model you are sampling differs in size, organ type or species, the macro code must be adjusted. You can do so by assessing the beginning and end slices of the tissue along the different axes. Another solution, in case the signal analysed is of really low volume within a larger one, is to use the negative imprint of the smaller one onto the larger one and compute the difference afterwards.

The pipeline gets as Input a binary stack and, after running gives back (output) a data sheet named: “Body Axis” + “File Name”.xlsx.

![Fig11_RCode](https://user-images.githubusercontent.com/102226466/191714149-88959ef7-0c5b-48a3-a962-c9ab4d4d1feb.png)

**Fig 11. Slice-by-slice Quantification plotted with R code.** In the figure, we see at the top part a representation of the axis direction of each of the slices, and under them, the resulting plots of the quantification. The measurements are displayed as the ratio of channel 2 over channel 1. From left to right, antero-posterior, dorso-ventral and lateral medio lateral slices and their designated plots are represented.

![Auto3axis1](https://user-images.githubusercontent.com/102226466/180668178-a9339c66-3ee4-43d6-857c-50256dc8abab.png)
![Auto3axis2](https://user-images.githubusercontent.com/102226466/180668184-782184ed-ea21-42e0-bc83-4980cd6e14e6.png)

### 07. Channel Merge
The Channel Merge Macro combines two individual channels of samples into a single stack. It does so throughout all files of a folder. With this, we obtain back a dual-channel stack, as we had at the beginning.

All items to be merged must be of fitting dimension (physical size, resolution and number of slices) and must not have an applied inverted LUT.

As an Input, we have files named: C + “Channel Number” + E + “Sample Number”.tif, and the macro gives back as an Output a set of stacks named: E + “Sample Number”.tif. Moreover, the code can be modified to adjust a different number of samples. To change it, it can be done directly through the GUI after running the macro.

![Fig12_ChannelMerge](https://user-images.githubusercontent.com/102226466/191714232-78f47525-639f-43dd-b0a1-d70f6fef96f4.png)

**Fig 12. Inputs and Output of the Channel Merge Macro.** We obtain a merged stack of both channel signals. In green, channel 1 represents the HuC signal, and in magenta, channel 2, represents the Gad1b signal of the User-Averaged Merged-Channel Sample 3. 

![ChannelMerge](https://user-images.githubusercontent.com/102226466/180668241-8f249b69-f17a-4031-86ad-6dd84f5edd81.png)


## 5. Signal Axis Distribution (R code)
The R code  processes the data sheets obtained from the different quantification macros. By setting your working directory to the file folder of the .xlsx files (code line 3) and calling your file (“FileName.xlsx” in line 4), you should be able to open the data sheets with the R code and run the pipeline.

For the code to be able to read the data sheets, the file should be in the same directory the user sets as the working directory ``` setwd("Add Working Directory of File") ```. Moreover, note that the file suffix of the data sheet should be .xlsx (``` file < - “FileName.xlsx” ```) and no other version of a similar format (like .xls). It has to be taken into account that the data sheets obtained from the Global Quantification Macro are not arranged in a way that is readable for the code. Some changes (as detailed below) must be made:

![image](https://user-images.githubusercontent.com/102226466/180613240-cba5b36a-6700-4bf5-aaca-99d1752a6334.png)

1. The data sheets obtained contain a single column of values corresponding to the quantification of a particular CnEn, and a set of rows corresponding to the quantification in cubic micrometres (μm<sup>3</sup>). Said columns have to be merged manually to create a new data sheet with a column for each sample and its two channels. Moreover, a third column needs to be added after each set of channels, containing the average of the two.

![image](https://user-images.githubusercontent.com/102226466/180613274-c28914cb-ff8d-491b-9a03-ba68252e7756.png)

2. A new datasheet needs to be created. Inside it, each sheet must be named in a particular manner, corresponding to the body axis it refers to. For example, the Antero-Posterior axis (output and original file name: AP + “File Name”.xlsx) columns should be in a sheet named: AP; and substitute the “AP” in the Dorso-Ventral axis one with DV and for the Lateral-Medio-Lateral in one with LML.

![image](https://user-images.githubusercontent.com/102226466/180613298-f740874b-4d53-4d27-8071-c5516a011dd1.png)

3. Inside each sheet, a particular structure must be established. Firstly, there can be no titles to the columns, meaning the first row should be the value of the first slice. Secondly, the first column should be the slice number each row refers to.

As an Input, the pipeline requires the data sheet (with the format mentioned above) to be able to compile the plots. As an output, you will obtain a set of graphics detailing the quantification values of each slice, sample and body axis. For example, these are the three plots obtained after the quantification of the slice-by-slice 2.4 Threshold samples:

![Fig13_RCode](https://user-images.githubusercontent.com/102226466/191714319-1b8ebfda-afed-4aa6-9d04-4987f74026c8.png)

**Fig 13. Slice-by-slice Quantification plotted with R Code.** On the three different plots, we see the distribution of the gad1b signal along the three axes (AP left, DV central, and LML right) of the Zebrafish hindbrain observed at 72hpf. Each sample (E) is represented with a particular colour (E1 in purple, E2 in mint, E3 in cyan, E4 in green, and E5 in yellow). We can also plot a tendency of the distribution (npFit, blue line) and the average distribution among different users (Average, red segmented line).

## 6. Tissue Shape (Python Script)
The python script we provide here takes as input .obj files that can be obtained by simply saving a stack as wavefront.obj in Fiji. The code script leverages several libraries you must install on your python build before running the code. You can find the list of libraries to install in the initialisation/import part of the code (PySimpleGUI, vedo, etcetera).

This script applies a slight smoothing and measures the signed distance between the two meshes. It outputs a series of images corresponding to the 360º rotation of the reference model, on which was applied: a colour map corresponding to the measured distance to the experimental model in the corresponding location, a histogram plot of the measurements counts and a raw excel sheet containing all the measurements. It is important to note that the number of measurements directly depends on the quality of the model. The better the quality of the model, the more measurements will be made. 

We do not necessarily advise analysing the highest quality model, as it will be time-consuming, and Excel cannot display more than 1.4 million lines in a single file. 

The colour map can be adjusted to the types of differences you expect to observe, especially the range of the colour scale and the minimum and maximum values for each of the colours. For example, we here decided to display the measurements in between the range of -1 to 1 micrometres (μm<sup>3</sup>) as white, everything above 1, in a gradient from white to blue until 40μm<sup>3</sup>, after which the colour was set to solid blue. The output images can also be adjusted for camera position and angle. 

The scripts save the 360º rotation as a video on Linux and Mac operating systems but as a series of images in Windows due to a problem with the compatibility of the FFMPEG package. Smoothing can be adjusted by modifying the number of iterations or removed (``` delete .smooth(niter=60) ``` lines 131 and 132).

