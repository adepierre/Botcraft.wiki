# Physics comparison with vanilla

This page contains the reports of the automated physics tests for all supported versions that have been tested. It is automatically updated every time a new build is created in the github actions.

It works by comparing the trajectories of a vanilla client and a botcraft client in a given configuration with the same player inputs (keyboard and mouse). A checkmark means that for all the ticks the difference between the position of the botcraft bot and the vanilla client was below 1e-6. A cross means the position was too far away from the vanilla one, with a detailed report of all the ticks in the trajectory and the corresponding positions. For more informations on the automated physics tests, you can check the physics [wiki page](https://github.com/adepierre/Botcraft/wiki).

(if you are viewing this page from the doxygen documentation, it may not be up-to-date, please refer to the [wiki page](https://github.com/adepierre/Botcraft/wiki/Physics-comparison-with-vanilla) for the latest version)
## 1.21.11
Last run on 03-02-2026 01:17, commit [3f3cd7cc7ae69d8275442185a7a02dac23db7cce](https://github.com/adepierre/Botcraft/tree/3f3cd7cc7ae69d8275442185a7a02dac23db7cce)


<details>
<summary>Test results</summary>


#### block transition

| Test | Result |
|---|---|
| sneak small step down | ✔ |
| sneak big step down | ✔ |
| step up crouching under block | ✔ |
| back and forth soul sand | ✔ |


#### collisions

| Test | Result |
|---|---|
| south | ✔ |
| north | ✔ |
| east | ✔ |
| west | ✔ |
| south facing east | ✔ |
| north facing east | ✔ |
| east facing east | ✔ |
| west facing east | ✔ |


#### elytra

| Test | Result |
|---|---|
| gliding looking straight | ✔ |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.980631</td><td>0.980631</td><td>0.518411</td><td>0.518411</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.791114</td><td>0.791114</td><td>0.539905</td><td>0.539905</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.57003</td><td>0.57003</td><td>0.571313</td><td>0.571313</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.320437</td><td>0.320437</td><td>0.613692</td><td>0.613692</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.0452747</td><td>0.0452747</td><td>0.667926</td><td>0.667926</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.734737</td><td>0.734737</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.801424</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.86811</td><td>${\color{red}0.838027}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.904521</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.937655</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.955746</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.980135</td><td>0.980135</td><td>0.518552</td><td>0.518552</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.789019</td><td>0.789019</td><td>0.54053</td><td>0.54053</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.56454</td><td>0.56454</td><td>0.573031</td><td>0.573031</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.309001</td><td>0.309001</td><td>0.617434</td><td>0.617434</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.0245432</td><td>0.0245432</td><td>0.675006</td><td>0.675006</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.746902</td><td>0.746902</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.820306</td><td>${\color{red}0.818797}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.89371</td><td>${\color{red}0.858052}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.933789</td><td>${\color{red}0.893774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.970261</td><td>${\color{red}0.913279}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.990174</td><td>${\color{red}0.923928}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


#### fall on

| Test | Result |
|---|---|
| concrete | ✔ |
| wall | ✔ |
| soul_sand | ✔ |
| slime | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.2</td><td>7.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.298</td><td>7.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.35151</td><td>7.35151</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>7.38072</td><td>7.38072</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>7.39667</td><td>7.39667</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>7.41119</td><td>7.41119</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>7.4244</td><td>7.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>7.43642</td><td>7.43642</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>7.44736</td><td>7.44736</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.45731</td><td>7.45731</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.42821</td><td>1.42821</td><td>7.46637</td><td>7.46637</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.76945</td><td>1.76945</td><td>7.47297</td><td>${\color{red}7.47132}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.02547</td><td>2.02547</td><td>7.47897</td><td>${\color{red}7.47582}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.19797</td><td>2.19797</td><td>7.48443</td><td>${\color{red}7.47992}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.28862</td><td>2.28862</td><td>7.4894</td><td>${\color{red}7.48364}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.29906</td><td>2.29906</td><td>7.49392</td><td>${\color{red}7.48703}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23089</td><td>2.23089</td><td>7.49804</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.08568</td><td>2.08568</td><td>7.50178</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.86497</td><td>1.86497</td><td>7.50519</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.57028</td><td>1.57028</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.20309</td><td>1.20309</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr></tbody></table></details> |
| cobweb | ✔ |
| cauldron | ✔ |
| hopper | ✔ |


#### jump bump

| Test | Result |
|---|---|
| creative long press | ✔ |
| creative short press sparse | ✔ |
| creative short press close | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>1.2</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>1.1216</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.0716}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.11456}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.14034}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.1558}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.16508}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17065}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr></tbody></table></details> |
| survival long press | ✔ |
| survival spam | ✔ |


#### walk on concrete#jump

| Test | Result |
|---|---|
| on the spot | ✔ |
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete#sneak

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward left | ✔ |
| forward swift sneak III | ✔ |


#### walk on concrete#sprint

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward right | ✔ |
| forward left | ✔ |
| backward left | ✔ |
| backward right | ✔ |


#### walk on ice

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on soul sand

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward soul speed III | ✔ |

</details>

