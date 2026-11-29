Please create a web application, using htlm/css/javascript.
The name of the application, is “ITCCB” for “IT Costs Crystal Ball”

## 1  What the application does


The application implements a 3 step process:
(1) the user describes the IT landscape of his current organisation
(2) the user describes his IT strategy and a few beliefs about AI impact & software costs
(3) The application proposes an overview of the 10 years plan, as charts (with a drop-down button) to select 

 The core principle of ITCCB is to split :
the assets into SaaS, Make (building and hosting) and Build (integration of software system that are bought but hosted by the company) 
the BUILD spending is categorised into :
NEW: adding new assets
KILL: removing existing assets (DECOM)
CARE: replace an asset (make or buy) by a new one 
MOC: makes the necessary changes for keep an asset in operational conditions 

Assets are measured in units, that can be added from SaaS to Build, and may be fractional. These units are measures of the asserts, such as value created, number of apps or functional scope (what they actually mean is left to the user)


## 2 Describing the IT landscape

## 2.1 Data Model
ITCCB uses a macro description of any information system, seen as a set of “assets”:

Asset description:
Total acquisition costs (M$ - all costs use millions of dollars as the unit) 
   This is an approximation of the acquisition cost (BUILD) for assets in use
Total volume in “units”  (the user may give a name to “unit”, such as apps, function point, value, etc.)
decomposed in SaaS, Make, Buy 
Acquisition costs and units are given for each category : Make, Buy, SaaS
The current budget for 2026 (Year 0)
BUILD: expenses in M$
Separated into SAAS, MAKE, BUY
RUN: expenses in M$
HOST: hosting costs for Make and Buy assets
LICENSES: license costs for BUY assets
SUPPORT: support cost is impacted by AI
OTHER : network, end-user devices
The average age for Make and Buy 
The fragility level which is a percentage from 0% to 100% that represents the part of the IS landscape that is not properly maintained (obsolescence, technical debt, vulnerabilities…) : it applies to MAKE and BUY units.
Fragility is important because it impacts quality of services. It also has an effect on support costs.


Variables are time series  V[0] = value in 2026 (from the user interface), V[N] value in 2026 + N (from the model)

Variables list:
ACQ_SAAS[Y]
ACQ_MAKE[Y]
ACQ_BUY[Y]
UNIT_SAAS[Y]
UNIT_MAKE[Y]
UNIT_BUY[Y]
BUILD_SAAS[Y]: build spend on the SaaS category in 2026
BUILD_MAKE[Y]: build spent on the MAKE category in 2026
BUILD_BUY[Y]: build spent on the BUY category in 2026
RUN_SAAS[Y]: run costs for SaaS (license costs for SaaS)
RUN_MAKE[Y]: hosting run costs for MAKE assets
RUN_BUY[Y]: hosting run costs for BUILD assets
RUN_UNIT[Y]: total for all three types of assets
AGE_MAKE[Y]: average age for MAKE assets
AGE_BUY[Y]: average age for MAKE assets
FRAG_MAKE[Y] : fragility= % of the make assets that exhibit fragility (obso, tech debit, cve, ..)
FRAG_BUY[Y] : fragility= % of the buy assets that exhibit fragility (obso, tech debit, cve, ..)
BUYTOSAAS[Y] : This is a part of BUILD spend that goes from Buy to SaaS


## 2.2 Default value

These are the default value to place in the UI (see below), that the user may change

AGE = 10,  applies both to Make & Buy
FRAG = 10% applies both to Make & Buy
RUN = 80 M$
RUN_SAAS = 10
RUN_BUY = 10
RUN_MAKE = 10
LICENSE = 10
SUPPORT = 10
OTHER = RUN - (RUN_SAAS + RUN_BUY + RUN_MAKE + LICENSE + SUPPORT )
BUILD = 60
NEW% = 10%
CARE% = 40%
KILL% = 5%
MOC% = 100% - (NEW% + CARE% + KILL%)
BUILD_SAAS = BUILD * SAAS% * (NEW% + KILL%)  
BUILD_MAKE = BUILD * MAKE% * (NEW% + KILL%) + BUILD * (CARE% + MOC%) * MakeRatio%
BUILD_BUY = BUILD * BUY% * (NEW% + KILL%) + BUILD * (CARE% + MOC%) * (1 - MakeRatio%)
UNIT_SAAS = 50
UNIT_MAKE = 150
UNIT_BUY = 100
ACQ_SAAS = SaaSBC *  RUN_SAAS
ACQ_MAKE = 200   (hosting is typically 5% of acquisition cost)
ACK_BUY = 200
MakeRatio = ACQ_MAKE / (ACQ_MAKE + ACQ_BUY)

