# For more info about the Experiment go to https://wiki.jlab.org/ciswiki/index.php/Bubble_Chamber

Original code can be found here https://github.com/gemc/detectors <br/>
The older directions can be found on the JLab wiki at https://wiki.jlab.org/ciswiki/index.php/Simulations_and_Backgrounds under the **gemc - Now (Fall 2015)** section. The below steps are a modification/update of those instructions.<br/>

Very much a work in progress!

***

## Using Geant4 Monte Carlo GEMC (2020)

To try on the interactive farm at JLab
1. ssh ifarm<br/>
for external user do<br/>
`ssh -Y <user>@login.jlab.org`<br/>
then do<br/>
`ssh -X <user>@ifarm`

2. Run JLab enviroment setup script<br/>
for c shell do<br/>
`source /site/12gev_phys/softenv.csh 2.4`<br/>
for bash do<br/>
`source /site/12gev_phys/softenv.sh 2.4`<br/>

3. You can double check the environment loaded correctly, for example<br/>
`which gemc` <br/>
output should look something like<br/>
 `$ /site/12gev_phys/2.4/Linux_CentOS7.7.1908-gcc9.2.0/gemc/2.8/gemc`

4. `mkdir /group/bubble/<user>`
5. `cd /group/bubble/<user>`

## Running With The Old Geometry (2015)</br>

6a. pull detector files from git via<br/>
`git clone https://github.com/gemc/detectors`

7a. The bubble chamber is in the injector folder<br/>
`cd detectors/injector/`

8a. Verify the files are setup to use the correct location for Perl in geometry.pl do<br/>
`nano geometry.pl`<br/>
if needed, for example if working on JLab farm you may have to<br/>
uncomment line 4 `#use lib ("$ENV{GEMC}/api/perl");` -> `use lib ("$ENV{GEMC}/api/perl");`<br/>
comment out line 5 `use lib ("$ENV{GEMC}/io");` -> `#use lib ("$ENV{GEMC}/io");`<br/>     

9a.To build the geomerty do<br/>
`./geometry.pl config.dat`<br/>    

10a. Modify bubble.gcard do <br/>
`nano bubble.gcard`<br/>
The gcard holds most of the variables relevant to a beam simulation. One of the lines will have the "BEAM_P" defined. Here you can change the beam momentum values, where it has the following format<br/>
`<option name="BEAM_P"     value"beam_particle, beam_momentum, beam_angle_theta, beam_angle_phi"/>`<br/>
for example<br/>
`<option name="BEAM_P"     value"e-, 8.00*MeV, -1.90*mrad, -3.42*mrad"/>`<br/>
Looking at the gcard you should see several more options you can change or modify as needed.<br/> 
The beam spread, format is `value="momentum_spread, beam_spread_angle_theta, beam_spread_angle_phi"`<br/>
The beam vertex, format is `value="(x_pos, y_pos, z_pos)pos_unit"`<br/>
Or the name and location for the out.ev output file<br/>

11a. To check overlaps do<br/>
`gemc bubble.gcard -USE_GUI=0 -CHECK_OVERLAPS=10`<br/>

12a. To print physics summary:<br/>
`gemc bubble.gcard -PHYS_VERBOSITY=10`<br/>

13a. To run the GEMC GUI do<br/>
`gemc bubble.gcard -USE_GUI=2`<br/>
Two windows should open, one will show a visualization of the geometry and the other will have the GEMC GUI control panel. In the GEMC GUI control panel if you click on generator you can see the beam parameters in addition to setting a number of events and running a simulation with the run button. If you click on G4Dialog, you get the standard Geant4 command line where you can run G4 commands. For example
to draw axes: /vis/scene/add/axes 0 0 0 0.5 m (Draws axes at (x0, y0, z0) of given length and colour – x, y and z will be red, green and blue)<br/>

14a. To run a simulation in batch mode with 1 million events<br/>
`gemc bubble.gcard -USE_GUI=0 -N=1000000 -PRINT_EVENT=100000`<br/>

15a. To convert the output file from ".ev" to a root file ".root" first you setup the Bank for evio2root to use. There are two perl scripts bank.pl and hit.pl which may need to be modified similar to step 8a.<br/>
uncomment line 4 `#use lib ("$ENV{GEMC}/api/perl");` -> `use lib ("$ENV{GEMC}/api/perl");`<br/>
comment out line 5 `use lib ("$ENV{GEMC}/io");` -> `#use lib ("$ENV{GEMC}/io");`<br/>
To build the bubble__bank.txt and bubble__hit.txt do<br/>  
`bank.pl config.dat`<br/>
`hit.pl config.dat`<br/>
Then to convert the out.ev to a root file do<br/>
`$BANKS/bin/evio2root -INPUTF=out.ev -B=bubble`<br/>
which will generate a root file out.root. If you set up the Banks files correctly the root file should have a TTree named "bubble" with four leafs detId, kinE, pid, hitn. In addition the root file should have another TTree named "generated" which has leaves corresponding to the physical variables of the generated electrons.<br/>

16a. Inside of the injectors directory is a ROOT macro named "bubbleFlux.C". This ROOT macro will make a plot of the photon energy spectrum and return the total number of gamma rays which entered detector 2 (by default the bubble cell) and the number of gamma rays in the final 100 KeV energy bins. Modify the ROOT macro as needed and run by opening root<br/>
`root`<br/>
then in the root prompt doing<br/>
`.x bubbleFlux.C("<root file name>")`<br/>

