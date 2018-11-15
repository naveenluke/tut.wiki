# RNA-Seq Workshop NEHU, Tutorial

An educational tutorial and working demonstration pipeline for RNA-seq analysis including an introduction to: Next generation sequence file formats, reference genomes, gene annotation, expression analysis, differential expression analysis, alternative splicing analysis, data visualization, and interpretation.

Acknowledgements:
This tutorial page is partially forked and modified from <a href="https://github.com/griffithlab/rnaseq_tutorial/wiki">RNA-seq tutorial wiki</a> to stick with the workshop schedule.

Citation:
Malachi Griffith\*, Jason R. Walker, Nicholas C. Spies, Benjamin J. Ainscough, Obi L. Griffith\*. 2015. <a href="http://dx.doi.org/10.1371/journal.pcbi.1004393">Informatics for RNA-seq: A web resource for analysis on the cloud</a>. PLoS Comp Biol. 11(8):e1004393.


## Google cloud access

#### For Windows users

Right click <a href="https://raw.githubusercontent.com/naveenluke/tut/master/svr-ssh-key.ppk">here</a> and choose `save file as` to download ssh key.

And connect to cloud using <a href="https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html">Putty</a> and follow the instructions <a href="https://cloud.google.com/compute/docs/instances/connecting-advanced">here</a>.

| Host Name  | Port    | Name |
| ----------- | ----------- | ----------- |
workshop@35.224.39.202   | 33001 |  nani |
workshop@35.202.82.211   | 33001 |  dasuklang |
workshop@104.197.60.185  | 33001 |  ashish |
workshop@35.225.235.142  | 33001 |  kuntala |
workshop@35.238.116.5    | 33001 |  lastborn |
workshop@35.226.83.212   | 33001 |  narjia |
workshop@35.233.171.101  | 33001 |  elangbam |
workshop@35.227.168.250  | 33001 |  sanborlang |
workshop@35.230.46.173   | 33001 |  shaban |
workshop@35.230.25.157   | 33001 |  prasenjit |
workshop@35.233.233.23   | 33001 |  kanhu |
workshop@35.197.111.89   | 33001 |  suman |
workshop@35.236.109.122  | 33001 |  zoliansanga |
workshop@35.236.19.178   | 33001 |  kristi |
workshop@35.236.18.150   | 33001 |  abbas |
workshop@35.236.63.253   | 33001 |  annushree |
workshop@35.236.75.108   | 33001 |  roselin |
workshop@35.236.38.198   | 33001 |  creaminar |
workshop@35.236.25.72    | 33001 |  debanjan |
workshop@35.235.81.239   | 33001 |  lily |
workshop@35.237.179.13   | 33001 |  chetia |
workshop@35.231.165.124  | 33001 |  manish |
workshop@35.243.155.215  | 33001 |  sabari |
workshop@35.229.100.32   | 33001 |  anurag |
workshop@104.196.190.75  | 33001 |  bak|
workshop@35.201.5.158    | 33001 | unused1|
workshop@35.189.56.129   | 33001 | unused2|
workshop@35.189.50.217   | 33001 | unused3|
workshop@35.201.3.192    | 33001 | unused4|
workshop@35.197.169.169  | 33001 | unused5|

#### For Linux and Mac users
Download the ssh key to your current directory

Open Terminal

`wget https://raw.githubusercontent.com/naveenluke/tut/master/svr-ssh-key`