The user is free to change, but it makes sense to see if the TCO for SaaS and Buy is roughly the same to get meaningful results. If the acquisition cost is 100, license in the Buy case is typically 5, and 25 for SaaS. Additional run costs for Buy will include 10 for hosting, while CARE & MOC will be 10 + 5 (hence TCO is globally the same)

## 3 Describing the software strategy

ITCCB uses a macro description of any information system
  budget_rate = IT spend trend (slider -5% to +5%)
  NEW %, Kill%, CARE% : sum is less than 100% : rest is MOC 
  SaaS %, Make% and rest is BUY% : these three percentages define on which type of assets 
  we want to invest (BUILD for NEW)

In addition to the strategy, ITCCB provides some additional sliders to describe the environment
vm_uc_rate : Moore’s Law : decrease of hosting costs (-4% default)
SW cost inflation: saas_rate and buy_rate  (+4% and +2% default)
ai_dev_rate: AI efficiency for build (make or integration) from A% in 2027 to B% in 2036 
    Default values: 10% in 2027 and 50% in 2036
    this saving is compared to 2026, with linear interpolation between 2027 and 2036
ai_op_rate : AI efficiency for Ops: from A% in 2027 to B% in 2036
     Default values: 5% in 2027 and 70% in 2036 


Last these are the “system parameters” that are hidden but accessible through a “setup button”’
SaaSBC: Saas Build Costs = percentage of onboarding/integration/first-year license as a ratio of one year of SaaS 
   (400% means 100$ spend for 25$ license first year and 75$ integration costs)
BuyIC : percentage of spend that is used for Integration Cost in a Buy project (default 50%)
KillFactor : percentage of a kill project versus the build (default 50% of initial build cost)
vm_uc_rate: yearly increase of processing unit cost (such as a vm) - default -4%
host_rate : yearly increase of hosting need per unit based on growth of data volume and complexity of operations (default +2%)
buy_rate : yearly inflation for software products (that we buy) (default +2%)
saas_rate : yearly inflation for SaaS products (that we rent) (default +4%)
MOC_treshold:  expected level of MOC (maintenance in operational condition) as a percentage of acquisition cost
               default value is 5%
CareToSaaS: When replacing a Buy asset with CARE, CareToSaaS (default 50%) is the percentage of cases when the new bought solution is SaaS, no longer a COTS.
BuytoSaas: approximate unit conversion factor so that 100$ spent on SaaS produce a TCO cost that similar 100$ spent on Buy. Here we assume that 40% of SaaS costs is for RUN, 60% is CARE and MOC
   Hence BuyToSaaS = (2.5 * UPS_BUY * (UC_BUY + UC_LICENSE)) / (UPS_SAAS * UC_SAAS)
           

## 4 Business logic for ITCCB

## 4.1 Simulation Model

Two previous blog posts are good resources to understand the business logic
https://informationsystemsbiology.blogspot.com/2018/07/managing-complexity-and-technical-debt.html
https://informationsystemsbiology.blogspot.com/2009/06/sustainable-it-budget-in-equation.html

the ITCCB model is a discrete§differential model where the state at year N is defined from the state at N - 1  (year 0 is the input)
it follows this pattern:
Repeat for N = 1 to 10
    compute BUDGET[N ] from the growth parameter 
    compute RUN[N] 
    compute BUILD[N] 
       budget, impact on assets  (number, acq value, age, fragility) 

BUDGET[0] = BUILD[0] + RUN[0]
BUDGET[N] = BUDGET[0] * (1 + budget_rate) ^ N

## 4.2 RUN costs equations

Equations for hosting:

RUN_SAAS[N] = UNIT_SAAS[N-1] * UC_SAAS * (1 + saas_rate) ^ N

With “unit cost”  UC_X = RUN_X[0] / UNIT_X[0]   for X = SAAS, MAKE and BUY

RUN_MAKE[N] = UNIT_MAKE[N-1] * UC_MAKE * (1 + host_rate) ^ N
                            *  (1 + vm_uc_rate) ^ N

RUN_BUY[N] = UNIT_BUY[N-1] * UC_BUY * (1 + host_rate) ^ N 
                            *  (1 + vm_uc_rate) ^ N