## Running With The New Geometry (2020) <br/>

6b. pull detector files from git via<br/>
`git clone https://github.com/dneto1729/BubbleChamberSim.git`

7b. At the moment, there are generating files for Python and Perl. For example, to generate the bubble__geometry.txt file do either<br/>
`python geometry.py config.dat`<br/>
or<br/>
`./geometry.pl config.dat`<br/>
You may need to inspect the relevant ".py" or ".pl" file to make sure they use the correct path for your version of Python or Perl.<br/>

8b. Verify inside of the working directory there is a directory named "cad" and check its contents<br/>
`ls cad/`<br/>
there should be several ply files and one gxml file.<br/> 

9b. Modify bubble_example.gcard do <br/>
`nano bubble_example.gcard`<br/>
The gcard holds most of the variables relevant to a beam simulation. On the line where "BEAM_P" is defined you can change the beam momentum values, where it has the following format<br/>
`<option name="BEAM_P"     value"beam_particle, beam_momentum, beam_angle_theta, beam_angle_phi"/>`<br/>
for example<br/>
`<option name="BEAM_P"     value"e-, 8.00*MeV, -1.90*mrad, -3.42*mrad"/>`<br/>
Looking at the gcard you should see several more options you can change or modify as needed.<br/> 
The beam spread, format is `value="momentum_spread, beam_spread_angle_theta, beam_spread_angle_phi"`<br/>
The beam vertex, format is `value="(x_pos, y_pos, z_pos)pos_unit"`<br/>
Or the name and location for the out.ev output file<br/>

10b. In order for GEMC to load the ply files double check that the gcard contains a line with<br/>
`<detector name="cad/" factory="CAD"/>`<br/>
This tells GEMC to load the CAD files in the cad/ directory<br/>

11b. The gxml file inside of the cad directory holds the properties of the volumes described by the ply files. Modify this file to change the position, angle, color, composition, or other G4 properties of the volumes. In order to track particles, at least one element must be given a sensitivity, hitType and identifier option defined in the gxml file as well. See [GEMC documentation](https://gemc.jlab.org/gemc/html/documentation/gdmlCadFactories.html) for more info.

### Running on the Batch Farm <br/>

Bubble experiment is set up for farm use with 500GB work storage; please use project bubble for your jobs (Group account: accelerator). Permissions are restricted for accelerator group, you can submit a request to the JLab help desk so they can make a user directory for you in /work/accel/bubble .<br/>

**Warning**: Below instructions will soon be out of date. JLab is moving from the older Auger/Swif1 batch system on the farm to a Slurm/Swif2 setup. Submitting jobs with Slurm (which accepts a bash script like input file) should be reasonably straightforward to follow. However, the instructions below will be updated soon to reflect the usage for the newer batch system.<br/>

1.`cd /work/accel/bubble/<user>`<br/>

2. Create a folder to store the gcards `mkdir cards`<br/>

3. Create a folder to store the output of the simulations `mkdir output`<br/>

4. `git clone https://github.com/maureeungaro/analysis.git`<br/>

5. `cd analysis/farm/gemc`<br/>

6. Modify file _Master_<br/> 
The only things you should need to modify are under `# Parameters set by user`<br/>
`GCARDSD` sets the path to the gcards you want to run over, path is absolute<br/>
`NEVENTS` sets the number of G4 events to run<br/>
`MULTI_JOBS` sets the number of parallel jobs to run (this is per gcard)<br/>
`OUTPUTD` sets the path where the output files will be stored, path is absolute<br/>
`DEBUG` "yes" will print out the jsub file, "no" will submit the job to the batch farm<br/>
`EXPSD` contains the path for the detector definitions, path is absolute<br/>
`INPUTFILES` should be sent to "none" for internal generator<br/>

7. Run _Master_ script to submit your jobs `./Master`<br/>


### Getting Position Data or Other Particle Data <br/>

See [GEMC page on Hit and Sensitivity](https://gemc.jlab.org/gemc/html/documentation/hitDefinition.html?highlight=sensitivity) for more information and a list of variables. Be advised, recording RAW variables will cause files to grow in size.

1. By default the bank file is set up to give the kinetic energy and identity of the particle that "hits" one of the two detector elements (detId 1 = radiator flux and detId 2 = bubble cell). If we want additional information, like position data, we can modify the bank file. <br/>

2. Open the bank.py file <br/>
`nano bank.pl` <br/>

3. Look at ```sub define_bank``` function. To get the x and y position data (in the global reference frame) we can add in the lines <br/>
`insert_bank_variable(\%configuration, $bankname, "avg_x",     8,  "Dd", "Average X position in global reference system (mm)");`<br/>
`insert_bank_variable(\%configuration, $bankname, "avg_y",     9,  "Dd", "Average Y position in global reference system");`<br/>
then save the modified bank.pl file.<br/>

4. Rebuild the bubble__bank.txt file<br/>
`./bank.pl config.dat`<br/>

5. Now we need to add one line to our gcard. Open the bubble gcard<br/>
`nano bubble.gcard`<br/>

6. Add in the option<br/>
`<option name="INTEGRATEDRAW" value="bubble"/>`<br/>

7. To add the new "RAW BANKS" to the root file, when converting from evio do<br/>
`$BANKS/bin/evio2root -INPUTF=out.ev -B=bubble -R=bubble`<br/>