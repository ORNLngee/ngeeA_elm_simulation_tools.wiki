## NGEE-Arctic: AK-K64G simulation example 2
This example 2 runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located. 

(1) It will start from an initial restart file from after-final-spinup in [regular run of a site](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT#option-2-regular-run-2-hours-per-site), but with option ``` --site_name=kougarok```

(2) It will copy 4 default ELM point input files, namely `domain.nc`, `surfdata.nc`, `surfdata.pftdyn.nc`, and `clm_parameters.nc`, to a temporary work directory for purpose of user modification.

(3) The model run will output an EXTRA user-specified variables and for individual PFT if variable(s) are for plants. An example user namelist, `user_nl_elm`, for such a purpose is in the temporary work directory as well. 

(4) Once again, the simulation is setup and executed using the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT) developed and maintained by Dan Ricciuto (ricciutodm@ornl.gov).

(5) ***Keep in mind*** that this demo is configured with ELM default input data of one half-degree grid which NGEE KM64 Site located within. AND you may notice that simulations would not be good if comparing to site-level observations. 

**FIELD/LAB Researchers** can contribute a lot to make model reasonably well.

### I. Quick Start Example 2

**NOTE** IF NOT YET but you'd like to try a NGEE-Arctic site other than Kougarok (code name: AK-64G), please do a full run of example using ` --site_name=beo`, or ` --site_name=teller`, or `--site_name=council`, as in [regular full run of a site](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT#option-2-regular-run-2-hours-per-site)


**Step 1. Create docker volume named "elmwork"** <br>

```
docker volume create elmwork
```

***OR,***
If you started Docker Desktop APP, it may be done like shown in following, by clicking upper-right corner button ```create+```:

<img width="1004" alt="Screen Shot 2022-08-29 at 10 59 39 PM" src="https://user-images.githubusercontent.com/1952960/187345551-9bdc8457-4719-41ed-b6c3-a111d558c872.png">

<br>
<br>

**Step 2. Run the model of ***`1 year transient simulation`*** using OLMT** <br>

* This example uses an OLMT built-in example script ```/tools/OLMT/examples/site_fullrun_docker_transient_nyears.sh``` to setup the simulation for the AK-64G (Kougarok ELM grid) and set the options including:

 - Prior to run OLMT, a few ELM input data for a site including parameter files are copied into a work directory for purpose of modification.

 - the number of transient simulation years, one year;

 - using an initial restart file from final spinup stage.


```
docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ yuanfornl/elm-builds:elm_v2-for-ngee_multiarch /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_nyears.sh --transient_years=1
```

<br>

***NOTE:*** ` /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_nyears.sh` can have 4 options:

(1) `--transient_years=*` or `-trsy=*` : for user-provided transient run years from 1850, by default 10 (i.e. 1850-1859). Full transient run is 165 (i.e. from 1850 - 2014).

(2) `--init_ncfile=*` or `-finit=*` : for user-provided restart initial file, including full path. By default is `/tools/OLMT/examples/site_fullrun_docker_tr_demo_ini.nc`, which is provided for `AK-K64G` transient run as an example. 

If you've already done [regular run of a site](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT#option-2-regular-run-2-hours-per-site), but with option ``` --site_name=kougarok```, you can set this option, like `-finit=/output/cime_run_dirs/OLMT_AK-K64G_ICB1850CNPRDCTCBC/run/OLMT_AK-64G_ICB1850CNPRDCTCBC.elm.h0.0601-01-01-00000.nc`

(3) `--site_name=*` or `-sn=*` : for user-provided NGEE Arctic site name, one of `kougarok` (default), `council`, `teller`, or `beo`. Other than default (kougarok), it must be used together with option (2), for an example, like `-finit=/output/cime_run_dirs/OLMT_AK-BEOG_ICB1850CNPRDCTCBC/run/OLMT_AK-BEOG_ICB1850CNPRDCTCBC.elm.h0.0601-01-01-00000.nc`, with `--site_name=beo` for NGEE-Arctic site `Utqiagvik` (beo stands for Barrow Ecological Observatory, a long-term ecological study sites outside Utqiagvik, AK).