Equation for rest of RUN:

LICENSE[N] =
    UNIT_BUY[N-1]
    × UC_LICENSE
    × (1 + buy_rate)^N
UC_LICENSE = (LICENSE[0] / UNIT_BUY[0])

this equation supposes that all units of three kinds generate similar support
SUPPORT[N] =
    UNIT[N-1]
    × (SUPPORT[0] / UNIT[0])
    × (1 - ai_op_rate(N)) 
    x ((1 - FRAG[0]) / (1 - min(FRAG[N-1],90%)))
with UNIT[N] = UNIT_SAAS[N] + UNIT_MAKE[N] + UNIT_BUY[N]

We need these two functions (linear interpolation):
ai_op_rate(N) = efficiency ai improvement for ops at year N (0%: no improvement to 100% max)
ai_dev_rate(N) = efficiency ai improvement for dev at year N

OTHER[N] = OTHER[0]


Total equations

RUN_UNIT[N] = RUN_SAAS[N] + RUN_MAKE[N] + RUN_BUY[N]

RUN[N] = RUN_UNIT[N] + LICENSE[N] + SUPPORT[N] + OTHER[N]

BUILD[N] = BUDGET[N] - RUN[N]


## 4.3 BUILD costs equations

These equations explain:
- How the money is translated into added/substracted units (for each category)
- What this the impact on the build & make  assets : age & fragility 
Note that for simplification purposes, CARE replaces each asset in its category (and we do not update the acquisition value) also note that the acquisition cost equation for KILL% does not factor the evolution of build cost for the removed asset

The SaaS/Make/Buy repartition only applies to NEW and KILL project.
For CARE and MOC, they only apply to MAKE and BUY, and we use the acquisition value repartition:
MakeRatio% = ACQ_MAKE[N-1] / (ACQ_MAKE[N-1] + ACQ_BUY[N-1])

There is a part of BUILD spend that goes from Buy to SaaS
    BUYTOSAAS[N] = BUILD_BUY_CARE[N] * CareToSaaS
note that migration does not necessarily conserve the number of units. Buy units removed and SaaS units added are estimated independently from their respective unit costs. If units represent equivalent functional scope, a scope-preserving migration formula would be required instead.

Equations for SaaS:
-------------------
BUILD_SAAS[N] = BUILD[N] * SaaS% * (NEW% + KILL%)
UNIT_SAAS[N] = UNIT_SAAS[N-1] + 
               BUILD[N] * SaaS% * UPS_SAAS *  (NEW% / (1 + saas_rate) ^ N  -  (KILL% / KillFactor)) +
               BUYTOSAAS[N] * UPS_SAAS * BuyToSaaS  / (1 + saas_rate) ^ N 

ACQ_SAAS[N] = ACQ_SAAS[N-1] +  BUILD[N] * SaaS% * (NEW% - (KILL% / KillFactor)) + BUYTOSAAS[N]

UPS stands for "Units Per Spend"
with UPS_X  = UNITS_X[0] / ACQ_X[0]

Equations for Make:
------------------
BUILD_MAKE_CARE[N] = BUILD[N] * CARE% * MakeRatio%
BUILD_MAKE_MOC[N] = BUILD[N] * MOC% * MakeRatio%
BUILD_MAKE[N] = BUILD[N] * Make% * (NEW% + KILL%) + BUILD_MAKE_CARE[N] + BUILD_MAKE_MOC[N]
UNIT_MAKE[N] = UNIT_MAKE[N-1] + BUILD[N] * Make% * UPS_MAKE *
                              (NEW% - (KILL% / KillFactor))  /  (1 - ai_dev_rate(N))


ACQ_MAKE[N] = ACQ_MAKE[N - 1] + BUILD[N] * Make% * (NEW% - (KILL% / KillFactor))

age formula: every assets gets older by a year, but CARE who returns to zero, NEW that is zero, and KILL that is removed.
AGE_MAKE[N] = ( (AGE_MAKE[N-1] + 1 ) *
                (UNIT_MAKE[N-1] - 
                 UPS_MAKE * (BUILD[N] * Make% * (KILL% / KillFactor) + BUILD_MAKE_CARE[N]) / 
                    (1 - ai_dev_rate(N)))) /
               UNIT_MAKE[N]


