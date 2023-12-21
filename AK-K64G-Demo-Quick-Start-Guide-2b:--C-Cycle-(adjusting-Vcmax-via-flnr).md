## NGEE-Arctic: AK-K64G simulation example 2 - Parameterization

This example 2B runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located, Using user-tuned parameter, `flnr`, Fraction of Leaf Nitrogen in Rubisco, to adjust specific PFT's photosynthesis parameter Vcmax, namely VCMAX25TOP (top canopy Vcmax at 25 degree C ) in ELM.

(1) It will start from an initial restart file from after-final-spinup in [regular run of a site](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT#option-2-regular-run-2-hours-per-site), but with option ``` --site_name=kougarok``` 

(2) It will modify 'clm_params.nc', parameter file for ELM to read, in a temporary work directory.

(3) Re-run ELM, using newly-generated 'clm_params.nc'. 

(4) Check specified PFT VCMAX25TOP (or GPP/NEP/NEE) output in jupyter notebook. 

REPEAT (2)-(4), for purpose to obtain a reasonbly well GPP simulation for site, or Vcmax if observed. <br>



<br>

<br>

<br>

**NOTE that** this demo is very similar to [Leaf parameter SLA modification](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2a:-Modifying-the-vegetation-parameter-Specific-Leaf-Area#ngee-arctic-ak-k64g-simulation-example-2---parameterization)


### I. Parametering ELM Demo Example B

 
**STEP 1. Modifying ELM PFT's leaf rubisco N fraction, `flnr`, to adjust VCMAX25TOP** <br>

- Click Jupyter Notebook for visualizing's Left Panel Folder brower, and click open folder `work/kougarok`, and one file, `clm_params.txt`, like following,

![Screen Shot 2022-08-30 at 2 10 26 PM](https://user-images.githubusercontent.com/1952960/187511925-acd6bbb8-3c3e-4490-afbd-1476f16c8f02.png)


<br>

OR, if `clm_params.txt` has already been opened, click the upper windows' tab:

<br>

<img width="1031" alt="Screen Shot 2022-10-10 at 4 08 02 PM" src="https://user-images.githubusercontent.com/1952960/194952537-8ea560d4-cb68-44d6-ad1c-f87fd05e2f76.png">

<br>


***NOTE*** that `clm_params.txt` is an ASCII file converted from `clm_params.nc` which actually read by ELM, and editable in juypter notebook text editor. 


- Scrolling down the file `clm_params.txt` to `Line 375-378` (shown in shade), where are the header information of parameter `flnr`. <br>
![Screen Shot 2022-08-30 at 2 35 19 PM](https://user-images.githubusercontent.com/1952960/187516677-5270a7a1-6455-4fc9-88a9-0f11f97d97d9.png)

- Further Scrolling down to `Line 1104-1129` (shown in shade), where are the PFT names and order for current ELM model.
![Screen Shot 2022-08-30 at 2 39 07 PM](https://user-images.githubusercontent.com/1952960/187517320-97729a55-73e2-48b6-9613-054537cc6cd2.png)

***NOTE*** that Line 1116 and 1117 are two primary PFTs possibly exit in high-latitude region, including Arctic, in default ELM model. **REMEMBER** their orders, 12th and 13th respectively. NEXT we will try to edit the `13th (c3_arctic_grass)` value of parameter `flnr`.

- Further Scrolling down to `Line 1485-1487` (shown in shaded are the 12th and 13th values for what we're interested in this Demo).

![Screen Shot 2022-08-30 at 2 53 10 PM](https://user-images.githubusercontent.com/1952960/187519628-5c14f5f9-4a8c-4d96-ad4d-77dfb853c9fc.png)


- For an example, modify default value of `0.1365` of the `13th (c3_arctic_grass)`, to `0.2365`. 

![Screen Shot 2022-08-30 at 2 56 21 PM](https://user-images.githubusercontent.com/1952960/187520265-dee295d0-d9fb-46aa-8a65-c446b7876e9c.png)

***NOTE*** that Jupyter Notebook text editor will automatically save this modified `clm_params.txt` file. For sure, you may click open menu `File` and chose `save text` to save your change(s).
![Screen Shot 2022-08-30 at 3 01 23 PM](https://user-images.githubusercontent.com/1952960/187521042-2e94c1a2-19c0-4116-afca-5102492627ef.png)

***AND***, this modified `clm_params.txt` will be converted back to overwrite `clm_params.nc` when running OLMT example script in STEP 2 next.

<br>
<br>


**STEP 2. Re-Run the model of ***`1 year transient simulation`*** using OLMT** <br>


- In Terminal for running ELM docker container, Type the following command, OR, copy/paste it. NOTE the command line is appended one more option ` --case_prefix=MyFlnr` so that this demo won't erase any previous same-site simulations.

```
docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ yuanfornl/elm-builds:elm_v2-for-ngee_multiarch /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_oneyear.sh --transient_years=1 --case_prefix=MyFlnr
```

<br>

OR, by pressing `UP-ARROW` key one time (to get the same command as used before), and append/edit NEW ` --case_prefix=MyFlnr`, as following:

<br>

<img width="782" alt="Screen Shot 2022-10-10 at 4 40 25 PM" src="https://user-images.githubusercontent.com/1952960/194949248-ecc408e3-773c-4d90-9433-dc80b84df12b.png">


<br>
<br>
<br>


**STEP 3. Visualizing new ELM output variable, VCMAX25TOP, and/or others.** <br>

- AFTER STEP 2 (re-run) finished, Click-open UPPER Tab `Plot_ELM_variable_v2.ipynb` file again.


<img width="1149" alt="Screen Shot 2022-10-10 at 3 29 29 PM" src="https://user-images.githubusercontent.com/1952960/194939526-13611c16-99ac-4d9a-987b-293d98f4bb3c.png">


- THEN, click that `restart the kernel & run all cells` button, ![image](https://user-images.githubusercontent.com/1952960/187474905-b5704c79-174c-4c1d-8467-00bb6a8e7ffd.png)
, it will run script in all-steps at once, and will plot ```**GPP**``` by default. NOTE this rerun script is Needed to refresh simulations just finished.

<br>

- Scrolling up/down to move your mouse pointer to cell `[3]`, and clicking the dropdown arrow, choose case name `MyFlnr_...`:  
<br>

<img width="719" alt="Screen Shot 2022-10-10 at 4 47 00 PM" src="https://user-images.githubusercontent.com/1952960/194950560-fc480037-10e2-4ae0-9bd1-c3f0938e6c5b.png">

<br>


- Click the `one-step advance` button ![image](https://user-images.githubusercontent.com/1952960/184708495-bfd0578f-acac-494b-ac94-6ef3205a4857.png) in the upper bar (OR CTRL+Enter) to move cursor down to cell `[5]`, choose `Individual PFTs`:

<br>

<img width="714" alt="Screen Shot 2022-10-10 at 4 48 27 PM" src="https://user-images.githubusercontent.com/1952960/194950918-ab5d0e98-94e8-4f19-8b9d-8f72148aa497.png">

<br>

- Scrolling up/down to move your mouse pointer to variable name dropdown box, and by clicking the dropdown arrow, it will show whole list of variables from ELM outputs, and Choose one, such as ```VCMAX25TOP```, Canopy Top Vcmax at 25 degree C, like:
<br>

<img width="750" alt="Screen Shot 2022-10-10 at 4 56 58 PM" src="https://user-images.githubusercontent.com/1952960/194951349-8c96a8ad-1f07-4d67-b04d-42bcb54a33cb.png">

<br>
<br>


- AND, then Clicking ```one-step advance button```, ![image](https://user-images.githubusercontent.com/1952960/184708495-bfd0578f-acac-494b-ac94-6ef3205a4857.png) in the upper bar, until end of script, 

OR, Clicking open menu `Run`, and clicking `Run Selected Cell and All Below`:

![Screen Shot 2022-08-30 at 3 42 08 PM](https://user-images.githubusercontent.com/1952960/187528910-764eedb7-edd9-4577-9c02-58db09b81846.png)



THEN, it will plot like following:
<br>
<img width="766" alt="Screen Shot 2022-10-10 at 4 50 58 PM" src="https://user-images.githubusercontent.com/1952960/194951601-0d88e31c-fbe3-498c-b26a-68e31f7d78e0.png">

<br>

***YOU may notice*** what have changed, comparing to default run shown in [the previous default Demo](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2:-one-year-simulation-of-transient-run#ii-visualizing-elm-outputs-in-jupyter-notebook).

<br>

<img width="733" alt="Screen Shot 2022-10-10 at 5 02 34 PM" src="https://user-images.githubusercontent.com/1952960/194951897-a07e8ab8-8a01-402e-ba09-02fdbe8b75cf.png">

<br>

<br>

<br>

**REPEAT STEP 1 - 3, to obtain reasonably well VCMAX for this `13th` (c3_arctic_grass) PFT. THEN changing other concerned PFT(s).** <br>

**FINALLY**, save modified `clm_params.nc` into your file systems, like following (back to Docker App)
<img width="1157" alt="Screen Shot 2022-08-30 at 11 05 45 PM" src="https://user-images.githubusercontent.com/1952960/187813603-aae2a1c5-4a4c-4a8b-bb41-4394da19b6b2.png">


<br>
<br>

### [Return to Home](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki)