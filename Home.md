<h1 align='center'> Detection of vertebral anomalies</h1><br>
<h2 align='center'>Image segmentation and information extraction</h2>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Anomaly-detection/blob/main/images/anomaly_detection_1.png" /><br/>
</p>


<h2 align="center">    

  <!-- GitHub -->
  <a href="https://github.com/isabelleysseric/">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" >
  </a>  

  <!-- Project Repo -->
  <a href="https://github.com/isabelleysseric/Anomaly-detection/">
    <img src="https://img.shields.io/badge/Repo-Anomaly_detection-green?style=for-the-badge&logo={Anomaly-detection}&logoColor=white" >
  </a>

  <!-- Wiki Project -->
  <a href="https://github.com/isabelleysseric/Anomaly-detection/wiki/">
    <img src="https://img.shields.io/badge/Wiki-Anomaly_detection-green?style=for-the-badge&logo={Anomaly-detection}&logoColor=white" >
  </a><br>
    
  <!-- AI Page -->
  <a href="https://isabelleysseric.ai/">
    <img src="https://img.shields.io/badge/AI-Page-blue?style=for-the-badge&logo={AI-Page}&logoColor=white" >
  </a>
    
  <!-- Portfollio -->
  <a href="https://isabelleysseric.com/Resume.html">
    <img src="https://img.shields.io/badge/Portfollio-bfbfbf?style=for-the-badge&logo={Portfollio}&logoColor=white" >
  </a>
    
  <!-- LinkedIn -->
  <a href="https://www.linkedin.com/in/isabelleysseric/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" >
  </a>
  <!-- GMAIL -->
  <a href="mailto: isabelleysseric@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" >
  </a>
  
  <!-- Docker Hub -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Docker_Hub-2496ED?style=for-the-badge&logo={dockerhub}&logoColor=#2496ed" >
  </a>

  <!-- Gazebo Sim -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Gazebo_Sim-orange?style=for-the-badge&logo={gazebosim}&logoColor=#2496ed" >
  </a><br/>
  
</h2>
<br/>


## Project Description
<p align='justify'>This work implements a semi-automatic segmentation algorithm by region growing. Several methods have been used: *image filtering*, *morphological operations* and *image segmentation techniques*.</p>
<br/>
<br/>


## Introduction
Processing a computed tomography (CT) image to extract atomic measurements of vertebral height and width.
<br/>
<br/>


## Methodology

### User interaction
<p align='justify'>The algorithm asks the user to provide a starting point for the region growth. He can then click on the image that is displayed and the function returns the coordinates of the selected point.</p>
<p align='justify'></p>
<br/>
<br/>


### Segmentation by region growth
<p align='justify'>Here we have the implementation of the growth algorithm. The algorithm is composed of three steps in order to work properly.</p><br/>
<ol>
  <li>Preprocessing and initialization of data</li>
  <li>Iterative segmentation process</li>
  <li>Post-processing of segmentation.</li>
</ol>
<br/>
<br/>


### Extraction of anatomical measurements
<p align='justify'>Once the vertebra is segmented, we measure its height and width and display them.</p><br/>

<p align='justify'>Here, the width of a vertebra is equal to the distance between the two most distant points horizontally, i.e. on the x-axis, while its height is equal to the distance between the two most distant points vertically, i.e. on the y-axis.</p>
<br/>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Anomaly-detection/blob/main/images/anomaly_detection_1.png" /><br/>
  Figure: (a) original image, (b) segmentation of the vertebra, (c) extraction of the vertebra measurements.
</p>



<video>
  <source src="[movie.mp4](https://github.com/isabelleysseric/Anomaly-detection/blob/main/images/anomaly_detection_program.mp4)" type="video/mp4">
</video>
<br/>
<br/>


