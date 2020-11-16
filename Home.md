# For more info about the Experiment go to https://wiki.jlab.org/ciswiki/index.php/Bubble_Chamber

Below is tests of modifications to existing bubble code which can be found here https://github.com/gemc/detectors<br/>
The current directions can be found on the JLab wiki at https://wiki.jlab.org/ciswiki/index.php/Simulations_and_Backgrounds under the g**emc - Now (Fall 2015)** section. The below steps are a modification/update of those instructions.<br/>

Very much a work in progress!

***

## Using Geant4 Monte Carlo GEMC (2020)

To try on interactive farm at JLab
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

8. All of the pearl files need to have a line changed<br/>
     uncomment use lib ("$ENV{GEMC}/api/perl");<br/>
     comment out use lib ("$ENV{GEMC}/io"); <br/>
    
    There are some missing files bubble__*.txt 
    ...