## 1.21.10
Last run on 04-12-2025 22:30, commit [93ce6fdf8015392f323c06a988f477aa296e9770](https://github.com/adepierre/Botcraft/tree/93ce6fdf8015392f323c06a988f477aa296e9770)


<details>
<summary>Test results</summary>


#### block transition

| Test | Result |
|---|---|
| sneak small step down | ✔ |
| sneak big step down | ✔ |
| step up crouching under block | ✔ |
| back and forth soul sand | ✔ |


#### collisions

| Test | Result |
|---|---|
| south | ✔ |
| north | ✔ |
| east | ✔ |
| west | ✔ |
| south facing east | ✔ |
| north facing east | ✔ |
| east facing east | ✔ |
| west facing east | ✔ |


#### elytra

| Test | Result |
|---|---|
| gliding looking straight | ✔ |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.980631</td><td>0.980631</td><td>0.518411</td><td>0.518411</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.791114</td><td>0.791114</td><td>0.539905</td><td>0.539905</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.57003</td><td>0.57003</td><td>0.571313</td><td>0.571313</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.320437</td><td>0.320437</td><td>0.613692</td><td>0.613692</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.0452747</td><td>0.0452747</td><td>0.667926</td><td>0.667926</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.734737</td><td>0.734737</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.801424</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.86811</td><td>${\color{red}0.838027}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.904521</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.937655</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.955746</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.980135</td><td>0.980135</td><td>0.518552</td><td>0.518552</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.789019</td><td>0.789019</td><td>0.54053</td><td>0.54053</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.56454</td><td>0.56454</td><td>0.573031</td><td>0.573031</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.309001</td><td>0.309001</td><td>0.617434</td><td>0.617434</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.0245432</td><td>0.0245432</td><td>0.675006</td><td>0.675006</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.746902</td><td>0.746902</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.820306</td><td>${\color{red}0.818797}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.89371</td><td>${\color{red}0.858052}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.933789</td><td>${\color{red}0.893774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.970261</td><td>${\color{red}0.913279}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.990174</td><td>${\color{red}0.923928}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


#### fall on

| Test | Result |
|---|---|
| concrete | ✔ |
| wall | ✔ |
| soul_sand | ✔ |
| slime | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.2</td><td>7.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.298</td><td>7.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.35151</td><td>7.35151</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>7.38072</td><td>7.38072</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>7.39667</td><td>7.39667</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>7.41119</td><td>7.41119</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>7.4244</td><td>7.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>7.43642</td><td>7.43642</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>7.44736</td><td>7.44736</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.45731</td><td>7.45731</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.42821</td><td>1.42821</td><td>7.46637</td><td>7.46637</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.76945</td><td>1.76945</td><td>7.47297</td><td>${\color{red}7.47132}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.02547</td><td>2.02547</td><td>7.47897</td><td>${\color{red}7.47582}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.19797</td><td>2.19797</td><td>7.48443</td><td>${\color{red}7.47992}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.28862</td><td>2.28862</td><td>7.4894</td><td>${\color{red}7.48364}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.29906</td><td>2.29906</td><td>7.49392</td><td>${\color{red}7.48703}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23089</td><td>2.23089</td><td>7.49804</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.08568</td><td>2.08568</td><td>7.50178</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.86497</td><td>1.86497</td><td>7.50519</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.57028</td><td>1.57028</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.20309</td><td>1.20309</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr></tbody></table></details> |
| cobweb | ✔ |
| cauldron | ✔ |
| hopper | ✔ |


#### jump bump

| Test | Result |
|---|---|
| creative long press | ✔ |
| creative short press sparse | ✔ |
| creative short press close | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>1.2</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>1.1216</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.0716}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.11456}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.14034}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.1558}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.16508}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17065}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr></tbody></table></details> |
| survival long press | ✔ |
| survival spam | ✔ |


#### walk on concrete#jump

| Test | Result |
|---|---|
| on the spot | ✔ |
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete#sneak

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward left | ✔ |
| forward swift sneak III | ✔ |


#### walk on concrete#sprint

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward right | ✔ |
| forward left | ✔ |
| backward left | ✔ |
| backward right | ✔ |


#### walk on ice

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on soul sand

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward soul speed III | ✔ |

</details>