We use this function that tells how fragility  evolves:
We compute the maintenance ratio = MOC spent / asset value (remaining assets)
Let legacyRatio = (UNIT_MAKE[N - 1] - 
                   ((UPS_MAKE * (BUILD_MAKE_CARE[N] + BUILD[N] * Make% * KILL% / KillFactor))) / 
                       (1 - ai_dev_rate(N)))
                  / UNIT_MAKE[N]
Let m = BUILD_MAKE_MOC[N] / (ACQ_MAKE[N] * legacyRatio)
If m > MOC_threshold  FRAG_MAKE[N] = legacyRatio * max(0%, FRAG_MAKE[N-1]  - (m - MOC_threshold))
If m <= MOC_threshold  FRAG_MAKE[N] = legacyRatio * min(100%, FRAG_MAKE[N - 1] + (MOC_threshold - m))

Equations for Buy:
------------------

BUILD_BUY_CARE[N] = BUILD[N] * CARE% * (1 - MakeRatio%)
BUILD_BUY_MOC[N] = BUILD[N] * MOC% * (1 - MakeRatio%)
BUILD_BUY[N] = BUILD[N] * Buy% * (KILL% + NEW%) + BUILD_BUY_CARE[N] + BUILD_BUY_MOC[N]
UNIT_BUY[N] = UNIT_BUY[N-1] 
              + BUILD[N] * Buy% * UPS_BUY  * NEW%  / 
                   ((1 - BuyIC) * (1 + buy_rate) ^ N + BuyIC * (1 - ai_dev_rate(N)))
              - BUILD[N] * Buy% * UPS_BUY * (KILL% / KillFactor) / 
                  ((1 - BuyIC) + BuyIC * (1 - ai_dev_rate(N)))
              - BUYTOSAAS[N] * UPS_BUY /  ((1 - BuyIC) + BuyIC * (1 - ai_dev_rate(N)))


ACQ_BUY[N] = ACQ_BUY[N - 1] + BUILD[N] * Buy% * (NEW% - (KILL% / KillFactor)) - BUYTOSAAS[N]

AGE_BUY[N] = ( (AGE_BUY[N-1] + 1 ) *
               (UNIT_BUY[N-1] - 
                 UPS_BUY * (BUILD_BUY_CARE[N] + BUILD[N] * Buy% * KILL% / KillFactor)
                     / ((1 - BuyIC) + BuyIC * (1 - ai_dev_rate(N))))) /
              UNIT_BUY[N]


BuyRenewFactor =
  (1 - BuyIC) + BuyIC * (1 - ai_dev_rate(N))

legacyRatioBuy =
  (UNIT_BUY[N-1]
   - UPS_BUY
     * (BUILD_BUY_CARE[N]
        + BUILD[N] * Buy% * KILL% / KillFactor)
     / BuyRenewFactor)
  / UNIT_BUY[N]

mBuy = BUILD_BUY_MOC[N]
       / (ACQ_BUY[N] * legacyRatioBuy)

FRAG_BUY[N] =
  legacyRatioBuy
  * max(0, min(1, FRAG_BUY[N-1] + MOC_threshold - mBuy))

FRAG[N] is the weighted average of FRAG_MAKE[N] and FRAG_BUY[N]


## 5 ITCCB user interface

## 5.1 Overall Layout 


ITCCB is a macro-forecast “food for thoughts” app that does not take itself too seriously. A crystal ball is explicitly displayed on the web page (it is a clickable image : see below).
The upper top part of the screen shows:
- the clickable crystal ball on the left
- "ITCCB by CCISSM" in the midle (clickable)
- a drop down button on the right that selects the output chart (5.2)

There are three parts:
Upper half of the screen  is the output (chart) section, where each chart shows some projected KPIs
    in the lower right corner of this part, there is a "table" button that prints on a separate window the ouput of the simulation as a big table where the columns are the years and the rows are all the variables
middle part of the UI is made of two collections of sliders:
  (a) the right block defines the strategy. 
  (b) the lest block contains a few sliders with a different color / style are used to describe the 10 years hypothesis about the environment from a software development perspective
Lower  left is a table like interface to enter the description of the IT system (section 2)


The application provides immediate recalculation when a slider is changed.
At the bottom of the UI, indicate clearly when (date) the app was generared (for version change)


## 5.2 Output charts 

