***

**!Google Summer of Code 2023 is over!**

Join the OpenVINO project development right now and increase your chances of being selected for the next edition of Google Summer of Code. Please visit our [easy-to-start issues board](https://github.com/orgs/openvinotoolkit/projects/3) to start contributing.

***

Spend your summer doing something exciting and valuable for the open-source community, and join Google Summer of Code. Read more about how the program works on [this page](https://summerofcode.withgoogle.com/).

OpenVINO Toolkit has been [a mentoring organization](https://www.youtube.com/watch?v=XEYysqPhX3s) since 2022!

## Announcements

Please subscribe [this discussion](https://github.com/openvinotoolkit/openvino/discussions/16512) and check it regularly for important announcements. 

## Prerequisite task

We require one new notebook pull request sent to our OpenVINO notebooks repository from each potential GSoC contributor before accepting participation for GSoC. Also, we would like to see if you know how to code and your coding style. To fulfill this requirement, please:

1. Fork [OpenVINO Notebooks](https://github.com/openvinotoolkit/openvino_notebooks) repository.
2. Implement a new notebook for one of the models listed [here](https://github.com/openvinotoolkit/openvino_notebooks/issues/832). All checked models are already reserved. Select a free model and remember to assign it to you by adding a comment with the model name. Please don't implement notebooks for already reserved or implemented models (you can find them [here](https://github.com/openvinotoolkit/openvino_notebooks#model-demos)).
3. Your notebook should have a full guideline on how to convert, run and possibly optimize the model using OpenVINO (similar to, e.g., [226 YOLOv7 notebook](https://github.com/openvinotoolkit/openvino_notebooks/tree/main/notebooks/226-yolov7-optimization)).
4. The notebook should be consistent with others and fit [the requirements](https://github.com/openvinotoolkit/openvino_notebooks/blob/main/CONTRIBUTING.md) for the contribution.
5. Create a pull request with the title starting with "[GSoC]". The "gsoc" label will be added to your PR.

Please note the above task is mandatory. However, we reserve the right to review and merge only the selected PRs. Not merging or closing your PR doesn't change your chances of being accepted for GSoC. Due to the expected large number of requests, the review process can be delayed by several weeks, so please be patient.

If you're unfamiliar with git and GitHub, check out this [blog](https://medium.com/openvino-toolkit/how-to-contribute-to-an-ai-open-source-project-c741f48e009e). The blog is about contributing to OpenVINO itself, but the workflow is same.

## Application Template

Your application should consist of the following parts:
1. About you
    1. Your full name
    2. Your university/current enrollment
    3. The timezone you live in
    4. Short bio
    5. Your experience in programming (especially C++ and Python)
    6. Your experience in ML and DL
2. About the project
    1. What is your choice?
    2. Why did you choose this specific idea?
    3. How much time do you plan to invest in the project? 
    4. Provide an abstract of the solution
    5. Provide a detailed timeline of how you want to implement the project (include the main points you want to cover and dates)
3. Answer the questions:
    1. How do you know OpenVINO?
    2. What do you know about OpenVINO? 
    3. Have you already contributed to the OpenVINO project? (please include links)
    4. How could you apply it to your professional development?
    5. Describe any other career development plan you have for the summer in addition to GSoC.
    6. Why should we pick you?
4. Tasks
    1. Screenshot of **running** object detection ([401-object-detection-webcam notebook](https://github.com/openvinotoolkit/openvino_notebooks/blob/main/notebooks/401-object-detection-webcam/401-object-detection.ipynb)) – please take a screenshot for the last code cell
    2. Link to your pull request (for the prerequisite task – the top part of this document), even if it is already merged or closed

Proposal examples can be found [here](https://google.github.io/gsocguides/student/proposal-example-1) and [here](https://google.github.io/gsocguides/student/proposal-example-2). Please get in touch with us early to discuss your application with the mentor.

## Project ideas for 2023

### 1. Add OpenVINO support to Google Mediapipe

**Short description**: 
MediaPipe is a powerful cross-platform framework for building multimodal applied ML pipelines. However, it currently does not support OpenVINO, a toolkit developed by Intel that optimizes deep learning models for Intel hardware.

The goal of this project is to add support for OpenVINO in MediaPipe, allowing developers to easily create and deploy optimized deep learning models for a wide range of multimodal applications on Intel hardware. The project will involve the following tasks:

1. Add support for MediaPipe-based pipelines with OpenVINO processing by creating a new set of MediaPipe calculators. This will involve creating new calculators that take advantage of OpenVINO's high-level [C++ Model API](https://github.com/openvinotoolkit/open_model_zoo/tree/master/demos/common/cpp/models/include/models).
2. Developing an OpenVINO-optimized version of a few of MediaPipe's pre-existing machine learning models: at a minimum, this will include Object Detection and Pose Estimation.
3. Testing and evaluating the performance of the OpenVINO-optimized models and pipelines: This will involve benchmarking the performance of the optimized models and pipelines against the unoptimized versions and evaluating the improvements obtained through the use of OpenVINO.
4. Documenting the process and providing tutorials on how to use the new OpenVINO support in MediaPipe.
5. (optional) Developing a tool to generate MediaPipe pipelines automatically from pipelines that are exported from other multimodal media processing tools such as DeepStream and DLStreamer.

This project would benefit developers who want to use MediaPipe for their multimodal projects and want to take advantage of OpenVINO's optimization capabilities on Intel hardware. It would also benefit Intel and the OpenVINO community by expanding the reach of OpenVINO to a wider range of use cases and developers.

**Skills required/preferred**: C++ knowledge, basic knowledge of OpenVINO framework. Experience with Google MediaPipe is a plus.

**Mentors**: Nico Galoppo, Radwan Ibrahim

**Size of protect**: 350 hours

**Difficulty**: Medium to hard (depending on chosen scope)

### 2. Optimize operations to improve network inference performance

**Short description:**
ARM CPUs support has been added to OpenVINO via the dedicated ARM CPU plugin. The plugin supports hundreds of topologies. However, the performance of some topologies could be relatively low because of non-optimized operations usage. Implementation of ConvolutionBackpropData (colorization-siggraph, text-image-super-resolution-0001, unet-camvid-onnx-0001), MVN (gpt-2), and some others is based on scalar code instead of NEON optimized kernels.
We suggest reviewing [the list of non-optimized operations](https://github.com/openvinotoolkit/openvino_contrib/wiki/ARM-plugin-operation-set-specification) and optimizing one of them by NEON kernel integration. The kernel could be taken from another open-source project (if its license allows doing that) or be written from scratch. The result should be demonstrated via selected network speedup.

**Expected outcomes:**
NEON kernel integrated into ARM CPU plugin

**Skills required/preferred:**
NEON optimization 

**Mentors:**
Aleksandr Voron, Alexander Nesterov 

**Size of project:**
175 hours (if 3rd party kernel is used) or 350 hours (if the kernel is written from scratch)

**Difficulty:**
Easy (if 3rd party kernel is used) or hard (if the kernel is written from scratch) 

### 3. OpenVINO inference engine WASM build

**Short description:**
OpenVINO is expanding to the JavaScript platform to engage new developers familiar with JavaScript and Node.JS. This is a cutting-edge field with many exciting opportunities. We propose you participate in this activity and implement a project that utilizes OpenVINO JS to execute models in a JavaScript environment. This project will be an excellent opportunity to explore the latest advancements in the field while working with a mentor.

**Expected outcomes:**
* The project uses a neural model to solve the task
* JavaScript and TypeScript-friendly API for running inference in the JavaScript environment using OpenVINO JS 
* Sample Projects and documentation

**Skills required/preferred:**
C++, JS, WASM and Emscripten

**Mentors:**
Nikolai Vishniakov, Radwan Ibrahim

**Size of project:**
350 hours

**Difficulty:**
Medium to hard

### 4. Enabling full OpenVINO support in Anomalib 

**Short description:**
Anomalib currently supports fundamental OpenVINO features, including the export of trained models to OpenVINO Intermediate Representation (IR). This project would expand the OpenVINO export capabilities of Anomalib. In general, the milestones would have the following structure: 
* Create an export module with multiple CLI arguments that configure the type of optimization. (e.g., POT, MO, and NNCF, as well as advanced settings for each)  
* Enable sync and async inference modes for OpenVINO in anomalib. 
* Integrate OpenVINO's new Python API with Anomalib's OpenVINO interface, which currently utilizes the inference engine, to be deprecated in future releases. 

Note that a portion of the workload may overlap with another project, as both require implementing the async inference capabilities of OpenVINO. This would be a great opportunity to learn how to collaborate with other developers and resolve git merge conflicts, which are common in everyday software development.

**Expected outcomes:**
An export module in anomalib that converts anomalib models into OpenVINO via POT, MO, or NNCF, OpenVINO async inference interface using OpenVINO’s new Python API.

**Skills required/preferred:**
Python, OpenVINO (intermediate)

**Mentors:**
Samet Akcay, Ashwin Vaidya

**Size of project:**
350 hours

**Difficulty:**
Medium

### 5. Add Video Anomaly Detection Inference to Gradio 

**Short description:**
Currently, Anomalib has a Gradio inference interface. However only image inference is supported. This project would add video support to Anomalib's Gradio inference. The following is an overview of the project at a high level: 
* Enable OpenVINO's asynchronous inference mode in anomalib to accelerate video prediction inference. 
* Modify Anomalib's Gradio inference interface to support OpenVINO's async inference mode for video prediction. 
* [OPTIONAL] Add a new algorithm for detecting video anomalies to Anomalib. 
Note that a portion of the workload may overlap with another project, as both require implementing the async inference capabilities of OpenVINO. This would be a great opportunity to learn how to collaborate with other developers and resolve git merge conflicts, which are common in everyday software development. 

**Expected outcomes:**
A new Gradio inference UI that accepts both image and video inputs and performs async OpenVINO inference based on a video anomaly detection model that is optionally added by the applicant.

**Skills required/preferred:**
DL (Elementary), Python Refactoring (Intermediate), Gradio (Elementary), PyTorch Lightning (Elementary)

**Mentors:**
Samet Akcay, Dick Ameln

**Size of project:**
175 or 350 hours (depending on working on the optional step)

**Difficulty:**
Medium/Hard (depending on choosing the optional step)

### 6. Add time-series anomaly detection support to Anomalib

**Short description:**
Anomalib currently only contains visual anomaly detection algorithms that operate in the image- and video domain. However, the principles of anomaly detection can be applied to other domains, such as audio, as well. The goal of this project is to add support for anomaly detection in 1D (time-series) data, such as audio signals. The following components would need to be added/modified to achieve time-series anomaly detection support: 
* Pytorch-Lightning compatible dataset adapters for reading 1D-data 
* At least 1 fully functional time-series anomaly detection model 
* Metrics and visualization utilities for qualitative and quantitative evaluation of the model’s performance. 

**Expected outcomes:**
Time-series data adapters, 1D anomaly detection model, metrics and visualization utilities 

**Skills required/preferred:**
Basic ML knowledge, Signal processing basics, Python 

**Mentors:**
Dick Ameln, Samet Akcay

**Size of project:**
175 hours

**Difficulty:**
Medium

## Projects already implemented

The projects below have already been implemented and are here just for reference. **Don't select any project below as your application.**

### 1. Train a DL model for synthetic data generation for model optimization

**Short description:**
In most cases, DL model optimization requires the presence of real data that the user should provide for the optimization method (e.g. quantization or pruning). However, it was noticed that such methods can perform quite well on synthetic data which are not even relevant to the use case. In this task, we will create a synthetic GAN or VAE-based DL model that is capable of generating synthetic images based on the text hints provided by the user. This data will be used to evaluate the 8-bit post-training quantization method on a wide range of Computer Vision models.

**Expected outcomes:**
DL model that generates synthetic data based on the text input.

**Skills required/preferred:**
DL model training, understanding of GAN, VAE architectures

**Mentors:**
Mansi Sharma

**Size of project:**
350 hours

**Difficulty:**
Medium

**Year:**
2022

**Implemented by:**
[ThanosM97](https://github.com/ThanosM97)

**The result:**
[Code](https://github.com/ThanosM97/gsoc2022-openvino) | [Article 1](https://medium.com/openvino-toolkit/train-a-dl-model-for-synthetic-data-generation-for-model-optimization-with-openvino-part-1-314252de7148) | [Article 2](https://medium.com/openvino-toolkit/train-a-dl-model-for-synthetic-data-generation-for-model-optimization-with-openvino-part-2-fe1e0fb68400) | [Technical report](https://arxiv.org/abs/2305.06052)

### 2. Object Detection demo application to run AI on ARM-based Android devices

**Short description:**
ARM CPUs support has been added to Inference Engine via the dedicated [ARM CPU plugin](https://github.com/openvinotoolkit/openvino_contrib/tree/master/modules/arm_plugin). ARM processors are widely used in Android smartphones, so we want to develop an Android demo application that demonstrates plugin possibilities on this platform. The demo should be written in Java and use Java wrappers to reach Inference Engine public [API](https://github.com/openvinotoolkit/openvino_contrib/tree/master/modules/java_api). We suggest reviewing the functionality of OMZ [object detection demo](https://github.com/openvinotoolkit/open_model_zoo/tree/master/demos/object_detection_demo/cpp) and propagating its core functionality to the Android demo. 

**Expected outcomes:**
Android demo application with object detection functionality. Any model (or several models) from the [list](https://github.com/openvinotoolkit/open_model_zoo/blob/master/demos/object_detection_demo/cpp/models.lst) supported by the plugin could be used. 

**Skills required/preferred:**
Practical experience with developing Java apps for Android, at least a basic understanding of computer vision and deep learning technologies, enough to run a network and make it run at real-time speed

**Mentors:**
Junwen Wu

**Size of project:**
350 hours

**Difficulty:**
Medium

**Year:**
2022

**Implemented by:**
[IRONICBo](https://github.com/IRONICBo)

**The result:**
[Code](https://github.com/openvinotoolkit/openvino_contrib/pull/382) | [Article](https://medium.com/openvino-toolkit/object-detection-demo-on-coco-dataset-using-openvino-toolkit-java-api-2-0-with-arm-plugin-28ce1f44bb80)

### 3. 3D Jupyter Notebooks and WebGL Integration for OpenVINO

**Short description:**
The world is 3D, but in AI development, we often work on flat 2D displays with flat data visualization plots and charts. In machine learning, many of the tasks may be much better understood if we provide a 3D or 4D (space and time) perspective. In this project, we will answer this question by providing the beginner-friendly Jupyter 3D engine for machine learning visualization along with WebGL integration. Our main goal is not only to make 3D or 4D datasets easier to visualize, but also to make machine learning easier to understand in a more humanistic way.

**Expected outcomes:**
Working 3D support for Jupyter Notebooks running OpenVINO (AI inference). For example, visualizing 3D body pose and characters, visualization 2D-3D mapping, and also providing a clean interface to set up these without a 3D engine or graphics programming background.

**Skills required/preferred:**
Understanding of graphics pipelines (GPU programming is a plus), Software Engineer background and code releasing, Python, C++

**Mentors:**
Raymond Lo

**Size of project:**
350 hours

**Difficulty:**
Medium to hard

**Year:**
2022

**Implemented by:**
[spencergotowork](https://github.com/spencergotowork)

**The result:**
[Code](https://github.com/openvinotoolkit/openvino_notebooks/pull/606) | [Article](https://medium.com/openvino-toolkit/3d-jupyter-notebooks-and-webgl-integration-for-openvino-85653c0d6bb)

### 4. Showcase performance of PyTorch Image Models (timm) with OpenVINO

**Short description:**
DL model inference performance has been a hop trend in recent years aimed at bringing AI into real-world applications. And OpenVINO is a famous DL inference solution that delivers best-in-class performance on Intel Architectures. In this task, we will provide a Jupyter notebook/tutorial where we showcase inference performance on the set of popular DL models that come from the PyTorch Image Models project on GitHub (timm). The tutorial will provide details on installing OpenVINO, converting models to OpenVINO Intermediate Representation, and properly benchmarking under the various settings.

**Expected outcomes:**
Pull-request with the tutorial into PyTorch Image Models.

**Skills required/preferred:**
DL basics, understanding of ML model optimization 

**Mentors:**
Alexander Kozlov, Liubov Talamanova

**Size of project:**
175 hours

**Difficulty:**
Easy

**Year:**
2023

**Implemented by:**
[sawradip](https://github.com/sawradip)

**The result:**
[Code](https://github.com/huggingface/optimum-intel/pull/404) | [Article](https://medium.com/openvino-toolkit/1100-timm-models-integration-to-openvino-google-summer-of-code-2023-experience-c5bbd351c789)

### 5. Add OpenVINO support to John Snow Labs Spark NLP

**Short description:**
Spark NLP is an open-source NLP library in production that offers state-of-the-art transformers at scale by extending Apache Spark natively. It supports Python, R as well as JVM ecosystems (Java, Scala, and Kotlin). It is available on [PyPI](https://pypi.org/project/spark-nlp), [Conda](https://anaconda.org/JohnSnowLabs/spark-nlp), and [Maven](https://mvnrepository.com/artifact/com.johnsnowlabs.nlp) and ships with many NLP features, pre-trained models and pipelines. Currently, CPU optimization is realized via Intel Optimized Tensorflow. The goal of this project is to add support for OpenVINO in Spark NLP, such that users can create and deploy optimized NLP models on Intel hardware through OpenVINO. The project will involve the following tasks:
1. Explore OpenVINO for Java solution and use JNI to load and infer OpenVINO IR models in Java. Identify additional ops and configs or additional engineering work that is needed for this JNI implementation.
2. Benchmarking on some representative pre-trained models.

This project would benefit the Spark-NLP developers to take advantage of OpenVINO's optimization capabilities on Intel hardware. It would also benefit Intel and the OpenVINO community by expanding the reach of OpenVINO to a wider range of use cases and developers.

**Expected outcomes:**
1. Pull request to the Spark-NLP repo for OpenVINO integration
2. Documentation and sample scripts to demonstrate how to use OpenVINO with Spark-NLP
3. Summary on model/operator coverages for Spark-NLP OpenVINO integration (optional)

**Skills required/preferred:**
Java knowledge, basic knowledge of OpenVINO framework, basic knowledge of Spark. Experience with NLP deep learning models, such as BERT etc.

**Mentors:**
Junwen Wu, Ravi Panchumarthy

**Size of project:**
350 hours

**Difficulty:**
Medium

**Year:**
2023

**Implemented by:**
[rajatkrishna](https://github.com/rajatkrishna)

**The result:**
[Code](https://github.com/rajatkrishna/google-summer-of-code/tree/main) | [Article 1](https://medium.com/openvino-toolkit/deep-learning-inference-in-java-with-openvino-runtime-2ed8fe0b4897) | [Article 2](https://medium.com/openvino-toolkit/the-need-for-speed-accelerating-nlp-inferencing-in-spark-nlp-with-openvino-runtime-327638fcec80) | [Article 3](https://medium.com/openvino-toolkit/supercharged-embeddings-unlocking-faster-bert-inference-at-scale-with-spark-nlp-and-openvino-6f67e7c7d67d)

### 6. Industrial meter reading with OpenVINO

**Short description:**
Automatic industrial meter reading could help utility providers (such as gas or electricity providers) and manufacturers monitor the real-time status data from industrial meters and enable further diagnosis of possible anomalies without periodic trips to each physical location to read a meter. We have provided code examples of automatic meter reading using the PaddlePaddle DL framework for [analog](https://github.com/openvinotoolkit/openvino_notebooks/tree/main/notebooks/203-meter-reader) and [digital](https://github.com/openvinotoolkit/openvino_notebooks/tree/main/notebooks/405-paddle-ocr-webcam) meters. To extend the automatic meter reading solutions, we’d like to see solutions using the DL framework on TensorFlow or PyTorch and supporting multi-task input with GUI. The solution pipeline could follow our code examples on the [OpenVINO Notebooks](https://github.com/openvinotoolkit/openvino_notebooks/tree/main/notebooks) repository.

**Expected outcomes:**
In the first stage, we expect a demo repository including testing datasets, demo codes, and test results for metering reading with OpenVINO, using DL models from TensorFlow or PyTorch frameworks. The result should cover contributions to Open Model Zoo demos and can be represented as a notebook as well. We can follow the workflow and reuse the functions in [203-meter-reader](https://github.com/openvinotoolkit/openvino_notebooks/tree/main/notebooks/203-meter-reader) and [405-paddle-ocr-webcam](https://github.com/openvinotoolkit/openvino_notebooks/tree/main/notebooks/405-paddle-ocr-webcam), and combine the new work with these notebooks. 

In the second stage, this demo can be refined to support multiple camera inputs with GUI, making it more like a real solution for the industry. In this case, the features of OpenVINO, like async API and performance hints, can help improve multi-task workload performance. With GUI, we can demonstrate a live demo with some web/IP cameras for a better user experience. Tools like Flask, HTML, or Java Script can help us quickly create an interactive user interface.

**Skills required/preferred:**
Python programming, knowledge of popular frameworks for DL - PyTorch or/and TensorFlow, Flask, HTML, Java Script

**Mentors:**
Ethan Yang, Zhuo Wu

**Size of project:**
350 hours

**Difficulty:**
Medium

**Year:**
2023

**Implemented by:**
[ashish-2005](https://github.com/ashish-2005)

**The result:**
[Report](https://gist.github.com/ashish-2005/36d27cf400ecd3468a5b6eb8434e59e5) | [Code](https://github.com/ashish-2005/GSoC23-OpenVINO) | [Article](https://medium.com/openvino-toolkit/reading-industrial-meters-with-openvino-3af48000b2df)

### 7. Add ensembling methods for tiling to Anomalib 

**Short description:**
Detecting small defects in high-resolution images can be a challenging task for anomaly detection models. Anomalib currently has a tiling mechanism in place to improve the detection capabilities for such datasets, which involves dividing the input images into a grid of tiles which are then processed separately by the model. A limitation of the tiling mechanism is that a single model is trained on all tile locations combined, leaving the approach ineffective for locally-aware models that require a fixed position and orientation of the objects in the images. For such models, an ensemble approach would be required. The idea is to train separate models for each of the tile locations and combine the predictions of the models in the post-processing stage. This project involves adding such an ensemble approach to tiling to the Anomalib library. 

**Expected outcomes:**
Data-to-prediction pipeline incorporating ensemble-based tiling 

**Skills required/preferred:**
ML basics, Python 

**Mentors:**
Dick Ameln, Samet Akcay

**Size of project:**
175 hours

**Difficulty:**
Medium

**Year:**
2023

**Implemented by:**
[blaz-r](https://gist.github.com/blaz-r)

**The result:**
[Report](https://gist.github.com/blaz-r/cfaa95ff33708635fefade1d12b7a8a7) | [Code](https://github.com/openvinotoolkit/anomalib/pull/1226) | [Article](https://medium.com/openvino-toolkit/how-do-we-efficiently-handle-anomaly-detection-in-large-images-29bd44c945fe)

### 8. Anomaly Segmentation Metrics for anomalib 

**Short description:**
This project proposes novel evaluation metrics for anomaly segmentation in computer vision, taking into account pixel-level and spatial information. The aim is to provide a more comprehensive evaluation of anomaly segmentation algorithms, aiding researchers and practitioners in selecting and fine-tuning models. The first proposed metric is the False Positive Blob Relative Volume (FP-BRV), which accounts for the visual nuisance of false positive pixels, complementing the Per-Region Overlap (PRO). The proposed metric will be evaluated on popular anomaly segmentation public datasets and visually validated. Milestones: prototype implementation, testing and validation on public datasets, production implementation, optimization/unit testing/documentation, and research paper writing. See "Section 5 Detailed project proposal" in the PDF for details and a timeline.

**Expected outcomes:**
A new metric for segmentation prediction 

**Skills required/preferred:**
ML basics, Python 

**Mentors:**
Samet Akcay, Dick Ameln

**Size of project:**
175 hours

**Difficulty:**
Medium

**Year:**
2023

**Implemented by:**
[jpcbertoldo](https://gist.github.com/jpcbertoldo)

**The result:**
[Report](https://gist.github.com/jpcbertoldo/12553b7eaa97cfbf3e55bfd7d1cafe88) | [Demo](https://gist.github.com/jpcbertoldo/91c9d5bd83ac9cf6cb42ad872ca40306)


## Contribution guidelines

Contribution guidelines can be found [here](https://github.com/openvinotoolkit/openvino/blob/master/CONTRIBUTING.md).

## Contact us

1. Open OpenVINO [discussions tab](https://github.com/openvinotoolkit/openvino/discussions)
2. Start [a new discussion](https://github.com/openvinotoolkit/openvino/discussions/new/choose) by pushing the green button (if you cannot see the button, it means you're not logged in)
3. Select a "Google Summer of Code" category and add the "gsoc" label
4. Ask your question (please be aware everything you post there is publicly available)

Please get in touch with us early to discuss your application with the mentor. Mentors will do their best to reply to all contributors, but due to a large contributor interest this year, they may not be able to respond to all inquiries