| ssh access      | Name |
| ----------- | ----------- |
|ssh -i svr-ssh-key workshop@35.224.39.202  -p 33001	 | 	nani |
|ssh -i svr-ssh-key workshop@35.202.82.211 -p 33001	 | 	dasuklang |
|ssh -i svr-ssh-key workshop@104.197.60.185 -p 33001	 | 	ashish |
|ssh -i svr-ssh-key workshop@35.225.235.142 -p 33001	 | 	kuntala |
|ssh -i svr-ssh-key workshop@35.238.116.5 -p 33001	 | 	lastborn |
|ssh -i svr-ssh-key workshop@35.226.83.212 -p 33001	 | 	narjia |
|ssh -i svr-ssh-key workshop@35.233.171.101 -p 33001	 | 	elangbam |
|ssh -i svr-ssh-key workshop@35.227.168.250 -p 33001	 | 	sanborlang |
|ssh -i svr-ssh-key workshop@35.230.46.173 -p 33001	 | 	shaban |
|ssh -i svr-ssh-key workshop@35.230.25.157 -p 33001	 | 	prasenjit |
|ssh -i svr-ssh-key workshop@35.233.233.23 -p 33001	 | 	kanhu |
|ssh -i svr-ssh-key workshop@35.197.111.89 -p 33001	 | 	suman |
|ssh -i svr-ssh-key workshop@35.236.109.122 -p 33001	 | 	zoliansanga |
|ssh -i svr-ssh-key workshop@35.236.19.178 -p 33001	 | 	kristi |
|ssh -i svr-ssh-key workshop@35.236.18.150 -p 33001	 | 	abbas |
|ssh -i svr-ssh-key workshop@35.236.63.253 -p 33001	 | 	annushree |
|ssh -i svr-ssh-key workshop@35.236.75.108 -p 33001	 | 	roselin |
|ssh -i svr-ssh-key workshop@35.236.38.198 -p 33001	 | 	creaminar |
|ssh -i svr-ssh-key workshop@35.236.25.72 -p 33001	 | 	debanjan |
|ssh -i svr-ssh-key workshop@35.235.81.239 -p 33001	 | 	lily |
|ssh -i svr-ssh-key workshop@35.237.179.13 -p 33001	 | 	chetia |
|ssh -i svr-ssh-key workshop@35.231.165.124 -p 33001	 | 	manish |
|ssh -i svr-ssh-key workshop@35.243.155.215 -p 33001	 | 	sabari |
|ssh -i svr-ssh-key workshop@35.229.100.32 -p 33001	 | 	anurag |
|ssh -i svr-ssh-key workshop@104.196.190.75 -p 33001	 | 	bak|
|ssh -i svr-ssh-key workshop@35.201.5.158 -p 33001 | unused1|
|ssh -i svr-ssh-key workshop@35.189.56.129 -p 33001 | unused2|
|ssh -i svr-ssh-key workshop@35.189.50.217 -p 33001 | unused3|
|ssh -i svr-ssh-key workshop@35.201.3.192 -p 33001 | unused4|
|ssh -i svr-ssh-key workshop@35.197.169.169 -p 33001 | unused5|

## Table of Contents
<ol start="0">
  <li><strong>Module 0 - Introduction to Unix and R</strong></li>
  <ol start="i">
    <li>[[Unix and R Bootcamp|Unix-Bootcamp]]</li>
    <li>[[Environment|Environment]]</li>
    <li>[[Resources|Resources]]</li>
  </ol>
  <li><strong>Module 1 - Introduction to RNA sequencing</strong></li>
  <ol start="i">
    <li>[[Installation|Installation]]</li>
    <li>[[Reference Genomes|Reference-Genome]]</li>
    <li>[[Annotations|Annotation]]</li>
    <li>[[Indexing|Indexing]]</li>
    <li>[[RNA-seq Data|RNAseq-Data]]</li>
    <li>[[PreAlignment QC|PreAlignment-QC]]</li>
  </ol>
  <li><strong>Module 2 - RNA-seq Alignment and Visualization</strong></li>
  <ol start="i">
    <li>[[Adapter Trim|Adapter-Trim]]</li>
    <li>[[Alignment|Alignment]]</li>
    <li>[[IGV|IGV-Tutorial]]</li>
    <li>[[Alignment Visualization|PostAlignment-Visualization]]</li>
    <li>[[Alignment QC|PostAlignment-QC]]</li>
  </ol>
  <li><strong>Module 3 - Expression and Differential Expression</strong></li>
  <ol start="i">  
    <li>[[Expression|Expression]]</li>
    <li>[[Differential Expression|Differential-Expression]]</li>
    <li>[[DE Visualization|DE-Visualization]]</li>
  </ol>

  <li><strong>Appendix</strong></li>
  <ol start="i">  
    <li>[[Saving Results|Saving-Your-Results]]</li>
    <li>[[Abbreviations|Abbreviations]]</li>
    <li>[[Practical Exercise Solutions|Solutions]]</li>
    <li>[[Integrated Assignment|Integrated-Assignment]]</li>
  </ol>
</ol>
