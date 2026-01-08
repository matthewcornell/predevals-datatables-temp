# instructions
Create a simple single-file web app (as @index.hml) that shows the following data in a table using https://datatables.net/ and https://datatables.net/extensions/columncontrol/ . Use JQuery for any DOM work, and use Bootstrap 5 for styling. See "data columns names and content" below for data details. Go ahead and generate the file along with instructions for viewing the file in a local browser. Keep the app as simple and clean as possible.


# data columns names and content
The data is a list of objects as shown in the `scores_table` variable below. The variable `score_col_name_to_text_map` below maps `scores_table` data item keys to table column names.

## table column names
```javascript
const score_col_name_to_text_map = new Map([
        ['model_id', 'Model'],
        ['wis_scaled_relative_skill', 'Rel. WIS'],
        ['wis', 'WIS'],
        ['ae_median_scaled_relative_skill', 'Rel. MAE'],
        ['ae_median', 'MAE'],
        ['interval_coverage_50', '50% Cov.'],
        ['interval_coverage_95', '95% Cov.'],
        ['n', 'N']
    ]
)
```


## data content
```javascript
const scores_table = [
    {
        'model_id': 'CADPH-FluCAT_Ensemble',
        'wis_scaled_relative_skill': 0.42341161017369,
        'wis': 397.637366513847,
        'ae_median_scaled_relative_skill': 0.61636159625835,
        'ae_median': 740.351404751498,
        'interval_coverage_50': 55.5555555555556,
        'interval_coverage_95': 100,
        'n': 28
    },
    {
        'model_id': 'CEPH-Rtrend_fluH',
        'wis_scaled_relative_skill': 0.655825240553901,
        'wis': 136.26356884058,
        'ae_median_scaled_relative_skill': 0.706254527818514,
        'ae_median': 176.145299145298,
        'interval_coverage_50': 19.2307692307692,
        'interval_coverage_95': 55.3418803418803,
        'n': 1480
    },
    {
        'model_id': 'CMU-TimeSeries',
        'wis_scaled_relative_skill': 0.689023454790443,
        'wis': 141.58673813712,
        'ae_median_scaled_relative_skill': 0.868372399100163,
        'ae_median': 213.563242163001,
        'interval_coverage_50': 46.901709401709404,
        'interval_coverage_95': 84.7222222222222,
        'n': 1855
    },
    {
        'model_id': 'CU-ensemble',
        'wis_scaled_relative_skill': 0.820946033852406,
        'wis': 168.006206800446,
        'ae_median_scaled_relative_skill': 0.898938623654081,
        'ae_median': 218.443376068377,
        'interval_coverage_50': 24.5726495726496,
        'interval_coverage_95': 61.4316239316239,
        'n': 1484
    },
    {
        'model_id': 'fjordhest-ensemble',
        'wis_scaled_relative_skill': 0.851801333354864,
        'wis': 171.940607046314,
        'ae_median_scaled_relative_skill': 0.947178000751173,
        'ae_median': 228.810163043478,
        'interval_coverage_50': 13.586956521739099,
        'interval_coverage_95': 45.6521739130435,
        'n': 1541
    },
    {
        'model_id': 'FluSight-baseline',
        'wis_scaled_relative_skill': 1,
        'wis': 208.50860367893,
        'ae_median_scaled_relative_skill': 1,
        'ae_median': 250.793803418803,
        'interval_coverage_50': 8.33333333333333,
        'interval_coverage_95': 50,
        'n': 1855
    },
    {
        'model_id': 'FluSight-ensemble',
        'wis_scaled_relative_skill': 0.81508009361884,
        'wis': 170.79103771832,
        'ae_median_scaled_relative_skill': 0.874605595694267,
        'ae_median': 217.626068376068,
        'interval_coverage_50': 15.8119658119658,
        'interval_coverage_95': 48.290598290598304,
        'n': 1378
    },
    {
        'model_id': 'FluSight-lop_norm',
        'wis_scaled_relative_skill': 0.715784784616023,
        'wis': 149.060515143069,
        'ae_median_scaled_relative_skill': 0.890590869352742,
        'ae_median': 220.798076923077,
        'interval_coverage_50': 20.8333333333333,
        'interval_coverage_95': 79.5940170940171,
        'n': 1378
    },
    {
        'model_id': 'FluSight-trained_mean',
        'wis_scaled_relative_skill': 0.607254157957592,
        'wis': 124.743190329747,
        'ae_median_scaled_relative_skill': 0.718833977326545,
        'ae_median': 186.179916719459,
        'interval_coverage_50': 21.1538461538462,
        'interval_coverage_95': 78.8461538461538,
        'n': 212
    },
    {
        'model_id': 'FluSight-trained_med',
        'wis_scaled_relative_skill': 0.716954039324724,
        'wis': 146.841712952224,
        'ae_median_scaled_relative_skill': 0.83194703703936,
        'ae_median': 210.254782237644,
        'interval_coverage_50': 21.1538461538462,
        'interval_coverage_95': 61.5384615384615,
        'n': 212
    },
    {
        'model_id': 'Gatech-ensemble_point',
        'wis_scaled_relative_skill': 0.962890255965427,
        'wis': 206.232507896693,
        'ae_median_scaled_relative_skill': 0.95089710544678,
        'ae_median': 241.848290598291,
        'interval_coverage_50': 12.0726495726496,
        'interval_coverage_95': 34.2948717948718,
        'n': 1456
    },
    {
        'model_id': 'Gatech-ensemble_prob',
        'wis_scaled_relative_skill': 1.28359000711575,
        'wis': 268.489489966555,
        'ae_median_scaled_relative_skill': 1.17639557428583,
        'ae_median': 293.135683760683,
        'interval_coverage_50': 5.44871794871795,
        'interval_coverage_95': 16.559829059829102,
        'n': 1456
    },
    {
        'model_id': 'ISU_NiemiLab-GPE',
        'wis_scaled_relative_skill': 0.682303357287888,
        'wis': 156.776074221086,
        'ae_median_scaled_relative_skill': 0.74620562637186,
        'ae_median': 203.154105302806,
        'interval_coverage_50': 23.0769230769231,
        'interval_coverage_95': 53.7179487179487,
        'n': 1431
    },
    {
        'model_id': 'JHU_CSSE-CSSE_Ensemble',
        'wis_scaled_relative_skill': 0.899097845171963,
        'wis': 176.114438058575,
        'ae_median_scaled_relative_skill': 0.895261116231925,
        'ae_median': 209.985906862745,
        'interval_coverage_50': 22.4264705882353,
        'interval_coverage_95': 46.6911764705882,
        'n': 1248
    },
    {
        'model_id': 'JHUAPL-DMD',
        'wis_scaled_relative_skill': 0.561012683001134,
        'wis': 116.919470145249,
        'ae_median_scaled_relative_skill': 0.734191560831866,
        'ae_median': 183.75630067164,
        'interval_coverage_50': 40.8119658119658,
        'interval_coverage_95': 91.3461538461538,
        'n': 1855
    },
    {
        'model_id': 'LosAlamos_NAU-CModel_Flu',
        'wis_scaled_relative_skill': 0.653991577040404,
        'wis': 174.111159017559,
        'ae_median_scaled_relative_skill': 0.824029273444577,
        'ae_median': 259.185576923077,
        'interval_coverage_50': 21.3461538461538,
        'interval_coverage_95': 68.6538461538462,
        'n': 1060
    },
    {
        'model_id': 'LUcompUncertLab-chimera',
        'wis_scaled_relative_skill': 1.03566961488508,
        'wis': 209.467952434039,
        'ae_median_scaled_relative_skill': 1.03092362320147,
        'ae_median': 248.064102564103,
        'interval_coverage_50': 14.957264957265002,
        'interval_coverage_95': 40.1709401709402,
        'n': 1855
    },
    {
        'model_id': 'MIGHTE-Joint',
        'wis_scaled_relative_skill': 0.808554479484263,
        'wis': 168.931081846897,
        'ae_median_scaled_relative_skill': 0.821067247527734,
        'ae_median': 202.782051282051,
        'interval_coverage_50': 16.3461538461538,
        'interval_coverage_95': 45.619658119658105,
        'n': 1484
    },
    {
        'model_id': 'MIGHTE-Nsemble',
        'wis_scaled_relative_skill': 0.796255062553843,
        'wis': 163.87617010405,
        'ae_median_scaled_relative_skill': 0.813467972405076,
        'ae_median': 198.720085470085,
        'interval_coverage_50': 18.8034188034188,
        'interval_coverage_95': 48.9316239316239,
        'n': 1484
    },
    {
        'model_id': 'MOBS-GLEAM_FLUH',
        'wis_scaled_relative_skill': 0.738813204383101,
        'wis': 158.495499780714,
        'ae_median_scaled_relative_skill': 0.747374696461735,
        'ae_median': 190.290118736384,
        'interval_coverage_50': 14.0522875816993,
        'interval_coverage_95': 40.6318082788671,
        'n': 1815
    },
    {
        'model_id': 'NEU_ISI-AdaptiveEnsemble',
        'wis_scaled_relative_skill': 0.742462298869334,
        'wis': 146.58480929736,
        'ae_median_scaled_relative_skill': 0.830706964323238,
        'ae_median': 196.646205357144,
        'interval_coverage_50': 16.40625,
        'interval_coverage_95': 53.6830357142857,
        'n': 1428
    },
    {
        'model_id': 'NEU_ISI-FluBcast',
        'wis_scaled_relative_skill': 0.721548134429792,
        'wis': 168.837043732892,
        'ae_median_scaled_relative_skill': 0.737407962551945,
        'ae_median': 206.276720351391,
        'interval_coverage_50': 11.7130307467057,
        'interval_coverage_95': 34.260614934114194,
        'n': 1196
    },
    {
        'model_id': 'NIH-Flu_ARIMA',
        'wis_scaled_relative_skill': 0.742003948725179,
        'wis': 148.0577441508,
        'ae_median_scaled_relative_skill': 0.787381009328147,
        'ae_median': 187.540305010893,
        'interval_coverage_50': 8.27886710239651,
        'interval_coverage_95': 38.3442265795207,
        'n': 1456
    },
    {
        'model_id': 'OHT_JHU-nbxd',
        'wis_scaled_relative_skill': 0.756892363270197,
        'wis': 150.907225306578,
        'ae_median_scaled_relative_skill': 0.885453881503921,
        'ae_median': 210.846485042735,
        'interval_coverage_50': 26.602564102564102,
        'interval_coverage_95': 65.491452991453,
        'n': 1802
    },
    {
        'model_id': 'PSI-PROF',
        'wis_scaled_relative_skill': 0.633235547665201,
        'wis': 135.269531345225,
        'ae_median_scaled_relative_skill': 0.780820832029819,
        'ae_median': 199.703440170941,
        'interval_coverage_50': 28.0982905982906,
        'interval_coverage_95': 81.7307692307692,
        'n': 1484
    },
    {
        'model_id': 'PSI-PROF_beta',
        'wis_scaled_relative_skill': 0.613940660717901,
        'wis': 152.975391274486,
        'ae_median_scaled_relative_skill': 0.714608213607173,
        'ae_median': 210.499656593406,
        'interval_coverage_50': 29.3956043956044,
        'interval_coverage_95': 69.5054945054945,
        'n': 1272
    },
    {
        'model_id': 'SigSci-TSENS',
        'wis_scaled_relative_skill': 0.910511544964184,
        'wis': 185.801487866532,
        'ae_median_scaled_relative_skill': 0.905267333463901,
        'ae_median': 222.677906976745,
        'interval_coverage_50': 24.6511627906977,
        'interval_coverage_95': 47.906976744186,
        'n': 1360
    },
    {
        'model_id': 'Stevens-ILIForecast',
        'wis_scaled_relative_skill': 1.42787781212871,
        'wis': 282.089547101449,
        'ae_median_scaled_relative_skill': 1.34950293850362,
        'ae_median': 319.496794871795,
        'interval_coverage_50': 13.1410256410256,
        'interval_coverage_95': 27.7777777777778,
        'n': 1855
    },
    {
        'model_id': 'UGA_CEID-Walk',
        'wis_scaled_relative_skill': 1.31987570766829,
        'wis': 310.114339067726,
        'ae_median_scaled_relative_skill': 1.20773931167791,
        'ae_median': 336.856625,
        'interval_coverage_50': 2.33516483516484,
        'interval_coverage_95': 7.14285714285714,
        'n': 1272
    },
    {
        'model_id': 'UGA_flucast-Copycat',
        'wis_scaled_relative_skill': 0.753012679808675,
        'wis': 176.456862458194,
        'ae_median_scaled_relative_skill': 0.880728349189928,
        'ae_median': 245.275641025641,
        'interval_coverage_50': 11.8589743589744,
        'interval_coverage_95': 48.878205128205096,
        'n': 1060
    },
    {
        'model_id': 'UGA_flucast-INFLAenza',
        'wis_scaled_relative_skill': 0.723996551710371,
        'wis': 151.216427942679,
        'ae_median_scaled_relative_skill': 0.854583287674005,
        'ae_median': 211.37232905983,
        'interval_coverage_50': 20.940170940170898,
        'interval_coverage_95': 63.4615384615385,
        'n': 1484
    },
    {
        'model_id': 'UGA_flucast-Scenariocast',
        'wis_scaled_relative_skill': 0.528321668487281,
        'wis': 129.578465121835,
        'ae_median_scaled_relative_skill': 0.635339199500574,
        'ae_median': 187.032967032967,
        'interval_coverage_50': 30.3571428571429,
        'interval_coverage_95': 70.1923076923077,
        'n': 1272
    },
    {
        'model_id': 'UGuelph-CompositeCurve',
        'wis_scaled_relative_skill': 0.839471857849345,
        'wis': 171.593396480331,
        'ae_median_scaled_relative_skill': 1.02140025251969,
        'ae_median': 250.342857142857,
        'interval_coverage_50': 22.6190476190476,
        'interval_coverage_95': 49.7619047619048,
        'n': 1070
    },
    {
        'model_id': 'UI_CompEpi-EpiGen',
        'wis_scaled_relative_skill': 1.25100238355063,
        'wis': 291.762941352126,
        'ae_median_scaled_relative_skill': 1.09469788156176,
        'ae_median': 304.40934065934,
        'interval_coverage_50': 2.47252747252747,
        'interval_coverage_95': 16.4835164835165,
        'n': 1325
    },
    {
        'model_id': 'UM-DeepOutbreak',
        'wis_scaled_relative_skill': 1.11235371265074,
        'wis': 236.504893293037,
        'ae_median_scaled_relative_skill': 1.03161034386355,
        'ae_median': 261.308276701135,
        'interval_coverage_50': 3.52564102564103,
        'interval_coverage_95': 18.3760683760684,
        'n': 1484
    },
    {
        'model_id': 'UMass-AR2',
        'wis_scaled_relative_skill': 0.883694961567666,
        'wis': 190.846196590388,
        'ae_median_scaled_relative_skill': 0.916508097821701,
        'ae_median': 235.564156501077,
        'interval_coverage_50': 10.3632478632479,
        'interval_coverage_95': 39.5299145299145,
        'n': 1480
    },
    {
        'model_id': 'UMass-flusion',
        'wis_scaled_relative_skill': 0.822300945304402,
        'wis': 174.070271452119,
        'ae_median_scaled_relative_skill': 0.863306400748407,
        'ae_median': 216.241762056131,
        'interval_coverage_50': 13.7445887445887,
        'interval_coverage_95': 47.4025974025974,
        'n': 1468
    },
    {
        'model_id': 'UMass-trends_ensemble',
        'wis_scaled_relative_skill': 0.944539916746572,
        'wis': 203.374692493497,
        'ae_median_scaled_relative_skill': 0.917958947213814,
        'ae_median': 232.020299145299,
        'interval_coverage_50': 8.226495726495731,
        'interval_coverage_95': 20.1923076923077,
        'n': 1484
    },
    {
        'model_id': 'UNC_IDD-InfluPaint',
        'wis_scaled_relative_skill': 0.610327168426072,
        'wis': 172.655268624367,
        'ae_median_scaled_relative_skill': 0.640123915674073,
        'ae_median': 212.731833525208,
        'interval_coverage_50': 9.3681917211329,
        'interval_coverage_95': 37.908496732026094,
        'n': 624
    },
    {
        'model_id': 'UVAFluX-CESGCN',
        'wis_scaled_relative_skill': 1.12629423653184,
        'wis': 228.941337902268,
        'ae_median_scaled_relative_skill': 1.03462992606938,
        'ae_median': 259.867799502153,
        'interval_coverage_50': 7.69230769230769,
        'interval_coverage_95': 21.1538461538462,
        'n': 520
    },
    {
        'model_id': 'UVAFluX-Ensemble',
        'wis_scaled_relative_skill': 0.790103779858241,
        'wis': 171.967687662579,
        'ae_median_scaled_relative_skill': 0.767555806880583,
        'ae_median': 198.80235042735,
        'interval_coverage_50': 11.3247863247863,
        'interval_coverage_95': 27.0299145299145,
        'n': 1855
    },
    {
        'model_id': 'VTSanghani-PRIME',
        'wis_scaled_relative_skill': 1.07955060766251,
        'wis': 203.575463818613,
        'ae_median_scaled_relative_skill': 1.01252241450156,
        'ae_median': 229.807200929152,
        'interval_coverage_50': 25.5516840882695,
        'interval_coverage_95': 44.1347270615563,
        'n': 1717
    }
]
```


# claude IGNORE
## output
To view the file in your browser:

Option 1 - Direct file open:
open index.html

Option 2 - Using a local server (recommended for best compatibility):
# Using Python 3
python3 -m http.server 8000
Then open http://localhost:8000/index.html

# Or using Node.js (if installed)
npx serve .
