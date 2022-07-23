# Introduction
Modern technology has evolved to a point where we are able to acquire, with advanced microscopes, precise and high-resolution images. However, to process such amounts of complex information, we usually resorted to manual protocols of analysis, which are very time-consuming. In addition, manual processing of the data introduces user bias and a lack of reproducibility. Therefore, automation of the analysis and reduction of processing time should become on of the main objectives of the field. 
To overcome the limitations mentioned above, several computational tools like FIJI - a common platform for biological-image analysis used nowadays - have been established in the research community. We have choosen FIJI (It’s Just Image J) (Schindelin et al. 2012) as our main tool for this project, it contains the largest set of plugins available, a great variety of functionalities and allow creation of macros to automate some of the processes.
The main focus of this project is to create a pipeline to generate a standardised image analysis protocol to allow the comparison of samples from different experimental setups. Here we propose a set of macros for FIJI, which automatize the processing of the samples, analysis of stacks and quantify 3D volumes. With computational approaches like this one, the user bias of the analysis can be significantly reduced. 
Despite having reduced the human bias, there is still a bias that comes from the segmentation process of the stacks itself. More specifically it is introduced by the user-supervised training of the auto-segmentation algorithm. To reduce it, the pipeline runs through, in our case, four user-trained algorithms which are later averaged and thresholded to achieve a closer-to-reality segmented sample,  capable of compensating for this bias. 
With the Digital 3D-Atlas MAKER (DAMAKER) we created a digital 3D processing method useful for investigating the temporal and morphogenetic changes in the hindbrain of Zebrafish embryos (Blanc et al. 2022, unpublished). We have developed a series of macros in ImageJ Macro language with which we implemented new functionalities in FIJI as well as automatized some of the preexisting ones, to make more efficient the image processing. 
Moreover, the pipeline is flexible to modifications to fit different experimental batches, organs and/or model organisms. To do so requires little to no coding language knowledge, meaning this tool suitable for all researchers regardless of their computational skills. 
We also provide an R Code tool that plots the data obtained in some of the outputs. And a python script to analyze the shape of the 3D models obtained through the pipeline.

![image](https://user-images.githubusercontent.com/102226466/180606064-5ddbed93-e7c0-4d2b-8d63-2dae5153aaf5.png)

Fig 1. DAMAKER image analysis pipeline diagram. (A) Processing: The user will manually select, crop and flip the stacks to be registered. Once automatically registered, the aligned single-channel stacks will be automatically processed with a trained segmentation algorithm, using the Segmentation Macro, and give back a user-segmented single-channel stacks. From here, an option is to either obtain contextualized single-channel stacks with the Contextualization Macro or skip that step and average the user segmented samples and run them through a threshold (User Average and Threshold Macros). When these steps are finalized, we obtain a binary sample single-channel stack. (B) Quantification: From the Binary sample single-channel stacks with the Global Quantification Macro we obtain a Datasheet with the volume of signal in each sample stack. From the same stack (Binary sample single-channel) throughout the pipeline we can reslice it and run a slice-by-slice quantification, obtaining a set of Datasheets detailing the Signal axis Distribution of the samples. (C) Model generation: Again from the Binary sample single-channel stacks after Sample Averaging and submitting them through a threshold, we obtain a resulting stack, a model of quality assessment and a model integrated into the atlas.
In red text we can see represented the process or macros, in black text the items either the user or the system will provide, in black squares, the stacks or images and in white squares the data sheets. 

# DAMAKER
## 1. Process
We here include macros that automatize functions of the Fiji software. They can be implemented just by running the code from the Fiji panel: Plugins > Macros > Edit Macro > Run. 
However, the registration process (detailed in Fig. 1) was not implementable in macro format. After that step, you can use the macros we provide. For example, you can segment the sample stacks with a user-trained algorithm, with the characteristic that each user segments the stack slightly differently, and then average the outputs with the User Average macro, which will provide a stack representing the shared values among the user segmented samples. Then, different thresholds can be applied - with the Threshold Macro - to isolate the consensus level between segmentations.
If wanted, another step can be added after registration. The Contextualisation or AutoMathOperator macro (which will provide all options of calculus provided by the Image Calculator in batch friendly macro).  In our case, we used the Substraction operation, which gave as an output a negative imprint of the signal of interest onto the tissue-wide signal selected. 
With this set of macros, a quantification analysis can also be done. From the thresholded samples, a data sheet with the global quantification values of each stack will be provided in cubic micrometres. In addition, the stacks can also be resliced and analyzed to provide a more detailed quantification of each slice along the three body axis. 
The data sheets obtained, with some slight alterations made, which are explained later in this wiki, can be run through the Signal Axis Distribution code (R Code language), to obtain a plot displaying the signal distribution along the axes.  
From the same stacks used for the quantification, another average - this time sample-wise and not by users - and threshold can be applied. The main purpose of this is to obtain a Model, which can be integrated into the atlas, that has the user bias from the segmentation reduced and reflects the signal observed from a pool of samples.
 
## 2. Registration
we here aim to expands and automatises the atlas generation possibilities of Fiji by providing a macro library. To be able to run the pipeline, the user should register the stacks as the Fijiyama protocol (Lowe, et al. 2004) explains. 
Moreover, we recommend that for samples, like in our case, where tissue shape is a characteristic to be analyzed, the registration is kept to rigid. This will guarantee that the stacks obtained from the confocal are not altered to fit a certain size, but just rotated and translocated to match the position and orientation of the reference sample. 
If tissue shape is not something that needs to be preserved for your analyses, the non-rigid registration will provide a better fit. 

## 3. User graphical Interface
When macros (like the Average or Threshold) are executed, an interface panel will appear on the screen. This new window contains a file browser in which you can select the Input and Output directories you want the pipeline to use and also edit certain parameters such as the number of stacks or channels that best suit your requirements. 
Nonetheless, we recommend that the Input and Output file folders are the same, as sometimes when they do not match the macros present some issues when run. 
![image](https://user-images.githubusercontent.com/102226466/180609227-4168d695-eea9-4fd9-9ef0-7bcd35f87661.png)

Fig 2. Fiji Macro GUI

## 4. Macros
Along the code provided with the macros, a set of colored boxes arround the text inform of the purpose of the selected chunks of code. In black text, the code; in red text, the changes that can be made, in a yellow box, the interface; in a blue box, inputs of the code; and in a green box, the output of the macro. 

### 00. Auto Channel Splitter 
The AutoChannel Splitter Macro takes all multi-channel stacks of a folder direrctory and splits them into single-channel stacks of each sample.

The Macro requires as an Input a folder directory and gives as an Output a set of individual channel stacks named: C + “Channel Number” - “File Name”.tif. The output can be modified to adjust different numbers of samples and/or trained users. To change it, it can be directly done through the interface on the screen after running the macro.

![image](https://user-images.githubusercontent.com/102226466/180609352-2a1a961d-c5f7-4a7d-9bed-9d68ceacb9a9.png)

Fig 3. Input and Output stacks of the Auto Channel Splitter Macro.On the top image, we can observe a dual channel stack we used as an Input. The images on the center and bottom, are the different channels of signals separated. On the center (in green) we show channel 1, and at the bottom (in red), channel 2.The images are taken after a dMiP is applied to the stack. 

![image](https://user-images.githubusercontent.com/102226466/180611705-4964aca1-ddc3-44d0-855b-e2e8811d6d3b.png)
![image](https://user-images.githubusercontent.com/102226466/180611590-105bfd3d-919e-4945-851c-cb721a2b1b2a.png)
![image](https://user-images.githubusercontent.com/102226466/180611669-b115fff4-e24b-4e7d-b853-006de7bb8ec0.png)


### 01. AutoSegmentation
The Autosegmentation Macro has the purpose of segmenting all multi-channel, registered and aligned staks of a folder and leverages the Trainable Weka Segmentation (TWS) 3D (Arganda-Carreras et al. 2017). Each channel going through the pipeline will be segmented by all user-trained classifiers named: C + “Channel Number” + U + “User Number”.model. 
This is useful as it isolates a particular signal of interest from all the samples, transforming a stack with pixel values ranging from 0 to 255, to a binary stack of zeros (no signal) and ones (signal), while also removing background noise from the tissue sample.

As an Input we have the aligned single-channel stacks which after going through the pipeline give back  User-Segmented single-channel stacks under the name: User + “User Number” + C + “Channel Number” + “File Name”.tif. Depending on the number of user-trained classifiers wanted, or the number of channels used in the sample, the code can be altered through the interface to suit the necessities

![image](https://user-images.githubusercontent.com/102226466/180609548-6f2fb2d7-691d-497b-9807-8b726bdfdff3.png)

Fig 4. Input and Output stacks of the AutoSegmentation Macro. As seen in the stacks, what was before a green fluorecent domain with pixel values ranging from 0 to 255 Is now a binary stack of an isolated signal generated by a four user-trained algorithm. The images are taken after a dMiP, for the aligned raw stacks, and an dAiP, for the segmented stacks, is applied to the stack. 

Note that the code line 43 call(“java.lang.System.gc”); is necessary to run the code, as it clears the memory RAM, avoiding crashing of the computer while running the macro.  

![image](https://user-images.githubusercontent.com/102226466/180611750-e37c4936-cd14-4c1e-ba78-ce816bf6ef0e.png)
![image](https://user-images.githubusercontent.com/102226466/180611768-b3554902-54ce-4e36-82a6-91e30b630bf7.png)
![image](https://user-images.githubusercontent.com/102226466/180611805-cfe0fe66-1975-4e0d-8fae-e06606ac6452.png)
![image](https://user-images.githubusercontent.com/102226466/180611822-1a1864c4-dc40-4948-9b7c-5e61c0ad833b.png)


### 02. Contextualization and Intersection
The Batch Operator Macro allows the user to run any of the Image Calculatior functions in one same macro. It contains the operations: Add, Subtract, Multiply, AND, OR, XOR, Min, Max, Average, Difference, Copy and Transparent-zero. They can be selected through an interface panel which will appear after selecting the parameters (input and output file directory, number of users, etcetera). 
In our case, and as it is shown in Fig 5., we applied the Substract operation to our samples. By doing particular operation operation, and doing it tissue-wide, we obtain a negative imprint of the stack which also matches the whole sample and the outcome is as close to reality as possible and not missmatched due to differences of size in the samples.

The macro can only process two stacks at a time. Stacks must not have applied an inverted LUT (Look up table) for the code to run. 

It takes as an input a two-user segmented registered stack, with the first user containing a tissue-wide signal named: User + “User Number”+ C1E + “Sample Number”.tif, and the second one a more specific signal strictly located within the fisrt one named: User + “User Number”+ C2E + “Sample Number”.tif. 
As an output you will get a stack named: User + “User Number”+ C + “Channel Number” + E + “Sample Number”.tif.

![image](https://user-images.githubusercontent.com/102226466/180609618-9db23db3-245a-4116-a9b8-9f457ac9fd69.png)

Fig 5. Input and Output stacks of the Batch Operator Macro, Substraction. As seen in the stacks, there is now an imprint (in white domains) of where the desired signal (channel 1) overlaps the second one (channel 2), representing the signal of C1 minus C2; and channel 2 signal in the black domain. The images are taken after an dAiP is applied to the stack. 

![image](https://user-images.githubusercontent.com/102226466/180611876-ed748cab-097d-4ee5-bb0d-3bbfabdd9d90.png)
![image](https://user-images.githubusercontent.com/102226466/180611888-6083ecb2-a862-4f03-9448-aada219b1fda.png)
![image](https://user-images.githubusercontent.com/102226466/180611907-7bc3c92e-d253-4f12-adb0-ee5d0e4bea7d.png)


### 03. User Average
The User Average Macro allows the user to make an average among users of the different signals of a variety of channels (selected) of each folder of stacks.
The purpose of this process is to get a single stack contaning an average of the initial singnal of interest registered by the samples. With this we can have an aproximate representation of what qualities all sample stacks possess. It transforms what where before binary samples into stacks with a range of pixel values between 0 and 255

All the stack averaged must be of fitting dimension. They must contain a similar number of slices, have similar dimensions and resolution. 
If a User Average is wanted, the number of Users selected in the interface must be above zero and equal to the number of Users that want to be averaged for each stack. 
If you want a Sample Average, then the numbers of Users selected in the interface must be zero. Moreover the Name string should be that of all files wanted as input without C + “Channel Number” + E + “Sample Number”.tif

![image](https://user-images.githubusercontent.com/102226466/180609705-9c0265e5-235a-42c0-990c-1c2984c82d30.png)

Fig 6. Input and Output stacks of the User Average Macro. As seen in the stacks, what was before (top image) a contextualized stack of just one user, after the pipeline we obtain a stack with the average of both signals (positive and negative imprint) of the stacks (botto image). The images are taken after an dAiP is applied to the stack.

![image](https://user-images.githubusercontent.com/102226466/180611944-6942845c-df6a-494e-b32a-cf8632fa332a.png)
![image](https://user-images.githubusercontent.com/102226466/180611956-bcdd745b-4ea2-440f-8e82-3e6a74b29df0.png)

### 04. Threshold
The Threshold Macro allows the user to filter or threshold all files within a folder and obtain a stack representing different levels of consensus selected. The user can choose through the interface the number of thresholds they want to apply to the stacks.  

This is particularly useful when deciding which is the minimum amount of identic signals to consider a stack valid. By having different thresholds of the same stack we can compare which consensus will suit best the analysis. 

As an input the user should add a file direcory containing the User Averaged stacks. After runing the pipeline, we will have an output of a binary stack representing the different thresholds.

![image](https://user-images.githubusercontent.com/102226466/180609747-03e7c6dd-1423-477a-b2dc-d9178357c2df.png)

Fig 7. Input and Output stacks of the User Threshold Macro. On the stack to the left we can observe a stack that matches the threshold 2.4. What this means is that, to output this stack at least two of the images match for each pixel. For the center stack, a 3 out of 4 threshold was established. On the las stack, the one on the right, a threshold of 4 out of 4 pixes to match was establish. What this implies is that fewer pixels will be equal in all of them and therefore, the output stack will display a relatively smaller signal domain (in white). The images are taken after an dAiP is applied to the stack.

![image](https://user-images.githubusercontent.com/102226466/180609796-ea3d0af2-46a3-4aa0-9b2c-33710ced6467.png)

Fig 8 Input and Output stacks of the Threshold Macro. What we can see in this figure is that the more we increase the sample consensus required to select a signal, the more the domain of the signal is reduced. For Threshold 1.5, only one of the stacks needs to display the signal for it to be selected. However, as in case of Threshold 5.5, all samples are required to display a signal (pixel value 255) for it to be selected. The images are taken after an dAiP is applied to the stack. 

![image](https://user-images.githubusercontent.com/102226466/180611993-3f00cf64-1c95-4d37-a19c-53e82cd02cf7.png)
![image](https://user-images.githubusercontent.com/102226466/180612003-85f3c61e-bde2-4db0-be8a-f81c318a56b2.png)
![image](https://user-images.githubusercontent.com/102226466/180612017-9f8c374e-a560-4275-9096-3ed741ee724d.png)

### 05. Global Quantification
The Global Quantification Macro is a useful tool to quantify the total volume of each stack located in a folder directory. It first stablishes a threshold corresponding to the user consensus and then runs the FIJI 3D Object Counter. After it sums up the volume of each object and saves them in a data sheet named: (Consensus level) + “File Name”.xlsx. 

The pipeline has as an Input a folder directory containig a series of stack files. In our case the User Averaged stack. After running through the algorithm, we obtain (output) a Data sheet with a set of values containing the volume varaible of each stack in cubic micrometers (μm3). 

![image](https://user-images.githubusercontent.com/102226466/180612057-8d3d479a-8fb9-42a2-b3cb-cd50176b6f84.png)
![image](https://user-images.githubusercontent.com/102226466/180612071-4b6eb0ff-fc61-44e2-87ae-59c0c9decefe.png)
![image](https://user-images.githubusercontent.com/102226466/180612105-6c2573a7-5294-4686-87ba-6c16b6f4b6c8.png)
![image](https://user-images.githubusercontent.com/102226466/180612176-31df0e20-98af-4a07-b0c7-6944d4aced80.png)
![image](https://user-images.githubusercontent.com/102226466/180612200-2ad02f11-6620-47bb-accb-5943820a10ef.png)
![image](https://user-images.githubusercontent.com/102226466/180612217-3100d86e-6f73-46cd-a7c0-462ef8ee5298.png)
![image](https://user-images.githubusercontent.com/102226466/180612249-26acc1e2-a092-4a3f-a618-7625f0a0fa0f.png)
![image](https://user-images.githubusercontent.com/102226466/180612259-821acba0-0eac-4fdc-89b0-d7f360fc4ef2.png)

### 06. Slice by Slice Quantification (Axis Distribution)
The Slice-by-slice Quantification Macro quantifies the volume, not of the whole sample but of every slice of it. It takes the values along the three body axis of each binary stack (oriented in a dorsal view) of a folder and runs it through the FIJI 3D Object Counter, to give back a Data sheet with the volume in cubic micrometers (μm3) of the signal emmited on each slice. 

The code needs to be adjusted in order to fit the size of the sample. The reason behing this is that the FIIJI 3D Object Counter is uanble to run if a slice of the sample is empty. 
We already provide the user with two basic models of Zebrafish 48 hpf and 72 hpf. If the models the user is sampling differ on size, organ or species, the code should be corrected

The pipeline gets as Input a binary stack and after running gives back (output) a Data sheet named: “Body Axis” + “File Name”.xlsx.

![image](https://user-images.githubusercontent.com/102226466/180609872-9dbea809-6185-44bc-a280-cd7d894b1361.png)

Fig 9. Slice-by-slice Quantification ploted with R Code. On the figure we can see at the top part a representation of the axis direction of each of the slices. At the bottom, the resulting plots of the quantification. The mesaure is done with the ratio between channel 2 and channel 1. From left to right the antero posterior, dorso ventral and lateral medio lateral slices ans its designated plots are represented. 

![image](https://user-images.githubusercontent.com/102226466/180612370-9496355a-f2e3-44c8-9bfe-af86ca00e5a7.png)
![image](https://user-images.githubusercontent.com/102226466/180612392-b0b5d421-75da-4958-8365-07e3c0c762f4.png)
![image](https://user-images.githubusercontent.com/102226466/180612417-3dd5e57a-0d48-43b5-8a0f-60f278d1b0bf.png)
![image](https://user-images.githubusercontent.com/102226466/180612435-b497a649-ff02-4ce6-9c84-adc32bd607a5.png)
![image](https://user-images.githubusercontent.com/102226466/180612456-bdf66299-6df7-45ed-8d17-9c2f512c9727.png)
![image](https://user-images.githubusercontent.com/102226466/180612469-cba4aa7e-6e71-4e0d-afaf-25ceb2ab03fe.png)
![image](https://user-images.githubusercontent.com/102226466/180612499-b5d14449-0da7-4e61-89e0-f38a847b1340.png)
![image](https://user-images.githubusercontent.com/102226466/180612530-c74ed47a-5e12-4fd7-a84e-f5714b071ed2.png)

### 07. Sample Average
The Sample Average Macro allows to make the average between a selected number of samples for two channels UserAveraged Threshold.
The utility for this is to have a simplified stack of your samples in where all qualities expressed in each one are now represented collectively.

As an Input we select the files named UserAveraged + “Channel Number” + E + “Sample Number”.tif. After running them through the pipeline we obtain a Sample Averaged single-channel stack named: SampleAveraged + C + “Channel Number”.tif.

Through the interface the user can change the input name the code wi seach for. To suit the names of the files.

![image](https://user-images.githubusercontent.com/102226466/180609924-feb86db9-7747-4cb1-948d-a0533447636c.png)

Fig 10. Input and Output stacks of the Sample Average Macro. As seen in the stacks, what was before (top image) was an average of the stacks the different users sliced. On the bottom one, we find the output, an averaged stack of all the samples displaying a closer-toreality stack. The images are taken after an dAiP is applied to the stack. 

![image](https://user-images.githubusercontent.com/102226466/180612607-347f0fe8-d772-41c5-a253-6f7bd9194193.png)
![image](https://user-images.githubusercontent.com/102226466/180612629-2f5e5816-e1da-4ddc-81c2-4549f1fb501c.png)
![image](https://user-images.githubusercontent.com/102226466/180612641-135114f8-4dcc-4667-a82c-bac3af138e5c.png)

### 08. Channel Merge
The Channel Merge Macro combines two individual channels of samples together. It does so throught all files of a folder. With this we obtain back a dual-channel stack, as we had at the beginning.

All items wanted to be merged must be of fitting dimension (physical size, resolution and number of slices) and not have applied an inverted LUT. 

As an Input we have files named: C + “Channel Number”+ E + “Sample Number”.tif and gives back as an Output a set of stacks named: E + “Sample Number”.tif. 
The output can be modified to adjust different number of samples. To change it, it can be directly done through the interface on the screen after running the macro.

![image](https://user-images.githubusercontent.com/102226466/180610048-a2bd3357-6384-40fe-a08b-636326bc6007.png)

Fig 12. Input and Output stacks of the Channel Merge Macro. We obtain a merged stack of both channel shignals. In color red, channel 2, and in yellow channel 1, obtained from the combination of red and green from both.

![image](https://user-images.githubusercontent.com/102226466/180612659-bce44466-cae8-4db3-b1cb-674e288022e4.png)

## 5. Signal Axis Distribution (R code)
The R code we provide is an easy tool to process the data sheets obtained from the different quantification macros. By seting your working directory to the file folder of the .xlsx files (in code line 3, marked as red text) and calling your file (“FileName.xlsx” in line 4, marked in red text) you should be able to open the data sheets from R Code and run the pipeline.

For the code to be able to read the data sheets, the file should be stored in the same director the user sets as working directory setwd("Add Working Directory of File"). Moreover, note that the file suffix of the data sheet should be .xlsx (for example: file <- “FileName.xlsx”) and no other version of simillar format (like, for example: .xls). 
It has to be taken into account that the data sheets obtained from the Global Quantification Macro are not aranged in a way that is readable for the code. Some changes (as detailed below) need to be made

![image](https://user-images.githubusercontent.com/102226466/180613240-cba5b36a-6700-4bf5-aaca-99d1752a6334.png)

1.The different data sheets obtained, contain a single column of values corresponding to the quantification of a particular CnEn and a set of rows corresponding to the quantification in cubic micrometres. Said columns  have to be merged together manualy to create a new data sheet with a column for each sample and its two channels. Moreover, a third column needs to be added after each set of channels containing the average of the two. 

![image](https://user-images.githubusercontent.com/102226466/180613274-c28914cb-ff8d-491b-9a03-ba68252e7756.png)


2.A new datasheet needs to be created. Inside it, each sheet must be named in a particular manner, corresponding to the body axis it is refering to. For example, the Antero-Posterior axis (output and original file name: AP + “File Name”.xlsx) columns should be in a sheet named: AP; the Dorso-Ventral axis i one named: DV and; the Lateral-Medio-Lateral in one named: LML. 

![image](https://user-images.githubusercontent.com/102226466/180613298-f740874b-4d53-4d27-8071-c5516a011dd1.png)

3.Inside each sheet, a certain structure must be applied too. Firstly, there can be no titles to the columns, meaning the fisrt row should be the value of the fisrt slice. Secondly, the first column should be the number of sice each row is refering to. 

As an Input the pipeline requires the data sheet (with the format mentioned above) to be able to compel the plots. As an outout, you will obtain a set of graphics detailing the quantification values of each slice, sample and body axis. 
For example, this are the tree plots obtained after quantificating slice-by-slice the 2.4 Thresholed samples:

![image](https://user-images.githubusercontent.com/102226466/180610120-f04cf756-c36c-463a-8454-237dd7bc17de.png)

Fig 13. Slice-by-slice Quantification ploted with R Code. On the three different plots we see the distribuiton of signals along the three axis (AP left, DV central and, LML right) of the Zebrafish hindbrain. Each user (E) is represented with a particular color (E1 in purple, E2 in mint, E3 in cyan, E4 in green, and E5 in yellow), but we can remark a tendency of the distribution (npFit, blue line) and the average distribution among different users (Average, red line).

## 6. Tissue Shape (Python Script)