## 1.21.9
Last run on 08-11-2025 20:51, commit [e03df4d963064a79bca63a9a175947c1e5173378](https://github.com/adepierre/Botcraft/tree/e03df4d963064a79bca63a9a175947c1e5173378)


<details>
<summary>Test results</summary>


#### block transition

| Test | Result |
|---|---|
| sneak small step down | ✔ |
| sneak big step down | ✔ |
| step up crouching under block | ✔ |
| back and forth soul sand | ✔ |


#### collisions

| Test | Result |
|---|---|
| south | ✔ |
| north | ✔ |
| east | ✔ |
| west | ✔ |
| south facing east | ✔ |
| north facing east | ✔ |
| east facing east | ✔ |
| west facing east | ✔ |


#### elytra

| Test | Result |
|---|---|
| gliding looking straight | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.16802</td><td>1.16802</td><td>0.508504</td><td>0.508504</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.07613</td><td>1.07613</td><td>0.526206</td><td>0.526206</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.977448</td><td>0.977448</td><td>0.5537</td><td>0.5537</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.872767</td><td>0.872767</td><td>0.591493</td><td>0.591493</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.762799</td><td>0.762799</td><td>0.640018</td><td>0.640018</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.648167</td><td>0.648167</td><td>0.699638</td><td>0.699638</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.529422</td><td>0.529422</td><td>0.770657</td><td>0.770657</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.407048</td><td>0.407048</td><td>0.853329</td><td>0.853329</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.281475</td><td>0.281475</td><td>0.947859</td><td>0.947859</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.153079</td><td>0.153079</td><td>1.05441</td><td>1.05441</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.0221942</td><td>0.0221942</td><td>1.17313</td><td>1.17313</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.30409</td><td>1.30409</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.43554</td><td>${\color{red}1.43506}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.56744</td><td>${\color{red}1.50657}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.69935</td><td>${\color{red}1.57165}$</td><td>0</td><td>${\color{red}1}$</td></tr></tbody></table></details> |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.980631</td><td>0.980631</td><td>0.518411</td><td>0.518411</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.791114</td><td>0.791114</td><td>0.539905</td><td>0.539905</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.57003</td><td>0.57003</td><td>0.571313</td><td>0.571313</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.320437</td><td>0.320437</td><td>0.613692</td><td>0.613692</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.0452747</td><td>0.0452747</td><td>0.667926</td><td>0.667926</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.734737</td><td>0.734737</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.801424</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.86811</td><td>${\color{red}0.838027}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.904521</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.937655</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.955746</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.980135</td><td>0.980135</td><td>0.518552</td><td>0.518552</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.789019</td><td>0.789019</td><td>0.54053</td><td>0.54053</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.56454</td><td>0.56454</td><td>0.573031</td><td>0.573031</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.309001</td><td>0.309001</td><td>0.617434</td><td>0.617434</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.0245432</td><td>0.0245432</td><td>0.675006</td><td>0.675006</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.746902</td><td>0.746902</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.820306</td><td>${\color{red}0.818797}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.89371</td><td>${\color{red}0.858052}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.933789</td><td>${\color{red}0.893774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.970261</td><td>${\color{red}0.913279}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.990174</td><td>${\color{red}0.923928}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


#### fall on

| Test | Result |
|---|---|
| concrete | ✔ |
| wall | ✔ |
| soul_sand | ✔ |
| slime | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.2</td><td>7.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.298</td><td>7.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.35151</td><td>7.35151</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>7.38072</td><td>7.38072</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>7.39667</td><td>7.39667</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>7.41119</td><td>7.41119</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>7.4244</td><td>7.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>7.43642</td><td>7.43642</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>7.44736</td><td>7.44736</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.45731</td><td>7.45731</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.42821</td><td>1.42821</td><td>7.46637</td><td>7.46637</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.76945</td><td>1.76945</td><td>7.47297</td><td>${\color{red}7.47132}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.02547</td><td>2.02547</td><td>7.47897</td><td>${\color{red}7.47582}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.19797</td><td>2.19797</td><td>7.48443</td><td>${\color{red}7.47992}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.28862</td><td>2.28862</td><td>7.4894</td><td>${\color{red}7.48364}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.29906</td><td>2.29906</td><td>7.49392</td><td>${\color{red}7.48703}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23089</td><td>2.23089</td><td>7.49804</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.08568</td><td>2.08568</td><td>7.50178</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.86497</td><td>1.86497</td><td>7.50519</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.57028</td><td>1.57028</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.20309</td><td>1.20309</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr></tbody></table></details> |
| cobweb | ✔ |
| cauldron | ✔ |
| hopper | ✔ |


#### jump bump

| Test | Result |
|---|---|
| creative long press | ✔ |
| creative short press sparse | ✔ |
| creative short press close | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>1.2</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>1.1216</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.0716}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.11456}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.14034}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.1558}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.16508}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17065}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr></tbody></table></details> |
| survival long press | ✔ |
| survival spam | ✔ |


#### walk on concrete#jump

| Test | Result |
|---|---|
| on the spot | ✔ |
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete#sneak

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward left | ✔ |
| forward swift sneak III | ✔ |


#### walk on concrete#sprint

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward right | ✔ |
| forward left | ✔ |
| backward left | ✔ |
| backward right | ✔ |


#### walk on ice

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on soul sand

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward soul speed III | ✔ |

</details>









## 1.21.8
Last run on 28-12-2025 10:17, commit [e0851ef4dae23fb9c5f8fbba40fd41272105338a](https://github.com/adepierre/Botcraft/tree/e0851ef4dae23fb9c5f8fbba40fd41272105338a)


<details>
<summary>Test results</summary>


#### block transition

| Test | Result |
|---|---|
| sneak small step down | ✔ |
| sneak big step down | ✔ |
| step up crouching under block | ✔ |
| back and forth soul sand | ✔ |


#### collisions

| Test | Result |
|---|---|
| south | ✔ |
| north | ✔ |
| east | ✔ |
| west | ✔ |
| south facing east | ✔ |
| north facing east | ✔ |
| east facing east | ✔ |
| west facing east | ✔ |


#### elytra

| Test | Result |
|---|---|
| gliding looking straight | ✔ |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.980631</td><td>0.980631</td><td>0.518411</td><td>0.518411</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.791114</td><td>0.791114</td><td>0.539905</td><td>0.539905</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.57003</td><td>0.57003</td><td>0.571313</td><td>0.571313</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.320437</td><td>0.320437</td><td>0.613692</td><td>0.613692</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.0452747</td><td>0.0452747</td><td>0.667926</td><td>0.667926</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.734737</td><td>0.734737</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.801424</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.86811</td><td>${\color{red}0.838027}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.904521</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.937655</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.955746</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.980135</td><td>0.980135</td><td>0.518552</td><td>0.518552</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.789019</td><td>0.789019</td><td>0.54053</td><td>0.54053</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.56454</td><td>0.56454</td><td>0.573031</td><td>0.573031</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.309001</td><td>0.309001</td><td>0.617434</td><td>0.617434</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.0245432</td><td>0.0245432</td><td>0.675006</td><td>0.675006</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.746902</td><td>0.746902</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.820306</td><td>${\color{red}0.818797}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.89371</td><td>${\color{red}0.858052}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.933789</td><td>${\color{red}0.893774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.970261</td><td>${\color{red}0.913279}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.990174</td><td>${\color{red}0.923928}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


#### fall on

| Test | Result |
|---|---|
| concrete | ✔ |
| wall | ✔ |
| soul_sand | ✔ |
| slime | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.2</td><td>7.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.298</td><td>7.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.35151</td><td>7.35151</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>7.38072</td><td>7.38072</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>7.39667</td><td>7.39667</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>7.41119</td><td>7.41119</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>7.4244</td><td>7.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>7.43642</td><td>7.43642</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>7.44736</td><td>7.44736</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.45731</td><td>7.45731</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.42821</td><td>1.42821</td><td>7.46637</td><td>7.46637</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.76945</td><td>1.76945</td><td>7.47297</td><td>${\color{red}7.47132}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.02547</td><td>2.02547</td><td>7.47897</td><td>${\color{red}7.47582}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.19797</td><td>2.19797</td><td>7.48443</td><td>${\color{red}7.47992}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.28862</td><td>2.28862</td><td>7.4894</td><td>${\color{red}7.48364}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.29906</td><td>2.29906</td><td>7.49392</td><td>${\color{red}7.48703}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23089</td><td>2.23089</td><td>7.49804</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.08568</td><td>2.08568</td><td>7.50178</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.86497</td><td>1.86497</td><td>7.50519</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.57028</td><td>1.57028</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.20309</td><td>1.20309</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr></tbody></table></details> |
| cobweb | ✔ |
| cauldron | ✔ |
| hopper | ✔ |


#### jump bump

| Test | Result |
|---|---|
| creative long press | ✔ |
| creative short press sparse | ✔ |
| creative short press close | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>1.2</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>1.1216</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.0716}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.11456}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.14034}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.1558}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.16508}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17065}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr></tbody></table></details> |
| survival long press | ✔ |
| survival spam | ✔ |


