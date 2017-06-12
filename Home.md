Welcome to the COSC592-Pollinators-Recognition-Model-using-transfer-learning-approach wiki!
> %% based on Image Category Classification Using Deep Learning example we developed our Pollinator Recognition Model.
> % most of the example comments were left as it is.
> % 

> %Clear Memory & Command Window
`clc;`
`clear all;`
`close all;`


> %% Check System Requirements
> % the system running A CUDA-capable NVIDIA(TM) GPU with compute capability 3.7

> % Get GPU device information
`deviceInfo = gpuDevice;`

> %Reset the GPU this step performed to free some spaces on the GPU;
> %it was used when an error message appeared 'not enough memory.'
`gpuDevice(1);`

> % Check the GPU compute capability
> `computeCapability = str2double(deviceInfo.ComputeCapability);`
`assert(computeCapability > 3.0, ...`
    `'This example requires a GPU device with compute capability 3.0 or higher.')`

> %% upload Image Data
> % Store the output in a temporary folder the path should be modified to match the folder in use 
`outputFolder = fullfile({'/home/saldossa/Documents/MATLAB/PollinatorsRecognitionModel'});`
 

> %% Load Images
> % use six categories: 'Bees', 'Flies','Beetles''Moths', 'Wasps','Butterflies'
> %The image category classifier will be trained to distinguish amongst
> %these categories.

`rootFolder = fullfile(outputFolder, {'coarse-grained-227'});`
`categories = {'Bees','Butterflies','Beetles','Flies','Moths','Wasps'};`

> %%
> % Create an |ImageDatastore| in ImageDatastore images are not loaded
> % into memory until read, making it efficient for use with large image
> % collections.
`imds = imageDatastore(fullfile(rootFolder, categories),'IncludeSubfolders',true,...`
    `'LabelSource', 'foldernames'); %`


> %%
> % The image datastore |imds| variable now contains the images and the category labels
> % associated with each image. The labels are automatically assigned from
> % the folder names of the image files. 
> %we use |countEachLabel| to summarize
> % the number of images per category.
`tbl = countEachLabel(imds)`

> %%
> %The image datastore |imds| above contains an Unequal number of images per category,
> % We adjust it, so that the number of images in the training set
> % is balanced.

 `minSetCount = min(tbl{:,2});` > % determine the smallest amount of images in a category

> % we use splitEachLabel method to trim the image dataset with random images.
`imds = splitEachLabel(imds, minSetCount, 'randomize');`

> % Notice that each set now has exactly the same number of images.
`countEachLabel(imds)`


> %% upload Pre-trained Convolutional Neural Network (CNN)
> % Location of pre-trained "AlexNet" the CNN was downloaded from its
> % website http://www.vision.caltech.edu/Image_Datasets/Caltech101/101_ObjectCategories.tar.gz
> % Store CNN model in a temporary folder   imagenet-caffe-alex.mat 
`cnnMatFile = fullfile('/home/saldossa/Documents/MATLAB/PollinatorsRecognitionModel/imagenet-caffe-alex.mat');`


> % Load Pre-trained CNN
> % Load MatConvNet network into a SeriesNetwork
`convnet = helperImportMatConvNet(cnnMatFile);`

> % display AlexNet Layers
`convnet.Layers`


> %% fine-tune the last three layers for the new classification problem 

`layersTransfer = convnet.Layers(1:end-3);`

> %% modify the input layer we added the 'DataAugmentation' and set it to'randfliplr 

`layersTransfer(1) = imageInputLayer([227 227 3],'Name','input','DataAugmentation','randfliplr',...`
    `'Normalization', 'zerocenter');`


> %% Add dropout layer this layer is added to manage the overfitting of the algorithm
> % this step was adopted from the second version of AlexNet CNN
`layersTransfer(end+1) = dropoutLayer();`


> %% the fully connected layer to classify the six classes 
> %the  'WeightLearnRateFactor' were modified several times we used 10, 20,
> %with BiasLearnRateFactor 20,40 respectively both preduced the same results
> % then we trained smaller number 



`layersTransfer(end+1) = fullyConnectedLayer(6,...`
    `'WeightLearnRateFactor',2,...`
    `'BiasLearnRateFactor', 20,...`
    `'WeightL2Factor',1, ...`
    `'BiasL2Factor', 0, ...`
    `'Name','tfc8');`


    
    

> %% adding a softmax layer and classification output layer

`layersTransfer(end+1) = softmaxLayer('Name', 'prob');`
`layersTransfer(end+1) = classificationLayer('Name','classificationLayer');`


> %% create the options of the transfer learning
> % modify the 'MaxEpochs' from 5 to 10 did not add more to the results however 
> % with 70 to 100 epochs and intial learn rate 0.0011 the accuracy improved
> % a little. We traied the intial learn rate 0.0001 and 0.000005 and performed best with
> % weightLEarnRateFactor of 10  than with 2


 `optionsTransfer = trainingOptions('sgdm', ...`
     `'MiniBatchSize',32,...`
     `'MaxEpochs',50, ...`
     `'InitialLearnRate' , 0.0011,...`
     `'Verbose',true)`

    
> %% Pre-process Images For CNN
> % setup the |imds| read function, |imds.ReadFcn|, to pre-process
> % images to 227-by-227. and perform image translation.
> %The |imds.ReadFcn| is called every time an image is read from the |ImageDatastore|.
> % see the end

> % Set the ImageDatastore ReadFcn
`imds.ReadFcn = @(filename)readAndPreprocessImage(filename);`


> %% Prepare Training and Test Image Sets
> % Split the sets into training and validation data. Pick 80% of images
> % from each set for the training data and the remainder, 20%, for the
> % validation data. Randomize the split to avoid biasing the results. The
> % training and test sets will be processed by the CNN model.


