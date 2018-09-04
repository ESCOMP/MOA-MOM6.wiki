Welcome to the MOA-MOM6 wiki!

The following is the plan to unify the NUOPC caps for MOM6 between NCAR and EMC with the end result of a cap pushed back to GFDL’s MOM6 fork.

***
**Step 1:**  Create new fork - “MOA” of GFDL/MOM6  using the dev/master branch. Mariana will create this fork: https://github.com/ESCOMP/MOA-MOM6  (DONE)

**(DONE: August 1, 2018)** 

***
**Step 2:** EMC puts MOM6 cap it’s working on into “MOA” fork in branch created from dev/master called  “EMCcap” & puts EMC cap into this branch (DONE).    
EMC creates baseline using NEMS from this to check bit-for-bit later. 

**(August 8, 2018)**


***
**Step 3:**  NCAR makes branch off of dev/master  in “MOA fork” in branch “NCARcap”  & puts it’s cap into this branch (DONE).   
NCAR creates their own baseline from this fork using CMEPS. (DONE)
 
**(August 8, 2018)**

***
**Step 4:**  EMC uses “NCARcap” in NEMS and checks for working in NEMS.   
If yes, then “NCARcap” goes back to the MOA fork dev/master.   
If no EMC, add updates to the “NCARcap” branch and after it works in both NEMS and CMEPS it goes back to dev/master. 

**(August 16, 2018)**

_Status:_  Code compiles after adding extra ifdefs and removing a part of duplicated code.  However, the code still does not run.  Jiande is going section-by-section looking at the diff's to determine what the issue might be. 
Status:   EMC has pushed updates (Aug 9) to NCARcap so that the cap will compile within NEMS.  We are still working to have the NCARcap branch to run successfully within NEMS. 
Status Sept 4: NCARcap now works in NEMS, but issues with the rotation angle have come up as well as whether or not the ocean_init_sfc routine should be used.  

***
**Step 5:**   EMC pulls dev/master into “EMCcap” branch in the MOA fork.   Checks for bit-for-bit results with step 2 .

**(August 24, 2018)**

***
**Step 6:**  NCAR tests the “EMCcap” branch  and see’s if it gets bit-for-bit.  If no, NCAR and EMC work to put new updates behind “ifdef NEMS” or decide if the new features are acceptable and they want to keep them .

**(August 31, 2018)**   

***
**Step 7:** “EMCcap” branch goes back to dev/master of MOA fork. 

**(September 4, 2018)**   

***
**Step 8:** Talk to GFDL to see if they want a regression test for the NUOPC cap for their dev/master and how this testing will be done. 

**(Start conversation September 4, 2018)**

***

**Step 9:** 
Confirm all MOM6 code standards are met and that the mom cap and associated modules fully documented with Doxygen.  We need to make sure all the functions have Doxygen and the big section at the beginning is accurate, e.g., for the list of import/export fields, their standard names, and any special conversions applied to fields, etc.   We should note any remaining differences between CESM and NEMS (with ifdefs) as well. 
(Start **September 4, 2018** or anytime after code has been unified)

***

**Step 10:** Pull request to GFDL (and then back to the NCAR and EMC respective forks) 

**(ASAP!)**.  