#### walk on concrete#jump

| Test | Result |
|---|---|
| on the spot | ✔ |
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete#sneak

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward left | ✔ |
| forward swift sneak III | ✔ |


#### walk on concrete#sprint

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward right | ✔ |
| forward left | ✔ |
| backward left | ✔ |
| backward right | ✔ |


#### walk on ice

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on soul sand

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward soul speed III | ✔ |

</details>





## 1.21.7
Last run on 01-07-2025 19:07, commit [a673577228dbab69f63ea8f3298979aca0be8c10](https://github.com/adepierre/Botcraft/tree/a673577228dbab69f63ea8f3298979aca0be8c10)


<details>
<summary>Test results</summary>


#### fall on

|  | 1e-03 | 1e-06 |
|---|---|---|
| concrete | ✔ | ✔ |
| wall | ✔ | ✔ |
| soul_sand | ✔ | ✔ |
| slime | ❌ | ❌ |
| cobweb | ✔ | ✔ |
| cauldron | ✔ | ✔ |
| hopper | ✔ | ✔ |


#### walk on concrete

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward right | ✔ | ✔ |
| forward left | ✔ | ✔ |
| backward left | ✔ | ✔ |
| backward right | ✔ | ✔ |


#### walk on concrete#sprint

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on concrete#sneak

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward left | ✔ | ✔ |
| forward swift sneak III | ✔ | ✔ |


#### walk on concrete#jump

|  | 1e-03 | 1e-06 |
|---|---|---|
| on the spot | ✔ | ✔ |
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on ice

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on soul sand

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward soul speed III | ❌ | ❌ |


#### jump bump

|  | 1e-03 | 1e-06 |
|---|---|---|
| creative long press | ✔ | ✔ |
| creative short press sparse | ✔ | ✔ |
| creative short press close | ❌ | ❌ |
| survival long press | ✔ | ✔ |
| survival spam | ✔ | ✔ |


#### block transition

|  | 1e-03 | 1e-06 |
|---|---|---|
| sneak small step down | ✔ | ✔ |
| sneak big step down | ✔ | ✔ |
| step up crouching under block | ✔ | ✔ |
| back and forth soul sand | ✔ | ✔ |


#### collisions

|  | 1e-03 | 1e-06 |
|---|---|---|
| south | ✔ | ✔ |
| north | ✔ | ✔ |
| east | ✔ | ✔ |
| west | ✔ | ✔ |
| south facing east | ✔ | ✔ |
| north facing east | ✔ | ✔ |
| east facing east | ✔ | ✔ |
| west facing east | ✔ | ✔ |

</details>

























## 1.21.6
Last run on 09-08-2025 09:47, commit [4dee309ab49608b4b774f187e93182df8d055604](https://github.com/adepierre/Botcraft/tree/4dee309ab49608b4b774f187e93182df8d055604)


<details>
<summary>Test results</summary>


#### fall on

|  | 1e-03 | 1e-06 |
|---|---|---|
| concrete | ✔ | ✔ |
| wall | ✔ | ✔ |
| soul_sand | ✔ | ✔ |
| slime | ❌ | ❌ |
| cobweb | ✔ | ✔ |
| cauldron | ✔ | ✔ |
| hopper | ✔ | ✔ |


#### walk on concrete

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward right | ✔ | ✔ |
| forward left | ✔ | ✔ |
| backward left | ✔ | ✔ |
| backward right | ✔ | ✔ |


#### walk on concrete#sprint

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on concrete#sneak

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward left | ✔ | ✔ |
| forward swift sneak III | ✔ | ✔ |


#### walk on concrete#jump

|  | 1e-03 | 1e-06 |
|---|---|---|
| on the spot | ✔ | ✔ |
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on ice

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on soul sand

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward soul speed III | ✔ | ✔ |


#### jump bump

|  | 1e-03 | 1e-06 |
|---|---|---|
| creative long press | ✔ | ✔ |
| creative short press sparse | ✔ | ✔ |
| creative short press close | ❌ | ❌ |
| survival long press | ✔ | ✔ |
| survival spam | ✔ | ✔ |


#### block transition

|  | 1e-03 | 1e-06 |
|---|---|---|
| sneak small step down | ✔ | ✔ |
| sneak big step down | ✔ | ✔ |
| step up crouching under block | ✔ | ✔ |
| back and forth soul sand | ✔ | ✔ |


#### collisions

|  | 1e-03 | 1e-06 |
|---|---|---|
| south | ✔ | ✔ |
| north | ✔ | ✔ |
| east | ✔ | ✔ |
| west | ✔ | ✔ |
| south facing east | ✔ | ✔ |
| north facing east | ✔ | ✔ |
| east facing east | ✔ | ✔ |
| west facing east | ✔ | ✔ |

</details>





















## 1.21.5
Last run on 16-07-2025 03:00, commit [a673577228dbab69f63ea8f3298979aca0be8c10](https://github.com/adepierre/Botcraft/tree/a673577228dbab69f63ea8f3298979aca0be8c10)


<details>
<summary>Test results</summary>


#### fall on

|  | 1e-03 | 1e-06 |
|---|---|---|
| concrete | ✔ | ✔ |
| wall | ✔ | ✔ |
| soul_sand | ✔ | ✔ |
| slime | ❌ | ❌ |
| cobweb | ✔ | ✔ |
| cauldron | ✔ | ✔ |
| hopper | ✔ | ✔ |


#### walk on concrete

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward right | ✔ | ✔ |
| forward left | ✔ | ✔ |
| backward left | ✔ | ✔ |
| backward right | ✔ | ✔ |


#### walk on concrete#sprint

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on concrete#sneak

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward left | ✔ | ✔ |
| forward swift sneak III | ✔ | ✔ |


#### walk on concrete#jump

|  | 1e-03 | 1e-06 |
|---|---|---|
| on the spot | ✔ | ✔ |
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on ice

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on soul sand

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward soul speed III | ✔ | ✔ |


#### jump bump

|  | 1e-03 | 1e-06 |
|---|---|---|
| creative long press | ✔ | ✔ |
| creative short press sparse | ✔ | ✔ |
| creative short press close | ❌ | ❌ |
| survival long press | ✔ | ✔ |
| survival spam | ✔ | ✔ |


#### block transition

|  | 1e-03 | 1e-06 |
|---|---|---|
| sneak small step down | ✔ | ✔ |
| sneak big step down | ✔ | ✔ |
| step up crouching under block | ✔ | ✔ |
| back and forth soul sand | ✔ | ✔ |


#### collisions

|  | 1e-03 | 1e-06 |
|---|---|---|
| south | ✔ | ✔ |
| north | ✔ | ✔ |
| east | ✔ | ✔ |
| west | ✔ | ✔ |
| south facing east | ✔ | ✔ |
| north facing east | ✔ | ✔ |
| east facing east | ✔ | ✔ |
| west facing east | ✔ | ✔ |

</details>
























## 1.21.4
Last run on 10-08-2025 06:39, commit [4dee309ab49608b4b774f187e93182df8d055604](https://github.com/adepierre/Botcraft/tree/4dee309ab49608b4b774f187e93182df8d055604)


<details>
<summary>Test results</summary>


#### fall on

|  | 1e-03 | 1e-06 |
|---|---|---|
| concrete | ✔ | ✔ |
| wall | ✔ | ✔ |
| soul_sand | ✔ | ✔ |
| slime | ❌ | ❌ |
| cobweb | ✔ | ✔ |
| cauldron | ✔ | ✔ |
| hopper | ✔ | ✔ |


#### walk on concrete

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward right | ✔ | ✔ |
| forward left | ✔ | ✔ |
| backward left | ✔ | ✔ |
| backward right | ✔ | ✔ |


#### walk on concrete#sprint

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on concrete#sneak

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward left | ✔ | ✔ |
| forward swift sneak III | ✔ | ✔ |


#### walk on concrete#jump

|  | 1e-03 | 1e-06 |
|---|---|---|
| on the spot | ✔ | ✔ |
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on ice

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on soul sand

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward soul speed III | ✔ | ✔ |


#### jump bump

|  | 1e-03 | 1e-06 |
|---|---|---|
| creative long press | ✔ | ✔ |
| creative short press sparse | ✔ | ✔ |
| creative short press close | ❌ | ❌ |
| survival long press | ✔ | ✔ |
| survival spam | ✔ | ✔ |


#### block transition

|  | 1e-03 | 1e-06 |
|---|---|---|
| sneak small step down | ✔ | ✔ |
| sneak big step down | ✔ | ✔ |
| step up crouching under block | ✔ | ✔ |
| back and forth soul sand | ✔ | ✔ |


#### collisions

|  | 1e-03 | 1e-06 |
|---|---|---|
| south | ✔ | ✔ |
| north | ✔ | ✔ |
| east | ✔ | ✔ |
| west | ✔ | ✔ |
| south facing east | ✔ | ✔ |
| north facing east | ✔ | ✔ |
| east facing east | ✔ | ✔ |
| west facing east | ✔ | ✔ |

</details>



















## 1.21.1
Last run on 27-01-2026 14:22, commit [5e06fbfad19911d697277f839c55acf81857feed](https://github.com/adepierre/Botcraft/tree/5e06fbfad19911d697277f839c55acf81857feed)


<details>
<summary>Test results</summary>


#### block transition

| Test | Result |
|---|---|
| sneak small step down | ✔ |
| sneak big step down | ✔ |
| step up crouching under block | ✔ |
| back and forth soul sand | ✔ |


#### collisions

| Test | Result |
|---|---|
| south | ✔ |
| north | ✔ |
| east | ✔ |
| west | ✔ |
| south facing east | ✔ |
| north facing east | ✔ |
| east facing east | ✔ |
| west facing east | ✔ |


#### elytra

| Test | Result |
|---|---|
| gliding looking straight | ✔ |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.980631</td><td>0.980631</td><td>0.518411</td><td>0.518411</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.791114</td><td>0.791114</td><td>0.539905</td><td>0.539905</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.57003</td><td>0.57003</td><td>0.571313</td><td>0.571313</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.320437</td><td>0.320437</td><td>0.613692</td><td>0.613692</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.0452747</td><td>0.0452747</td><td>0.667926</td><td>0.667926</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.72216</td><td>${\color{red}0.734737}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.771513</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.79846</td><td>${\color{red}0.838027}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.813173</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.821206</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.825592</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.980135</td><td>0.980135</td><td>0.518552</td><td>0.518552</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.789019</td><td>0.789019</td><td>0.54053</td><td>0.54053</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.56454</td><td>0.56454</td><td>0.573031</td><td>0.573031</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.309001</td><td>0.309001</td><td>0.617434</td><td>0.617434</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.0245432</td><td>0.0245432</td><td>0.675006</td><td>0.675006</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.732577</td><td>${\color{red}0.746902}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.784967</td><td>${\color{red}0.818797}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.813572</td><td>${\color{red}0.858052}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.82919</td><td>${\color{red}0.893774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.837718</td><td>${\color{red}0.913279}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.842374</td><td>${\color{red}0.923928}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


#### fall on

| Test | Result |
|---|---|
| concrete | ✔ |
| wall | ✔ |
| soul_sand | ✔ |
| slime | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.2</td><td>7.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.298</td><td>7.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.35151</td><td>7.35151</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>7.38072</td><td>7.38072</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>7.39667</td><td>7.39667</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>7.41119</td><td>7.41119</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>7.4244</td><td>7.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>7.43642</td><td>7.43642</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>7.44736</td><td>7.44736</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.45731</td><td>7.45731</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.42821</td><td>1.42821</td><td>7.46637</td><td>7.46637</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.76945</td><td>1.76945</td><td>7.47297</td><td>${\color{red}7.47132}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.02547</td><td>2.02547</td><td>7.47897</td><td>${\color{red}7.47582}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.19797</td><td>2.19797</td><td>7.48443</td><td>${\color{red}7.47992}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.28862</td><td>2.28862</td><td>7.4894</td><td>${\color{red}7.48364}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.29906</td><td>2.29906</td><td>7.49392</td><td>${\color{red}7.48703}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23089</td><td>2.23089</td><td>7.49804</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.08568</td><td>2.08568</td><td>7.50178</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.86497</td><td>1.86497</td><td>7.50519</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.57028</td><td>1.57028</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.20309</td><td>1.20309</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr></tbody></table></details> |
| cobweb | ✔ |
| cauldron | ✔ |
| hopper | ✔ |


#### jump bump

| Test | Result |
|---|---|
| creative long press | ✔ |
| creative short press sparse | ✔ |
| creative short press close | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>1.2</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>1.1216</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.0716}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.11456}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.14034}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.1558}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.16508}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17065}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr></tbody></table></details> |
| survival long press | ✔ |
| survival spam | ✔ |


#### walk on concrete#jump

| Test | Result |
|---|---|
| on the spot | ✔ |
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete#sneak

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward left | ✔ |
| forward swift sneak III | ✔ |


#### walk on concrete#sprint

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on concrete

| Test | Result |
|---|---|
| forward | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.5196</td><td>${\color{red}2.598}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.63544</td><td>${\color{red}2.74951}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.79668</td><td>${\color{red}2.93023}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.98272</td><td>${\color{red}3.12691}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>3.1823</td><td>${\color{red}3.33229}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>3.38927</td><td>${\color{red}3.54243}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>3.60028</td><td>${\color{red}3.75517}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>3.81349</td><td>${\color{red}3.96932}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>3.9299</td><td>${\color{red}4.08625}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>3.99346</td><td>${\color{red}4.15009}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>4.02816</td><td>${\color{red}4.18495}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward right | ✔ |
| forward left | ✔ |
| backward left | ✔ |
| backward right | ✔ |


#### walk on ice

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### walk on soul sand

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward soul speed III | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.598</td><td>${\color{red}2.65827}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.66688</td><td>${\color{red}2.79217}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.75198</td><td>${\color{red}2.91275}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.84592</td><td>${\color{red}3.02608}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.94469</td><td>${\color{red}3.13543}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.99862</td><td>${\color{red}3.19514}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.02807</td><td>${\color{red}3.22774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.04414</td><td>${\color{red}3.24554}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.05292</td><td>${\color{red}3.25526}$</td><td>1</td><td>1</td></tr></tbody></table></details> |

</details>


## 1.21
Last run on 15-04-2025 22:55, commit [ab4c384e41bbbb9ed1be2487ceb5f56762ee96cd](https://github.com/adepierre/Botcraft/tree/ab4c384e41bbbb9ed1be2487ceb5f56762ee96cd)


<details>
<summary>Test results</summary>


#### fall on

|  | 1e-03 | 1e-06 |
|---|---|---|
| concrete | ✔ | ✔ |
| wall | ✔ | ✔ |
| soul_sand | ✔ | ✔ |
| slime | ❌ | ❌ |
| cobweb | ✔ | ✔ |
| cauldron | ✔ | ✔ |
| hopper | ✔ | ✔ |


#### walk on concrete

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward right | ✔ | ✔ |
| forward left | ✔ | ✔ |
| backward left | ✔ | ✔ |
| backward right | ✔ | ✔ |


#### walk on concrete#sprint

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on concrete#sneak

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward left | ✔ | ✔ |
| forward swift sneak III | ✔ | ✔ |


#### walk on concrete#jump

|  | 1e-03 | 1e-06 |
|---|---|---|
| on the spot | ✔ | ✔ |
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on ice

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on soul sand

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward soul speed III | ✔ | ✔ |


#### jump bump

|  | 1e-03 | 1e-06 |
|---|---|---|
| creative long press | ✔ | ✔ |
| creative short press sparse | ✔ | ✔ |
| creative short press close | ❌ | ❌ |
| survival long press | ✔ | ✔ |
| survival spam | ✔ | ✔ |


#### block transition

|  | 1e-03 | 1e-06 |
|---|---|---|
| sneak small step down | ✔ | ✔ |
| sneak big step down | ✔ | ✔ |
| step up crouching under block | ✔ | ✔ |
| back and forth soul sand | ✔ | ✔ |


#### collisions

|  | 1e-03 | 1e-06 |
|---|---|---|
| south | ✔ | ✔ |
| north | ✔ | ✔ |
| east | ✔ | ✔ |
| west | ✔ | ✔ |
| south facing east | ✔ | ✔ |
| north facing east | ✔ | ✔ |
| east facing east | ✔ | ✔ |
| west facing east | ✔ | ✔ |

</details>


































## 1.20.4
Last run on 08-05-2025 23:47, commit [b0a23e534e18f9aac4ef99e02bcf06fd8deba56b](https://github.com/adepierre/Botcraft/tree/b0a23e534e18f9aac4ef99e02bcf06fd8deba56b)


<details>
<summary>Test results</summary>


#### fall on

|  | 1e-03 | 1e-06 |
|---|---|---|
| concrete | ✔ | ✔ |
| wall | ✔ | ✔ |
| soul_sand | ✔ | ✔ |
| slime | ❌ | ❌ |
| cobweb | ✔ | ✔ |
| cauldron | ✔ | ✔ |
| hopper | ✔ | ✔ |


#### walk on concrete

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward right | ✔ | ✔ |
| forward left | ✔ | ✔ |
| backward left | ✔ | ✔ |
| backward right | ✔ | ✔ |


#### walk on concrete#sprint

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on concrete#sneak

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward left | ✔ | ✔ |
| forward swift sneak III | ❌ | ❌ |


#### walk on concrete#jump

|  | 1e-03 | 1e-06 |
|---|---|---|
| on the spot | ✔ | ✔ |
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on ice

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on soul sand

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward soul speed III | ❌ | ❌ |


#### jump bump

|  | 1e-03 | 1e-06 |
|---|---|---|
| creative long press | ✔ | ✔ |
| creative short press sparse | ✔ | ✔ |
| creative short press close | ✔ | ✔ |
| survival long press | ✔ | ✔ |
| survival spam | ✔ | ✔ |


#### block transition

|  | 1e-03 | 1e-06 |
|---|---|---|
| sneak small step down | ✔ | ✔ |
| sneak big step down | ✔ | ✔ |
| step up crouching under block | ✔ | ✔ |
| back and forth soul sand | ✔ | ✔ |


#### collisions

|  | 1e-03 | 1e-06 |
|---|---|---|
| south | ✔ | ✔ |
| north | ✔ | ✔ |
| east | ✔ | ✔ |
| west | ✔ | ✔ |
| south facing east | ✔ | ✔ |
| north facing east | ✔ | ✔ |
| east facing east | ✔ | ✔ |
| west facing east | ✔ | ✔ |

</details>






























## 1.18.2
Last run on 26-09-2025 16:43, commit [100715fab248ded7750d3c153c0262f36e331c25](https://github.com/adepierre/Botcraft/tree/100715fab248ded7750d3c153c0262f36e331c25)


<details>
<summary>Test results</summary>


#### fall on

|  | 1e-03 | 1e-06 |
|---|---|---|
| concrete | ✔ | ✔ |
| wall | ✔ | ✔ |
| soul_sand | ✔ | ✔ |
| slime | ❌ | ❌ |
| cobweb | ❌ | ❌ |
| cauldron | ✔ | ✔ |
| hopper | ✔ | ✔ |


#### walk on concrete

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ❌ | ❌ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward right | ✔ | ✔ |
| forward left | ✔ | ✔ |
| backward left | ✔ | ✔ |
| backward right | ✔ | ✔ |


#### walk on concrete#sprint

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on concrete#sneak

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward left | ✔ | ✔ |


#### walk on concrete#jump

|  | 1e-03 | 1e-06 |
|---|---|---|
| on the spot | ✔ | ✔ |
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on ice

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on soul sand

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward soul speed III | ❌ | ❌ |


#### jump bump

|  | 1e-03 | 1e-06 |
|---|---|---|
| creative long press | ✔ | ✔ |
| creative short press sparse | ✔ | ✔ |
| creative short press close | ✔ | ✔ |
| survival long press | ✔ | ✔ |
| survival spam | ✔ | ✔ |


#### block transition

|  | 1e-03 | 1e-06 |
|---|---|---|
| sneak small step down | ✔ | ✔ |
| sneak big step down | ✔ | ✔ |
| step up crouching under block | ✔ | ✔ |
| back and forth soul sand | ❌ | ❌ |


#### collisions

|  | 1e-03 | 1e-06 |
|---|---|---|
| south | ✔ | ✔ |
| north | ✔ | ✔ |
| east | ✔ | ✔ |
| west | ✔ | ✔ |
| south facing east | ✔ | ✔ |
| north facing east | ✔ | ✔ |
| east facing east | ✔ | ✔ |
| west facing east | ✔ | ✔ |

</details>

















## 1.17.1
Last run on 15-04-2025 16:43, commit [ab4c384e41bbbb9ed1be2487ceb5f56762ee96cd](https://github.com/adepierre/Botcraft/tree/ab4c384e41bbbb9ed1be2487ceb5f56762ee96cd)


<details>
<summary>Test results</summary>


#### fall on

|  | 1e-03 | 1e-06 |
|---|---|---|
| concrete | ✔ | ✔ |
| wall | ✔ | ✔ |
| soul_sand | ✔ | ✔ |
| slime | ❌ | ❌ |
| cobweb | ✔ | ✔ |
| cauldron | ✔ | ✔ |
| hopper | ✔ | ✔ |


#### walk on concrete

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ❌ | ❌ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward right | ✔ | ✔ |
| forward left | ✔ | ✔ |
| backward left | ✔ | ✔ |
| backward right | ✔ | ✔ |


#### walk on concrete#sprint

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on concrete#sneak

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward left | ✔ | ✔ |


#### walk on concrete#jump

|  | 1e-03 | 1e-06 |
|---|---|---|
| on the spot | ✔ | ✔ |
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on ice

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on soul sand

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward soul speed III | ❌ | ❌ |


#### jump bump

|  | 1e-03 | 1e-06 |
|---|---|---|
| creative long press | ✔ | ✔ |
| creative short press sparse | ✔ | ✔ |
| creative short press close | ✔ | ✔ |
| survival long press | ✔ | ✔ |
| survival spam | ✔ | ✔ |


#### block transition

|  | 1e-03 | 1e-06 |
|---|---|---|
| sneak small step down | ✔ | ✔ |
| sneak big step down | ✔ | ✔ |
| step up crouching under block | ✔ | ✔ |
| back and forth soul sand | ❌ | ❌ |


#### collisions

|  | 1e-03 | 1e-06 |
|---|---|---|
| south | ✔ | ✔ |
| north | ✔ | ✔ |
| east | ✔ | ✔ |
| west | ✔ | ✔ |
| south facing east | ✔ | ✔ |
| north facing east | ✔ | ✔ |
| east facing east | ✔ | ✔ |
| west facing east | ✔ | ✔ |

</details>



































## 1.12.2
Last run on 18-10-2025 02:53, commit [669ae0eabbc5cab25872538dab775403b06ed590](https://github.com/adepierre/Botcraft/tree/669ae0eabbc5cab25872538dab775403b06ed590)


<details>
<summary>Test results</summary>


#### fall on

|  | 1e-03 | 1e-06 |
|---|---|---|
| concrete | ✔ | ✔ |
| wall | ✔ | ✔ |
| soul_sand | ❌ | ❌ |
| slime | ❌ | ❌ |
| cobweb | ✔ | ✔ |
| cauldron | ❌ | ❌ |
| hopper | ❌ | ❌ |


#### walk on concrete

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |
| forward right | ✔ | ✔ |
| forward left | ✔ | ✔ |
| backward left | ✔ | ✔ |
| backward right | ✔ | ✔ |


#### walk on concrete#sprint

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on concrete#sneak

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ❌ | ❌ |
| backward | ❌ | ❌ |
| right | ❌ | ❌ |
| left | ❌ | ❌ |
| forward left | ❌ | ❌ |


#### walk on concrete#jump

|  | 1e-03 | 1e-06 |
|---|---|---|
| on the spot | ✔ | ✔ |
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on ice

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ✔ | ✔ |
| backward | ✔ | ✔ |
| right | ✔ | ✔ |
| left | ✔ | ✔ |


#### walk on soul sand

|  | 1e-03 | 1e-06 |
|---|---|---|
| forward | ❌ | ❌ |
| backward | ❌ | ❌ |
| right | ❌ | ❌ |
| left | ❌ | ❌ |


#### jump bump

|  | 1e-03 | 1e-06 |
|---|---|---|
| creative long press | ✔ | ✔ |
| creative short press sparse | ✔ | ✔ |
| creative short press close | ❌ | ❌ |
| survival long press | ✔ | ✔ |
| survival spam | ✔ | ✔ |


#### block transition

|  | 1e-03 | 1e-06 |
|---|---|---|
| sneak small step down | ❌ | ❌ |
| sneak big step down | ❌ | ❌ |
| step up crouching under block | ✔ | ✔ |
| back and forth soul sand | ✔ | ✔ |


#### collisions

|  | 1e-03 | 1e-06 |
|---|---|---|
| south | ✔ | ✔ |
| north | ✔ | ✔ |
| east | ✔ | ✔ |
| west | ✔ | ✔ |
| south facing east | ✔ | ✔ |
| north facing east | ✔ | ✔ |
| east facing east | ✔ | ✔ |
| west facing east | ✔ | ✔ |

</details>












