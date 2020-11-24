# For more info about the Experiment go to https://wiki.jlab.org/ciswiki/index.php/Bubble_Chamber

Original code can be found here https://github.com/gemc/detectors <br/>
The current directions can be found on the JLab wiki at https://wiki.jlab.org/ciswiki/index.php/Simulations_and_Backgrounds under the **gemc - Now (Fall 2015)** section. The below steps are a modification/update of those instructions.<br/>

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

3. can double check environment loaded correctly, for example<br/>
`which gemc` <br/>
output should look something like<br/>
 `$ /site/12gev_phys/2.4/Linux_CentOS7.7.1908-gcc9.2.0/gemc/2.8/gemc`

4. `mkdir /group/bubble/<user>`
5. `cd /group/bubble/<user>`
6. pull detector files from git via<br/>
`git clone https://github.com/gemc/detectors`

7. The bubble chamber is in the injector folder<br/>
`cd detectors/injector/`

8. Modify geometry.pl do<br/>
`nano geometry.pl`<br/>
uncomment line 4 `#use lib ("$ENV{GEMC}/api/perl");` -> `use lib ("$ENV{GEMC}/api/perl");`<br/>
comment out line 5 `use lib ("$ENV{GEMC}/io");` -> `#use lib ("$ENV{GEMC}/io");`<br/>     

9. You can now do<br/>
`./geometry.pl config.dat`<br/>    

10. Modify bubble.gcard do <br/>
`nano bubble.gcard`<br/>
The gcard holds most of the variables relevant to a beam simulation. On line 5 you can change the beam momentum values, where it has the following format<br/>
`<option name="BEAM_P"     value"beam_particle, beam_momentum, beam_angle_theta, beam_angle_phi"/>`<br/>
for example<br/>
`<option name="BEAM_P"     value"e-, 8.00*MeV, -1.90*mrad, -3.42*mrad"/>`<br/>
On line 6 you can define the beam spread (format is `value="momentum_spread, beam_spread_angle_theta, beam_spread_angle_phi"`<br/>
On line 7 you can define the beam vertex (format is `value="(x_pos, y_pos, z_pos)pos_unit"`)<br/>
On line 12 you can define the name and location for the out.ev output file<br/>

11. To check overlaps do<br/>
`gemc bubble.gcard -USE_GUI=0 -CHECK_OVERLAPS=10`<br/>

12. To print physics summary:<br/>
`gemc bubble.gcard -PHYS_VERBOSITY=10`<br/>

13. To run the GEMC GUI do<br/>
`gemc bubble.gcard -USE_GUI=2`<br/>
Two windows should open, one will show a visualization of the geometry and the other will have the GEMC GUI control panel. In the GEMC GUI control panel if you click on generator you can see the beam parameters in addition to setting a number of events and running a simulation with the run botton. If you click on G4Dialog, you get the standard Geant4 command line where you can run G4 commands. For example
to draw axes: /vis/scene/add/axes 0 0 0 0.5 m (Draws axes at (x0, y0, z0) of given length and colour – x, y and z will be red, green and blue)<br/>

14. To run a simulation in batch mode with 1 million events<br/>
`gemc bubble.gcard -USE_GUI=0 -N=1000000 -PRINT_EVENT=100000`<br/>

15. To convert the output file from ".ev" to a root file ".root" first you setup the Bank for evio2root to use. There are two perl scripts bank.pl and hit.pl which must be modified similar to step 8.<br/>
uncomment line 4 `#use lib ("$ENV{GEMC}/api/perl");` -> `use lib ("$ENV{GEMC}/api/perl");`<br/>
comment out line 5 `use lib ("$ENV{GEMC}/io");` -> `#use lib ("$ENV{GEMC}/io");`<br/>
then do<br/>  
`bank.pl config.dat`<br/>
`hit.pl config.dat`<br/>
These two perl scripts will create a "bubble__bank.txt" and "bubble__hit.txt" which set the Bank(s) to be published using the evio2root converter.Then to convert the out.ev to a root file do<br/>
`$BANKS/bin/evio2root -INPUTF=out.ev -B=bubble`<br/>
which will generate a root file out.root. If you set-up the Banks files correctly the root file should have a TTree bubble with four leafs detId, kinE, pid, hitn.<br/>

16. ...