`[trainingSet, testSet] = splitEachLabel(imds, 0.8, 'randomize');`


> %% Preform transfer learning. trainingFeatures, trainingLabels must have same number of observation

`[convnetTransfer,trainInfo] = trainNetwork(trainingSet,layersTransfer,optionsTransfer);`


> % View the CNN architecture
`convnetTransfer.Layers`


> % Number of class names for P.R Model classification task
`numel(convnetTransfer.Layers(end).ClassNames)`


> %% save the trained network and this is the file  (pRModel.mat) that will be used in the GUI 
`save('pRModel.mat','convnetTransfer')`
`save('testSet.mat','testSet')`


> %%  This part shows the use of classification (classifiers) functions within the code
> % extract features from one of the deeper layers using the
> % |activations| method. miniBatchSize modfy from 32 (max is 256)
> % modify 'columns' to 'channels'|'rows'
> featureLayer = 20 ; % modified 'fc7' to relu7; 20
> trainingFeatures = activations(convnetTransfer, trainingSet, featureLayer, ...
>     'MiniBatchSize',32, 'OutputAs', 'columns');


>  %% Train A Multiclass SVM Classifier Using CNN Features
> % useing the CNN image features to train a multiclass SVM classifier.
> % Get training labels from the trainingSet
> trainingLabels = trainingSet.Labels;

> % Train multiclass SVM classifier using a fast linear solver, and set
> % 'ObservationsIn' to 'columns' to match the arrangement used for training
> % features. 'onevsall' 

>   classifier = fitcecoc(trainingFeatures, trainingLabels,...
>      'Learners', 'linear', 'Coding','allpairs', 'ObservationsIn','columns');


> %% Evaluate Classifier
> % extract image features from|testSet|. 
> %The test features can then be passed to the classifier to
> % measure the accuracy of the trained classifier.

> % Extract test features using the CNN
`testFeatures = activations(convnetTransfer, testSet, featureLayer,...`
    `'MiniBatchSize',32);`

> % Pass CNN image features to trained classifier
`predictedLabels = predict(classifier, testFeatures);`

> % Get the known labels
`testLabels = testSet.Labels;`

> % Tabulate the results using a confusion matrix.
`confMat = confusionmat(testLabels, predictedLabels);`

> % Convert confusion matrix into percentage form
`confMat = bsxfun(@rdivide,confMat,sum(confMat,2))`


> %% to save miss-predicted lebles
> % 
``idx = numel(testSet.Files)``

``pathPositive = fullfile('/home/saldossa/Documents/MATLAB/PollinatorsRecognitionModel/Positive');``
``pathNegative = fullfile('/home/saldossa/Documents/MATLAB/PollinatorsRecognitionModel/Negative');``


`for i = 1: idx`
    
   `I = readimage(testSet,i);`
  
`if predictedLabels(i) == testLabels(i)`
 
    `imwrite(I,fullfile(pathPositive,[ char(predictedLabels(i)),char(testLabels(i)) ,num2str(i),'.png'])); `
    
`else`
    
    `imwrite(I,fullfile(pathNegative,[ char(predictedLabels(i)),char(testLabels(i)) ,num2str(i),'.png'])); `
        
`end`


`end`


> %% both methods showed the same results

> % Display the mean accuracy
`meanAccuracy = mean(diag(confMat))`

> % numel is the number of elements 
`accuracy = sum(predictedLabels == testLabels)/numel(predictedLabels)`



> %% Try the Newly Trained Classifier on Test Images
> % You can now apply the newly trained classifier to categorize new images.
> % the following line open a dialog window to choose the image 
` newImage = imgetfile();`

> % the following line read an image

> newImage = fullfile('/home/saldossa/Documents/MATLAB/PollinatorsRecognitionModel/novel-images/test-images/Fly_Test_1.JPG');

> %%
> % Pre-process the images as required for the CNN
`imgtest = readAndPreprocessImage(newImage);`

> %%
> % Extract image features using the CNN
`imageFeatures = activations(convnetTransfer, imgtest, featureLayer);`

> %%
> % Make a prediction 
`label = predict(classifier, imageFeatures)`


> %% Display image with the predicted classficationsing the classifier
`figure`
`imshow(imgtest)`
`if accuracy <= 0.85`
    `title(['\color{red}Predicted CLASS: ',char(label)])`
`else`
    `title(['\color{green}Predicted CLASS: ',char(label)])`
`end  `
`drawnow`

> %% visualize the matrix using 

`tlabels = dummyvar(double(testLabels))';`
`plabels = dummyvar(double(predictedLabels))';`


`pathCharts = fullfile('/home/saldossa/Documents/MATLAB/PollinatorsRecognitionModel/charts');`

`figure`
`saveas(plotconfusion(tlabels, plabels,'PR Model'),'PRModelConfMat.png')`
`drawnow`

`figure`
`saveas(plotroc(tlabels,plabels),'PRModelROC.png')`
`drawnow`



> %% the pre-processing function

> % other CNN models have different input size constraints,
> % and may require other pre-processing steps.
    `function Iout = readAndPreprocessImage(filename)`
                
        `I = imread(filename);`
        
        
         > % Some images may be grayscale. Replicate the image 3 times to
         > % create an RGB image. 
         `if ismatrix(I)`
             `I = cat(3,I,I,I);`
         `end`
         
         
         > % translate image 25.3
          `I = imtranslate(I,[25.3, -10.1],'FillValues',255);`
         
        
        > % Resize the image as required for the CNN. 
        `Iout = imresize(I, [227 227]);  `
     
    `end`




