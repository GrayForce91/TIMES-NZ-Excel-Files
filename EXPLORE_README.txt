EXPLORE SCENARIO: INPUT FILES FOR TIMES-NZ 3.0.8
Made 22 December 2026 with Claude for a student policy project. Not an EECA product.

WHAT THIS IS
Steady with the LNG terminal removed and extra domestic gas added. Everything else stays as in Steady.

WHAT HAS AND HAS NOT BEEN TESTED
Tested: the files load without errors next to EECA's gas supply file in the open-source xl2times converter.
Not tested: a full model run. Expect to fix small issues.

FILES
SubRES_TMPL/SubRES_DomesticGas_Sources.xlsx         new gas sources and their costs
SubRES_TMPL/SubRES_DomesticGas_Sources_trans.xlsx   limits them to the North Island
SuppXLS/Scen_DomesticGas_Explore.xlsx               main case: 60% of known contingent gas
SuppXLS/Scen_DomesticGas_DryHoles.xlsx              downside: two Todd Energy wells only
SuppXLS/Scen_DomesticGas_Strike.xlsx                upside: main case plus a 182 PJ find from 2036

HOW TO RUN IT
1. On GitHub, fork https://github.com/EECA-NZ/TIMES-NZ-Excel-Files
2. Upload these files to the matching folders in your fork.
3. Create a model in Veda Online (vedaonline.cloud) from your fork. EECA's README says there is a free one-week trial.
4. Navigator tab: select all files and Synchronise.
5. Run Manager: first solve steady-v308 unchanged and check it matches EECA's published results.
6. Copy the Steady scenario group and name it Explore.
   Untick: LNG_Imports_Steady, LNG_build_timing_Steady
   Tick:   DomesticGas_Sources, and ONE of DomesticGas_Explore, DomesticGas_DryHoles or DomesticGas_Strike
7. Create a case using that group and solve it. Compare it with steady-v308.

ASSUMPTIONS TO CHANGE IF YOU HAVE BETTER ONES
Cost of contingent gas: NZ$15/GJ. Cost of a new discovery: NZ$18/GJ. Both are placeholders.
EECA uses NZ$9.30/GJ for existing fields and NZ$20/GJ for LNG before terminal costs.

Questions about the model: times-nz@eeca.govt.nz
