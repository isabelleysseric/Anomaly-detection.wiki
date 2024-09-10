# Detection d'anomalies de vertèbres<br/>*Segmentation d'images et extraction d'informations*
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


## Resume
<p align='justify'>Ce travail implémente un algorithme de segmentation semi-automatique par croissance de région. Plusieurs méthodes ont été utilisées: du *filtrage d'images*, des *opérations morphologiques* et des *techniques de segmentation d'images*.</p>
<br/>
<br/>


## Introduction
Traitement d'une image tomodensitométrique (CT) afin d'extraire les mesures atomiques de la hauteur et la largeur de la vertèbre. 
<br/>
<br/>


## Methodologie

### Interaction avec l'utilisateur
<p align='justify'>L'algorithme demande à l'utilisateur de fournir un point de départ pour la croissance de région. Il pourra alors cliquer sur l'image qui est affichée et la fonction retourne les coordonnées du point selectionné.</p>
<p align='justify'></p>
<br/>
<br/>


### Segmentation par croissance de region
<p align='justify'>Ici, nous avons l'implémentation de l'algorithme de croissance. L'algorithme est composé de trois étapes afin fonctionner correctement.</p><br/>
<ol>
  <li>Prétraitement et l'initialisation des données</li>
  <li>Processus itératif de segmentation </li>
  <li>Post-traitement de la segmentation.</li>
</ol>
<br/>
<br/>


### Extraction des mesures anatomiques
<p align='justify'>Une fois la vertèbre segmentée, nous mesurons sa hauteur et sa largeur et les affichons. </p><br/>

<p align='justify'>Ici, la largeur d'une vertèbre est égale à la distance entre les deux points les plus éloignés horizontalement, c'est-à-dire sur l'axe des x, tandis que sa hauteur est égale à la distance entre les deux points les plus éloignés verticalement, c'est-à-dire sur l'axe des y.</p>
<p align='justify'></p>
<br/>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Anomaly-detection/blob/main/images/anomaly_detection_1.png" /><br/>
  Figure: (a) image originale, (b) segmentation de la vertèbre, (c) extraction des mesures de la vertèbre.
</p>



<video>
  <source src="[movie.mp4](https://github.com/isabelleysseric/Anomaly-detection/blob/main/images/anomaly_detection_program.mp4)" type="video/mp4">
</video>
<br/>
<br/>