Start the output chart section with this sentence
"your goal is to ajust your strategy to your hypothesis, to keep your IS average age constant (aging is the enemy of agility) and to keep your IS fragility below 10% (fragility is the enemy of quality of service)
An output chart is a 2D representation of 3-5 variable's evolution in time (2026 to 2036).
These are the the output charts 

- "results" (name of the chart): display the costs (total BUILD + RUN), the total number of units, the average age and the fragility - use a normalized base 100 = 2026 value to show all curves in one chart.
- "run costs" shows a cummulative view of RUN_SAAS, RUN_MAKE+RUN_BUY (called "hosting"), LICENSE, SUPPORT, OTHER
- "build costs" show a cummulative view of BUILD[Y], divided into NEW, KILL, CARE, MOC
- "acquisition costs" show a cummulative view of the acquisition costs for SaaS, Make and Buy
- "asset" shows a cummulative view of the evolution of units, divided into SaaS, Make and Buy

for stacked area charts that show a yearly repartition, use colored areas.


## 5.3 Starting State 

the starting state UI is a table where the user fills the missing numbers that describe 2026 (look at section 2.2 for the default values)
organize the input areas into blocks : Assets, Run Costs, Build Spent

the name “units” can be edited (the user can pick for instance "apps", "value", "function points")

below the line that shows the yearly BUILD 2026 budget, add in a green color a line
"sustainable BUILD" = SUSTAIN_BUILD = SUSTAIN_CARE + SUSTAIN_MOC

with r = 1 / AGE

SUSTAIN_CARE = ACQ * r

SUSTAIN_MOC =
  ACQ * max(0,
            (1 - r) * MOC_threshold
            - Default_Fragility * r)

note that SUSTAIN_BUILD is computed for Make and Buy, Default_Fragility is the average fragility in 2026.
SUSTAIN_MOC is obtained from the equation that says the that the decrease of fragilty because of replacement at (1/AGE) rate matches the increase for the rest (1 - 1/AGE) at (MOC_treshold - SUSTAIN_BUILD) 

## 5.4 sliders for strategy / environments 

there are two blocks of sliders, one next to the other :

strategy sliders
- yearly evolution of IT budget, from -5% to +5%/y, with default at zero
- repartition of build into 4 percentages (the summ is 100%): NEW, KILL, CARE, MOC - find a way to make the input easy, maybe three sliders between 0 to 100% and automated comptutation of the last.
- asset strategic repartition between SaaS, Make and Buy (sum is 100%). Same remark: make it easy to select the three so that the sum is 100%

two interesting equilibrium positions should be shown:
- on the CARE slider, the level that correspond to "iso-age" : e.g. 10 years mean to renew 10% each year
- on the MOC slide, the level that correspond to 5% of the asset values (keep fragility constant)

environments beliefs
AI : build improve in 2027 and 2036 (two percentages) 
AI : Ops improvement in 2027 and 2036
SaaS inflation: from -5% to +5%
SW Buy inflation: from -5% to +5%

under the belief section, add four buttons:
- "noAI" sets all AI impact to zero
- "noSaaS" sets all SaaS-related value to zero, but sets the inital budget accordingly (removes the SaaS spending). It sets CareToSaaS to zero.
- "Freeze" sets KILL% and NEW% to zero
- "Reset" remove the effects of the previous three buttons
  If any of the first three buttons is pressed, change its color so that the user knows that it was pressed

a setup button is positioned in a corner of the second block, that opens a window to edit the other parameters:
- host_rate
- vm_uc_rate
- SaaSBC
- BuyIC
- KillFactor
- MOCThreshold
- CareToSaaS
- BuyToSaaS
for each show: the name, the editable value, a short explanation

## 5.5  Additional output  

There are wwo additional windows that provide additional information

(1) if you click on the ball, you get a disclaimer 
I will let you write the appropriate disclaimer with this outline
- No one knows the future, this is a toy app to help you explore possible scenarios
- this is a crude model, many aspects are not represented
- this app is vide-coded for your enjoyment. It has not been fully tested yet. Please report bugs to ccissm@caseau.com

(2) if you click on the title ITCCB, you get a text that explains how the application works  (please generate that text from this markdown, being as pedagogic as possible, but keeping to one page) 
This explanation should start by saying that "this application is bought to you by CCISSM" and should include the CCISSM logo (png in the ITCCB directory)


## 6 Testing Guildelines

when testing, these are useful scenarios:
- only Make
- only Build
- only SaaS
- only Build becoming SaaS

It is best to test first without growth (nor kill) and without AI.




