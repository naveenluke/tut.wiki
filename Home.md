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

| ssh access  | Port    | Name |
| ----------- | ----------- | ----------- |
|workshop@35.202.72.121 |Port - 33001	 | 	nani |
|workshop@35.226.173.52 |Port - 33001	 | 	dasuklang |
|workshop@35.226.37.125 |Port - 33001	 | 	ashish |
|workshop@35.226.79.124 |Port - 33001	 | 	kuntala |
|workshop@35.238.138.98 |Port - 33001	 | 	lastborn |
|workshop@35.192.121.23 |Port - 33001	 | 	narjia |
|workshop@35.197.111.89 |Port - 33001	 | 	elangbam |
|workshop@35.230.25.157 |Port - 33001	 | 	sanborlang |
|workshop@35.227.153.240 |Port - 33001	 | 	shaban |
|workshop@35.233.233.23 |Port - 33001	 | 	prasenjit |
|workshop@35.233.234.169 |Port - 33001	 | 	kanhu |
|workshop@35.230.46.173 |Port - 33001	 | 	suman |
|workshop@35.236.18.150 |Port - 33001	 | 	zoliansanga |
|workshop@35.236.38.198 |Port - 33001	 | 	kristi |
|workshop@35.236.19.178 |Port - 33001	 | 	abbas |
|workshop@35.236.9.101 |Port - 33001	 | 	annushree |
|workshop@35.236.44.120 |Port - 33001	 | 	roselin |
|workshop@35.236.86.28 |Port - 33001	 | 	creaminar |
|workshop@35.236.75.108 |Port - 33001	 | 	debanjan |
|workshop@35.236.32.33 |Port - 33001	 | 	lily |
|workshop@35.229.100.32 |Port - 33001	 | 	chetia |
|workshop@104.196.190.75 |Port - 33001	 | 	manish |
|workshop@35.243.178.173 |Port - 33001	 | 	sabari |
|workshop@35.196.228.237 |Port - 33001	 | 	anurag |
|workshop@35.237.171.221 |Port - 33001	 | 	bak|

#### For Linux and Mac users
Download the ssh key to your current directory

Open Terminal

`wget https://raw.githubusercontent.com/naveenluke/tut/master/svr-ssh-key`


| ssh access      | Name |
| ----------- | ----------- |
|ssh -i svr-ssh-key workshop@35.202.72.121 -p 33001	 | 	nani |
|ssh -i svr-ssh-key workshop@35.226.173.52 -p 33001	 | 	dasuklang |
|ssh -i svr-ssh-key workshop@35.226.37.125 -p 33001	 | 	ashish |
|ssh -i svr-ssh-key workshop@35.226.79.124 -p 33001	 | 	kuntala |
|ssh -i svr-ssh-key workshop@35.238.138.98 -p 33001	 | 	lastborn |
|ssh -i svr-ssh-key workshop@35.192.121.23 -p 33001	 | 	narjia |
|ssh -i svr-ssh-key workshop@35.197.111.89 -p 33001	 | 	elangbam |
|ssh -i svr-ssh-key workshop@35.230.25.157 -p 33001	 | 	sanborlang |
|ssh -i svr-ssh-key workshop@35.227.153.240 -p 33001	 | 	shaban |
|ssh -i svr-ssh-key workshop@35.233.233.23 -p 33001	 | 	prasenjit |
|ssh -i svr-ssh-key workshop@35.233.234.169 -p 33001	 | 	kanhu |
|ssh -i svr-ssh-key workshop@35.230.46.173 -p 33001	 | 	suman |
|ssh -i svr-ssh-key workshop@35.236.18.150 -p 33001	 | 	zoliansanga |
|ssh -i svr-ssh-key workshop@35.236.38.198 -p 33001	 | 	kristi |
|ssh -i svr-ssh-key workshop@35.236.19.178 -p 33001	 | 	abbas |
|ssh -i svr-ssh-key workshop@35.236.9.101 -p 33001	 | 	annushree |
|ssh -i svr-ssh-key workshop@35.236.44.120 -p 33001	 | 	roselin |
|ssh -i svr-ssh-key workshop@35.236.86.28 -p 33001	 | 	creaminar |
|ssh -i svr-ssh-key workshop@35.236.75.108 -p 33001	 | 	debanjan |
|ssh -i svr-ssh-key workshop@35.236.32.33 -p 33001	 | 	lily |
|ssh -i svr-ssh-key workshop@35.229.100.32 -p 33001	 | 	chetia |
|ssh -i svr-ssh-key workshop@104.196.190.75 -p 33001	 | 	manish |
|ssh -i svr-ssh-key workshop@35.243.178.173 -p 33001	 | 	sabari |
|ssh -i svr-ssh-key workshop@35.196.228.237 -p 33001	 | 	anurag |
|ssh -i svr-ssh-key workshop@35.237.171.221 -p 33001	 | 	bak|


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
