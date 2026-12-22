# Statistic for P117

+ **$${\color{red}07.05.2026:}$$** For now I only count **FEROS** and **WFI** data, since GROND is still offline.
   * **WFI Bañados**: I check which target has been observed. For now, that is only **J10253030+1402078**. I will add additional blocks once we
     start observing the other targets. Each target will have quite different overheads.
   * **WFI Korhonen**: I count the images for **XX-CHA** separately, using 112.2659.001, the assigned time is randomly chosen and has
     to be checked.
   * There is no correct e-mail for Pereira yet.
   * The numbers for Arne and Sherry Suyu are based on the total number of hours (astronomical night) in the whole year.
+ **$${\color{red}12.05.2026:}$$**
   * update for Pereira's e-mail 
   * I added specific calculations for total execution time for the Ahrer program (**117.2ASK.001**). She has either 3 or 6 exposures per OB, with 122 or 93 sec of overhead per image. I use 110 sec as the average overhead for each individual image.
   * She also wants  a single exposure with lamp 3 every 2-3 hours (60 sec). Since these are calibration images, they are not counted for her. (She uses her PID, but the ESO archive still lists them as public data).
+ **$${\color{red}14.05.2026:}$$**
   * Small correction in reading the input file.
+ **$${\color{red}20.05.2026:}$$**
   * Adjusted overheads for Costa, since he uses 1 OB for 2 exposures.
+ **$${\color{red}08.06.2026:}$$**
   * **Correction for P117_pi.list**, one of A. Rau's PID'd for GROND does not have a validity date, and he used one from P116 for his SN2025uvo target. (Check with https://archive.eso.org/wdb/wdb/eso/sched_rep_arc/form )
   * Included Demianenko for **WFI**. Overheads are based on p2 OB, 20*150 sec + acquisition, 00:50:00 hr for total exposure, 01:20:20 hr for execution, i.e. approx. 91 sec overhead for each image.
   * Added **GROND** to the statistic. I am counting only IRACE images, since the FIERA shutter still has a problem (no FIERA images so far). Total exposure times for IRACE must be multiplied by 6 (6 co-adds of 10 sec each = 1 IRACE image)
   , compared to what the ESO archive lists. The overheads for IRACE are minimal, so I set them to 0.0 sec.
     So far, the number of IRACE images and total exposure times for Arne Rau are correct.
+ **$${\color{red}09.06.2026:}$$**
   * Adjusted the individual check for a **GROND** program, based on IRACE observations (exposure times and image numbers).
+ **$${\color{red}11.06.2026:}$$**
   * The **GROND** statistic now also counts the optical images, so you know how many files you should find in the archive. The total exposure time/execution time is only based on IRACE images; it is more reliable.

 + **$${\color{red}30.06.2026:}$$**
   * Adjusted overheads for the Vaughan DDT (117.2AS7.001) and Heidis FEROS programm (117.2ARH.001).
      
+ **$${\color{red}01.07.2026:}$$**
  * some minor changes for the pdf file
  
+ **$${\color{red}02.09.2026:}$$**
  * Some major changes, both in the script and the input file (**P117_pi.list**). We now have many more PIDs, and the DDT programs use the same PID.
  * I also changed the output style. The pdf is not really useful, since we have many "Service time" blocks in the next months. I think it is more useful to check the completion just before service time starts. Just run the script in notebook.
  * If you want, you can still create a pdf or a very simple (for now) html file. Feel free to change the format.

+ **$${\color{red}30.09.2026:}$$**
  * One small change in (**P117_pi.list**). The two Ahrer programs are now only differentiated by PID.
  * Now the script also counts and adds the extra wavelength calibs we take for Ahrer during the night. 
+ **$${\color{red}26.10.2026:}$$**
  * Some small changes in (**P117_pi.list**) and the script, to account for finally starting the WFI observations for Suyu, with the new PID for MACS_J0138

+ **$${\color{red}01.12.2026:}$$**
   * Johanna Müller-Horn: both programs (117.2ARA.001, 117.2ARB.001) are now counted together.
     
+ **$${\color{red}04.12.2026:}$$**
   * The **P117_ESOarchive_new** : some changes in python (after an update) and ESO query keywords, so this is a new version.

+ **$${\color{red}22.12.2026:}$$**
   * The **P117_ESOarchive_new** : this is a new copy from today (Dec. 22nd), which worked for my python version:
   * **Python version is 3.15.3.**
   * **Numpy version is 2.5.5.**
   * **Pandas version is 3.1.2.**
   * **Matplotlib version is 3.11.2.**