(4) `--case_prefix=*` or `-prefix=*`: for user-defined simulation name prefix, default is `My`. For users to save and later compare ELM outputs of a different setups of a same site, this option is very useful. Otherwise, each time a total new simulation will run.
  
<br>

### II. Visualizing elm outputs in jupyter notebook

***NOTE:*** 
       
(1) assuming you've already installed Docker and its Desktop App.

(2) assuming you've already had 'yuanfornl/ngeeA_elm_simulation_tools' docker pulled as shown [here](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki/Analyzing-ELM-Output-in-Jupyter-Lab-(AK-K64G-Example)#step-1-download-docker-image-of-fasst_simulation_tools). 

And better (but not necessary) to have practiced with [example here](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki/Analyzing-ELM-Output-in-Jupyter-Lab#running-jupyter-lab-and-analyzing-elm-output).

<br>

**STEP 1. Launch/run docker 'yuanfornl/ngeeA_elm_simulation_tools'.** <br>

***In a NEW Terminal***, type the following command (OR, when you moving mouse pointer over the following, a 'copy' ibutton will show up and click it to copy, and then Paste it into Terminal):
```
docker run -t -i  -v elmdata:/home/jovyan/inputdata -v elmoutput:/home/jovyan/output/ -v elmwork:/home/jovyan/work/ -p 8888:8888 yuanfornl/ngeeA_elm_simulation_tools:elmlab_3.3.2
```

<br>

***if successful***, the following message will show in your terminal window,

<img width="829" alt="Screen Shot 2022-10-10 at 1 28 55 PM" src="https://user-images.githubusercontent.com/1952960/194922453-f9a7b0ae-d77c-4564-9b95-dc7bbc9a02e8.png">


<br>

***AS hinted***, do one of 3 methods to lanuch jupyter notebook, e.g. copy the last line with `http:// ` into YOUR internet browser. The following will be showing, maybe slightly different in yours. AND thereforward you're going to do visiualization in this browser windows.

<br>

<img width="899" alt="Screen Shot 2022-10-10 at 1 32 33 PM" src="https://user-images.githubusercontent.com/1952960/194923091-406a985e-d6aa-4160-8af3-90d3305321ff.png">

<br>

OR, ***FROM Docker Desktop APP***, 

- navigate to LEFT 'Containers', right-click the right column of 'ACTIONS' 3 vertical dots, of IMAGE 'yuanfornl/ngeeA_elm_simulation_tools' with STATUS 'Running'. It will show a few actions, like

<img width="1166" alt="Screen Shot 2022-09-22 at 1 22 14 PM" src="https://user-images.githubusercontent.com/1952960/191813385-bc9199eb-678e-4b87-82da-e1f618eff082.png">

- Click `View details`, will show like:

 
<img width="1162" alt="Screen Shot 2022-09-22 at 1 22 36 PM" src="https://user-images.githubusercontent.com/1952960/191813791-4902631f-b909-48d2-ac9c-49275347837f.png">


The bottom line with `http://` is clickable. By Clicking it will open in your internet brower.

<br>

**STEP 3. Visualizing specified ELM output variable of customized starting/ending years.** <br>
- Click-open LEFT pannel's scripts folder.

<img width="998" alt="Screen Shot 2022-10-10 at 1 36 13 PM" src="https://user-images.githubusercontent.com/1952960/194923436-fb1bebf3-bcf5-4a78-ac77-e09133b402a4.png">


***NOTE that:*** That blue-highlighted file, `plot_ELM_variable_v2.ipynb`, which is going to run in this example with **a few editing**.

<br>
<br>

- ***Click-open the script file***, `plot_ELM_variable_v2.ipynb`, it shall be showing:

<img width="1101" alt="Screen Shot 2022-10-10 at 1 38 00 PM" src="https://user-images.githubusercontent.com/1952960/194923745-f4b82e8a-905d-4e34-abc0-0ea6114c8464.png">



<br>

NOTE: pay attention to the upper bar with a few useful buttons, like 
![image](https://user-images.githubusercontent.com/1952960/191819577-4783388e-f22c-437a-abd1-1b4c40f17391.png)


AND, Click that fast-forward button, it will run script for current simulations in `elmoutput`, and pick the first one and plot default variable, GPP. Scrolling down to bottom, you will see:

<br>

<img width="1100" alt="Screen Shot 2022-10-10 at 1 40 04 PM" src="https://user-images.githubusercontent.com/1952960/194924070-ddfb1e9f-038e-411d-83e0-1192483bf9f2.png">


<br>


<br>



- ***Choose or EDIT*** a few options, e.g. `Case`, `Output file`, `Variable`, `starting year`, `ending year`, ...

<br>

***TIPS*** that elm run above only for 1 year, with output path of `/output/cime_run_dirs/My_AK-K64G_ICB20TRCNPRDCTC/run/`, file `ELM_output.nc` is default ELM output including a few hundred variables, and `ELM_output_pft.nc` is user-defined output with individual PFT specific varialbes (if any).

(1) ELM case. <br>

Scrolling up to Cell [3], you will see:

<img width="1101" alt="Screen Shot 2022-10-10 at 2 08 47 PM" src="https://user-images.githubusercontent.com/1952960/194929132-ce6ca56b-695d-439e-b4ea-e40e20de01f2.png">

<br>

The CASE name is ```My_AK-K64G_ICB20TRCNPRDCTC```. If you have multiple runs done, will be shown if you click the drop-down arrow.


<br>

(2) ELM output file, Combined PFTs or Individual PFTs

Further Scrolling down to Cell [5], you will see file choosing for visualizing (by default `Combined PFTs`):

<img width="1102" alt="Screen Shot 2022-10-10 at 2 09 18 PM" src="https://user-images.githubusercontent.com/1952960/194929371-ad414fb2-03f1-44f5-a61e-c5e717208a18.png">

<br>


(3) ELM output variable, starting year, and/or ending year

Scrolling down to [8], it will show drop-down box for variable to pick up (By default, GPP, 1850, 1851 or 2015),

<img width="1100" alt="Screen Shot 2022-10-10 at 2 09 35 PM" src="https://user-images.githubusercontent.com/1952960/194929742-51247e37-133b-4f62-8593-f3736cb47d71.png">


<br>

FOR AN EXAMPLE, Let's choose: Individual PFTs, TLAI (total leaf area index), 1850 - 1851, (AND moving mouse cursor or `cell` by clicking ```one-step advance button```, ![image](https://user-images.githubusercontent.com/1952960/184708495-bfd0578f-acac-494b-ac94-6ef3205a4857.png) in the upper bar):

<img width="753" alt="Screen Shot 2022-10-10 at 2 24 41 PM" src="https://user-images.githubusercontent.com/1952960/194930568-4ce4dc2f-d2d7-4a89-b0b1-e562244b2512.png">

<br>

<img width="774" alt="Screen Shot 2022-10-10 at 2 26 08 PM" src="https://user-images.githubusercontent.com/1952960/194930933-a8b26291-4a29-4179-b2f9-66b5598abcd5.png">


Until end of script, it will plot like following, 

<img width="1099" alt="Screen Shot 2022-10-10 at 2 26 25 PM" src="https://user-images.githubusercontent.com/1952960/194931103-1cbfb410-5f23-4de5-a1a0-c4bf7425cf54.png">

<br>

***NOTE*** that there are 3 lines of data, each of which is for a PFT in the simulation. Here in this example, site vegetation is composed of 3 PFTs, even-green boreal trees (index 3), deciduous shrubs (index 11) and arctic grasses (index 12).

<br>


### [Return to Home](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki)
