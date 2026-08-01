# Physics comparison with vanilla

This page links to the reports of the automated physics tests for all supported versions that have been tested. It is automatically updated every time a new build is created in the github actions.

It works by comparing the trajectories of a vanilla client and a botcraft client in a given configuration with the same player inputs (keyboard and mouse). A checkmark means that for all the ticks the difference between the position of the botcraft bot and the vanilla client was below 1e-6. A cross means the position was too far away from the vanilla one, with a detailed report of all the ticks in the trajectory and the corresponding positions. For more informations on the automated physics tests, you can check the physics [wiki page](https://github.com/adepierre/Botcraft/wiki/Physics).

(if you are viewing this page from the doxygen documentation, it may not be up-to-date or broken, please refer to the [wiki page](https://github.com/adepierre/Botcraft/wiki/Physics-comparison-with-vanilla) for the latest version)

<!--- END OF HEADER --->

## 26.2
Last run on 22-06-2026 00:22, commit [3eafaf57a57660f8699943abf41d3c7bb08ecabf](https://github.com/adepierre/Botcraft/tree/3eafaf57a57660f8699943abf41d3c7bb08ecabf)


<details>
<summary>Test results</summary>


#### walk on ice

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### fall on

| Test | Result |
|---|---|
| concrete | ✔ |
| wall | ✔ |
| soul_sand | ✔ |
| slime | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.2</td><td>7.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.298</td><td>7.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.35151</td><td>7.35151</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>7.38072</td><td>7.38072</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>7.39667</td><td>7.39667</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>7.41119</td><td>7.41119</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>7.4244</td><td>7.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>7.43642</td><td>7.43642</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>7.44736</td><td>7.44736</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.45731</td><td>7.45731</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.48104</td><td>${\color{red}1.42821}$</td><td>7.46637</td><td>7.46637</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.87405</td><td>${\color{red}1.76945}$</td><td>7.47297</td><td>${\color{red}7.47132}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.1808</td><td>${\color{red}2.02547}$</td><td>7.47897</td><td>${\color{red}7.47582}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.40302</td><td>${\color{red}2.19797}$</td><td>7.48443</td><td>${\color{red}7.47992}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.5424</td><td>${\color{red}2.28862}$</td><td>7.4894</td><td>${\color{red}7.48364}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.60059</td><td>${\color{red}2.29906}$</td><td>7.49392</td><td>${\color{red}7.48703}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.57921</td><td>${\color{red}2.23089}$</td><td>7.49804</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.47986</td><td>${\color{red}2.08568}$</td><td>7.50178</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.3041</td><td>${\color{red}1.86497}$</td><td>7.50519</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.05345</td><td>${\color{red}1.57028}$</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.72942</td><td>${\color{red}1.20309}$</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.33347</td><td>${\color{red}1}$</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.42742</td><td>${\color{red}1}$</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.76789</td><td>${\color{red}1}$</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.02315</td><td>${\color{red}1}$</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr></tbody></table></details> |
| cobweb | ✔ |
| cauldron | ✔ |
| hopper | ✔ |


#### block transition

| Test | Result |
|---|---|
| sneak small step down | ✔ |
| sneak big step down | ✔ |
| step up crouching under block | ✔ |
| back and forth soul sand | ✔ |


#### walk on concrete#sneak

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward left | ✔ |
| forward swift sneak III | ✔ |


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


#### walk on soul sand

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward soul speed III | ✔ |


#### elytra

| Test | Result |
|---|---|
| gliding looking straight | ✔ |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.980631</td><td>0.980631</td><td>0.518411</td><td>0.518411</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.791114</td><td>0.791114</td><td>0.539905</td><td>0.539905</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.57003</td><td>0.57003</td><td>0.571313</td><td>0.571313</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.320437</td><td>0.320437</td><td>0.613692</td><td>0.613692</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.0452747</td><td>0.0452747</td><td>0.667926</td><td>0.667926</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.734737</td><td>0.734737</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.801424</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.86811</td><td>${\color{red}0.838027}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.904521</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.937655</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.955746</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.980135</td><td>0.980135</td><td>0.518552</td><td>0.518552</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.789019</td><td>0.789019</td><td>0.54053</td><td>0.54053</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.56454</td><td>0.56454</td><td>0.573031</td><td>0.573031</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.309001</td><td>0.309001</td><td>0.617434</td><td>0.617434</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.0245432</td><td>0.0245432</td><td>0.675006</td><td>0.675006</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.746902</td><td>0.746902</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.820306</td><td>${\color{red}0.818797}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.89371</td><td>${\color{red}0.858052}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.933789</td><td>${\color{red}0.893774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.970261</td><td>${\color{red}0.913279}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.990174</td><td>${\color{red}0.923928}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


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


#### walk on concrete#sprint

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |

</details>


## 26.1.2
Last run on 06-06-2026 19:23, commit [812f70023cbc238e1dae205b1a65085c668a7871](https://github.com/adepierre/Botcraft/tree/812f70023cbc238e1dae205b1a65085c668a7871)


<details>
<summary>Test results</summary>


#### jump bump

| Test | Result |
|---|---|
| creative long press | ✔ |
| creative short press sparse | ✔ |
| creative short press close | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>1.2</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>1.1216</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.0716}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.11456}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.14034}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.1558}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.16508}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17065}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.17399}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr></tbody></table></details> |
| survival long press | ✔ |
| survival spam | ✔ |


#### walk on concrete#sneak

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward left | ✔ |
| forward swift sneak III | ✔ |


#### walk on concrete#jump

| Test | Result |
|---|---|
| on the spot | ✔ |
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


#### block transition

| Test | Result |
|---|---|
| sneak small step down | ✔ |
| sneak big step down | ✔ |
| step up crouching under block | ✔ |
| back and forth soul sand | ✔ |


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


#### walk on soul sand

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward soul speed III | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.598</td><td>${\color{red}2.65827}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.66688</td><td>${\color{red}2.79217}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.75198</td><td>${\color{red}2.91275}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.84592</td><td>${\color{red}3.02608}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.94469</td><td>${\color{red}3.13543}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.99862</td><td>${\color{red}3.19514}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.02807</td><td>${\color{red}3.22774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.04414</td><td>${\color{red}3.24554}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.05292</td><td>${\color{red}3.25526}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


#### elytra

| Test | Result |
|---|---|
| gliding looking straight | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.24919}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>${\color{red}1.2522}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.967045</td><td>${\color{red}1.16802}$</td><td>0.515613</td><td>${\color{red}0.508504}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.813088</td><td>${\color{red}1.07613}$</td><td>0.546623</td><td>${\color{red}0.526206}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.659658</td><td>${\color{red}0.977448}$</td><td>0.592822</td><td>${\color{red}0.5537}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.506693</td><td>${\color{red}0.872767}$</td><td>0.654012</td><td>${\color{red}0.591493}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.354137</td><td>${\color{red}0.762799}$</td><td>0.730002</td><td>${\color{red}0.640018}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.201943</td><td>${\color{red}0.648167}$</td><td>0.820606</td><td>${\color{red}0.699638}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.0500678</td><td>${\color{red}0.529422}$</td><td>0.925646</td><td>${\color{red}0.770657}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.407048}$</td><td>1.04495</td><td>${\color{red}0.853329}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.281475}$</td><td>1.16425</td><td>${\color{red}0.947859}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.153079}$</td><td>1.22939</td><td>${\color{red}1.05441}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.0221942}$</td><td>1.28867</td><td>${\color{red}1.17313}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.32104</td><td>${\color{red}1.30409}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.33871</td><td>${\color{red}1.43506}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.34836</td><td>${\color{red}1.50657}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.35363</td><td>${\color{red}1.57165}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.24919}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>${\color{red}1.2522}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.930529</td><td>${\color{red}1.13541}$</td><td>0.509143</td><td>${\color{red}0.505589}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.706903</td><td>${\color{red}0.980631}$</td><td>0.528704</td><td>${\color{red}0.518411}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.453892</td><td>${\color{red}0.791114}$</td><td>0.559766</td><td>${\color{red}0.539905}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.174544</td><td>${\color{red}0.57003}$</td><td>0.603235</td><td>${\color{red}0.571313}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.320437}$</td><td>0.659845</td><td>${\color{red}0.613692}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.0452747}$</td><td>0.71669</td><td>${\color{red}0.667926}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.773535</td><td>${\color{red}0.734737}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.804573</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.832817</td><td>${\color{red}0.838027}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.848238</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.856658</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.861256</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.24919}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>${\color{red}1.2522}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.930529</td><td>${\color{red}1.13541}$</td><td>0.509143</td><td>${\color{red}0.505589}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.706092</td><td>${\color{red}0.980135}$</td><td>0.528934</td><td>${\color{red}0.518552}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.450591</td><td>${\color{red}0.789019}$</td><td>0.560754</td><td>${\color{red}0.54053}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.16617</td><td>${\color{red}0.56454}$</td><td>0.605866</td><td>${\color{red}0.573031}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.309001}$</td><td>0.665424</td><td>${\color{red}0.617434}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.0245432}$</td><td>0.726615</td><td>${\color{red}0.675006}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.787806</td><td>${\color{red}0.746902}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.821216</td><td>${\color{red}0.818797}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.851619</td><td>${\color{red}0.858052}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.86822</td><td>${\color{red}0.893774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.877283</td><td>${\color{red}0.913279}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.882232</td><td>${\color{red}0.923928}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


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


#### walk on ice

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |

</details>



## 26.1.1
Last run on 04-04-2026 20:05, commit [efba8c766a0e82896eb53d869b27efd29e54140f](https://github.com/adepierre/Botcraft/tree/efba8c766a0e82896eb53d869b27efd29e54140f)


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








## 1.21.11
Last run on 29-06-2026 13:09, commit [3eafaf57a57660f8699943abf41d3c7bb08ecabf](https://github.com/adepierre/Botcraft/tree/3eafaf57a57660f8699943abf41d3c7bb08ecabf)


<details>
<summary>Test results</summary>


#### walk on ice

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |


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


#### block transition

| Test | Result |
|---|---|
| sneak small step down | ✔ |
| sneak big step down | ✔ |
| step up crouching under block | ✔ |
| back and forth soul sand | ✔ |


#### walk on concrete#sneak

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward left | ✔ |
| forward swift sneak III | ✔ |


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


#### walk on soul sand

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |
| forward soul speed III | ✔ |


#### elytra

| Test | Result |
|---|---|
| gliding looking straight | ✔ |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.980631</td><td>0.980631</td><td>0.518411</td><td>0.518411</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.791114</td><td>0.791114</td><td>0.539905</td><td>0.539905</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.57003</td><td>0.57003</td><td>0.571313</td><td>0.571313</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.320437</td><td>0.320437</td><td>0.613692</td><td>0.613692</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.0452747</td><td>0.0452747</td><td>0.667926</td><td>0.667926</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.734737</td><td>0.734737</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.801424</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.86811</td><td>${\color{red}0.838027}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.904521</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.937655</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.955746</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.24919</td><td>1.24919</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2522</td><td>1.2522</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.13541</td><td>1.13541</td><td>0.505589</td><td>0.505589</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.980135</td><td>0.980135</td><td>0.518552</td><td>0.518552</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.789019</td><td>0.789019</td><td>0.54053</td><td>0.54053</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.56454</td><td>0.56454</td><td>0.573031</td><td>0.573031</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.309001</td><td>0.309001</td><td>0.617434</td><td>0.617434</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.0245432</td><td>0.0245432</td><td>0.675006</td><td>0.675006</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.746902</td><td>0.746902</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.820306</td><td>${\color{red}0.818797}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.89371</td><td>${\color{red}0.858052}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.933789</td><td>${\color{red}0.893774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.970261</td><td>${\color{red}0.913279}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.990174</td><td>${\color{red}0.923928}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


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


#### walk on concrete#sprint

| Test | Result |
|---|---|
| forward | ✔ |
| backward | ✔ |
| right | ✔ |
| left | ✔ |

</details>

## 1.21.10
Last run on 07-03-2026 05:30, commit [9a646888b1bc3a576746534c0c1bad58bddf7400](https://github.com/adepierre/Botcraft/tree/9a646888b1bc3a576746534c0c1bad58bddf7400)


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
| gliding looking straight | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.24919}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>${\color{red}1.2522}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.967045</td><td>${\color{red}1.16802}$</td><td>0.515613</td><td>${\color{red}0.508504}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.813088</td><td>${\color{red}1.07613}$</td><td>0.546623</td><td>${\color{red}0.526206}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.659658</td><td>${\color{red}0.977448}$</td><td>0.592822</td><td>${\color{red}0.5537}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.506693</td><td>${\color{red}0.872767}$</td><td>0.654012</td><td>${\color{red}0.591493}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.354137</td><td>${\color{red}0.762799}$</td><td>0.730002</td><td>${\color{red}0.640018}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.201943</td><td>${\color{red}0.648167}$</td><td>0.820606</td><td>${\color{red}0.699638}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.0500678</td><td>${\color{red}0.529422}$</td><td>0.925646</td><td>${\color{red}0.770657}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.407048}$</td><td>1.04495</td><td>${\color{red}0.853329}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.281475}$</td><td>1.16425</td><td>${\color{red}0.947859}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.153079}$</td><td>1.22939</td><td>${\color{red}1.05441}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.0221942}$</td><td>1.28867</td><td>${\color{red}1.17313}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.32104</td><td>${\color{red}1.30409}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.33871</td><td>${\color{red}1.43506}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.34836</td><td>${\color{red}1.50657}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>1.35363</td><td>${\color{red}1.57165}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.24919}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>${\color{red}1.2522}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.930529</td><td>${\color{red}1.13541}$</td><td>0.509143</td><td>${\color{red}0.505589}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.706903</td><td>${\color{red}0.980631}$</td><td>0.528704</td><td>${\color{red}0.518411}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.453892</td><td>${\color{red}0.791114}$</td><td>0.559766</td><td>${\color{red}0.539905}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.174544</td><td>${\color{red}0.57003}$</td><td>0.603235</td><td>${\color{red}0.571313}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.320437}$</td><td>0.659845</td><td>${\color{red}0.613692}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.0452747}$</td><td>0.71669</td><td>${\color{red}0.667926}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.773535</td><td>${\color{red}0.734737}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.804573</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.832817</td><td>${\color{red}0.838027}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.848238</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.856658</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.861256</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.24919}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>${\color{red}1.2522}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.930529</td><td>${\color{red}1.13541}$</td><td>0.509143</td><td>${\color{red}0.505589}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.706092</td><td>${\color{red}0.980135}$</td><td>0.528934</td><td>${\color{red}0.518552}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.450591</td><td>${\color{red}0.789019}$</td><td>0.560754</td><td>${\color{red}0.54053}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.16617</td><td>${\color{red}0.56454}$</td><td>0.605866</td><td>${\color{red}0.573031}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.309001}$</td><td>0.665424</td><td>${\color{red}0.617434}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.0245432}$</td><td>0.726615</td><td>${\color{red}0.675006}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.787806</td><td>${\color{red}0.746902}$</td><td>0</td><td>${\color{red}1}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.821216</td><td>${\color{red}0.818797}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.851619</td><td>${\color{red}0.858052}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.86822</td><td>${\color{red}0.893774}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.877283</td><td>${\color{red}0.913279}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.882232</td><td>${\color{red}0.923928}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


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
Last run on 23-02-2026 03:55, commit [eaddff6fec522fbab1b6d0f8dda665d1b38c00b0](https://github.com/adepierre/Botcraft/tree/eaddff6fec522fbab1b6d0f8dda665d1b38c00b0)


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
Last run on 14-03-2026 17:44, commit [a0a5f5835b46ee62ff19c053053df6a3367c2bf2](https://github.com/adepierre/Botcraft/tree/a0a5f5835b46ee62ff19c053053df6a3367c2bf2)


<details>
<summary>Test results</summary>


#### block transition

| Test | Result |
|---|---|
| sneak small step down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.5294</td><td>${\color{red}1.598}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.57485</td><td>${\color{red}1.68091}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.62907</td><td>${\color{red}1.75558}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.68807</td><td>${\color{red}1.82574}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.74969</td><td>${\color{red}1.89346}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.81273</td><td>${\color{red}1.95983}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.87655</td><td>${\color{red}2.02547}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.9408</td><td>${\color{red}2.0907}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>2.00527</td><td>${\color{red}2.15572}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>2.06988</td><td>${\color{red}2.22063}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>2.13455</td><td>${\color{red}2.28546}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>2.19927</td><td>${\color{red}2.35026}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>${\color{red}0.9216}$</td><td>2.2346</td><td>${\color{red}2.38564}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>${\color{red}0.766368}$</td><td>2.25389</td><td>${\color{red}2.40496}$</td><td>1</td><td>${\color{red}0}$</td></tr></tbody></table></details> |
| sneak big step down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>90</td><td>0</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>1.4706</td><td>${\color{red}1.402}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>1.42515</td><td>${\color{red}1.31909}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>1.37093</td><td>${\color{red}1.24442}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>1.31193</td><td>${\color{red}1.17426}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>1.25031</td><td>${\color{red}1.10654}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>1.18727</td><td>${\color{red}1.04017}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>1.12345</td><td>${\color{red}0.974534}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>1.0592</td><td>${\color{red}0.909296}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>0.994725</td><td>${\color{red}0.844275}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>0.93012</td><td>${\color{red}0.779374}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>0.865445</td><td>${\color{red}0.714538}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>0.800733</td><td>${\color{red}0.714538}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>0.736</td><td>${\color{red}0.714538}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>90</td><td>0</td><td>0.700656</td><td>${\color{red}0.714538}$</td><td>1</td><td>1</td><td>1.5</td><td>1.5</td><td>1</td><td>1</td></tr></tbody></table></details> |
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
| gliding looking straight | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.24919}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>${\color{red}1.2522}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.966368</td><td>${\color{red}1.16802}$</td><td>0.5</td><td>${\color{red}0.508504}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.735841</td><td>${\color{red}1.07613}$</td><td>0.5</td><td>${\color{red}0.526206}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.449793</td><td>${\color{red}0.977448}$</td><td>0.528897</td><td>${\color{red}0.5537}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.179859</td><td>${\color{red}0.872767}$</td><td>0.584773</td><td>${\color{red}0.591493}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.762799}$</td><td>0.64065</td><td>${\color{red}0.640018}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.648167}$</td><td>0.691497</td><td>${\color{red}0.699638}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.529422}$</td><td>0.71926</td><td>${\color{red}0.770657}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.407048}$</td><td>0.734419</td><td>${\color{red}0.853329}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.281475}$</td><td>0.742695</td><td>${\color{red}0.947859}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.153079}$</td><td>0.747214</td><td>${\color{red}1.05441}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.0221942}$</td><td>0.747214</td><td>${\color{red}1.17313}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.747214</td><td>${\color{red}1.30409}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.747214</td><td>${\color{red}1.43506}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.747214</td><td>${\color{red}1.50657}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.747214</td><td>${\color{red}1.57165}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking up | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.24919}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>${\color{red}1.2522}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.966368</td><td>${\color{red}1.13541}$</td><td>0.5</td><td>${\color{red}0.505589}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.735841</td><td>${\color{red}0.980631}$</td><td>0.5</td><td>${\color{red}0.518411}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.405972</td><td>${\color{red}0.791114}$</td><td>0.515785</td><td>${\color{red}0.539905}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0.0537138</td><td>${\color{red}0.57003}$</td><td>0.547937</td><td>${\color{red}0.571313}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.320437}$</td><td>0.580089</td><td>${\color{red}0.613692}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.0452747}$</td><td>0.609348</td><td>${\color{red}0.667926}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.625323</td><td>${\color{red}0.734737}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.634046</td><td>${\color{red}0.801548}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.638808</td><td>${\color{red}0.838027}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.638808</td><td>${\color{red}0.871222}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.638808</td><td>${\color{red}0.889347}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.638808</td><td>${\color{red}0.899243}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| gliding looking down | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.42</td><td>0.42</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.7532</td><td>0.7532</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.00134</td><td>1.00134</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.16611</td><td>1.16611</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.2</td><td>${\color{red}1.24919}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>1.1216</td><td>${\color{red}1.2522}$</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.966368</td><td>${\color{red}1.13541}$</td><td>0.5</td><td>${\color{red}0.505589}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.735841</td><td>${\color{red}0.980135}$</td><td>0.5</td><td>${\color{red}0.518552}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.405972</td><td>${\color{red}0.789019}$</td><td>0.515785</td><td>${\color{red}0.54053}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0.0523137</td><td>${\color{red}0.56454}$</td><td>0.548335</td><td>${\color{red}0.573031}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.309001}$</td><td>0.580885</td><td>${\color{red}0.617434}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>${\color{red}0.0245432}$</td><td>0.610506</td><td>${\color{red}0.675006}$</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.626679</td><td>${\color{red}0.732577}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.635509</td><td>${\color{red}0.784967}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.64033</td><td>${\color{red}0.813572}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.64033</td><td>${\color{red}0.82919}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.64033</td><td>${\color{red}0.837718}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td><td>0.5</td><td>0.5</td><td>0</td><td>0</td><td>0.64033</td><td>${\color{red}0.842374}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


#### fall on

| Test | Result |
|---|---|
| concrete | ✔ |
| wall | ✔ |
| soul_sand | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>5.2</td><td>5.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>5.298</td><td>5.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>5.35151</td><td>5.35151</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>5.38072</td><td>5.38072</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>5.39667</td><td>5.39667</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>5.41119</td><td>5.41119</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>5.4244</td><td>5.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>5.43642</td><td>5.43642</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>5.44736</td><td>5.44736</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.890447</td><td>0.890447</td><td>5.45731</td><td>${\color{red}5.45134}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.875</td><td>0.875</td><td>5.46094</td><td>${\color{red}5.45134}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.875</td><td>0.875</td><td>5.46094</td><td>${\color{red}5.45134}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| slime | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.2</td><td>7.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.298</td><td>7.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>7.35151</td><td>7.35151</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>7.38072</td><td>7.38072</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>7.39667</td><td>7.39667</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>7.41119</td><td>7.41119</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>7.4244</td><td>7.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>7.43642</td><td>7.43642</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>7.44736</td><td>7.44736</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.45731</td><td>7.45731</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.42821</td><td>1.42821</td><td>7.46637</td><td>7.46637</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.76945</td><td>1.76945</td><td>7.47297</td><td>${\color{red}7.47132}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.02547</td><td>2.02547</td><td>7.47897</td><td>${\color{red}7.47582}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.19797</td><td>2.19797</td><td>7.48443</td><td>${\color{red}7.47992}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.28862</td><td>2.28862</td><td>7.4894</td><td>${\color{red}7.48364}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.29906</td><td>2.29906</td><td>7.49392</td><td>${\color{red}7.48703}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23089</td><td>2.23089</td><td>7.49804</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.08568</td><td>2.08568</td><td>7.50178</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.86497</td><td>1.86497</td><td>7.50519</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.57028</td><td>1.57028</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.20309</td><td>1.20309</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1</td><td>1</td><td>7.50829</td><td>${\color{red}7.49012}$</td><td>0</td><td>0</td></tr></tbody></table></details> |
| cobweb | ✔ |
| cauldron | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>11.2</td><td>11.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>11.298</td><td>11.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>11.3515</td><td>11.3515</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>11.3807</td><td>11.3807</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>11.3967</td><td>11.3967</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>11.4112</td><td>11.4112</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>11.4244</td><td>11.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>11.4364</td><td>11.4364</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>11.4474</td><td>11.4474</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.890447</td><td>0.890447</td><td>11.4573</td><td>11.4573</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.3125</td><td>${\color{red}0.305438}$</td><td>11.4664</td><td>11.4664</td><td>1</td><td>${\color{red}0}$</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.3125</td><td>${\color{red}0.25}$</td><td>11.4746</td><td>11.4746</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.3125</td><td>${\color{red}0.25}$</td><td>11.4791</td><td>${\color{red}11.4821}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.3125</td><td>${\color{red}0.25}$</td><td>11.4791</td><td>${\color{red}11.4862}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.3125</td><td>${\color{red}0.25}$</td><td>11.4791</td><td>${\color{red}11.4862}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| hopper | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>13.2</td><td>13.2</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>13.298</td><td>13.298</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>3</td><td>3</td><td>13.3515</td><td>13.3515</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.9216</td><td>2.9216</td><td>13.3807</td><td>13.3807</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.76637</td><td>2.76637</td><td>13.3967</td><td>13.3967</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.53584</td><td>2.53584</td><td>13.4112</td><td>13.4112</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>2.23152</td><td>2.23152</td><td>13.4244</td><td>13.4244</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.85489</td><td>1.85489</td><td>13.4364</td><td>13.4364</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>1.4074</td><td>1.4074</td><td>13.4474</td><td>13.4474</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.890447</td><td>0.890447</td><td>13.4573</td><td>13.4573</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.625</td><td>${\color{red}0.6875}$</td><td>13.4664</td><td>13.4664</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.625</td><td>${\color{red}0.6875}$</td><td>13.4746</td><td>13.4746</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.625</td><td>${\color{red}0.6875}$</td><td>13.4791</td><td>13.4791</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0.625</td><td>${\color{red}0.6875}$</td><td>13.4791</td><td>13.4791</td><td>1</td><td>1</td></tr></tbody></table></details> |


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
| forward | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.5294</td><td>${\color{red}2.598}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.57485</td><td>${\color{red}2.68091}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.62907</td><td>${\color{red}2.75558}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.68807</td><td>${\color{red}2.82574}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.74969</td><td>${\color{red}2.89346}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.78333</td><td>${\color{red}2.93043}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.8017</td><td>${\color{red}2.95061}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.81173</td><td>${\color{red}2.96163}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.8172</td><td>${\color{red}2.96765}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| backward | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.4706</td><td>${\color{red}2.402}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.42515</td><td>${\color{red}2.31909}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.37093</td><td>${\color{red}2.24442}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.31193</td><td>${\color{red}2.17426}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.25031</td><td>${\color{red}2.10654}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.21667</td><td>${\color{red}2.06957}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.1983</td><td>${\color{red}2.04939}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.18827</td><td>${\color{red}2.03837}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.1828</td><td>${\color{red}2.03235}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| right | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.4706</td><td>${\color{red}2.402}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.42515</td><td>${\color{red}2.31909}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.37093</td><td>${\color{red}2.24442}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.31193</td><td>${\color{red}2.17426}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.25031</td><td>${\color{red}2.10654}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.21667</td><td>${\color{red}2.06957}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.1983</td><td>${\color{red}2.04939}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.18827</td><td>${\color{red}2.03837}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.1828</td><td>${\color{red}2.03235}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr></tbody></table></details> |
| left | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5294</td><td>${\color{red}2.598}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.57485</td><td>${\color{red}2.68091}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.62907</td><td>${\color{red}2.75558}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.68807</td><td>${\color{red}2.82574}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.74969</td><td>${\color{red}2.89346}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.78333</td><td>${\color{red}2.93043}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.8017</td><td>${\color{red}2.95061}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.81173</td><td>${\color{red}2.96163}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.8172</td><td>${\color{red}2.96765}$</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr></tbody></table></details> |
| forward left | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.5294</td><td>${\color{red}2.57071}$</td><td>1</td><td>1</td><td>2.5294</td><td>${\color{red}2.57071}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.57485</td><td>${\color{red}2.63872}$</td><td>1</td><td>1</td><td>2.57485</td><td>${\color{red}2.63872}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.62907</td><td>${\color{red}2.70525}$</td><td>1</td><td>1</td><td>2.62907</td><td>${\color{red}2.70525}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.68807</td><td>${\color{red}2.77098}$</td><td>1</td><td>1</td><td>2.68807</td><td>${\color{red}2.77098}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.74969</td><td>${\color{red}2.83626}$</td><td>1</td><td>1</td><td>2.74969</td><td>${\color{red}2.83626}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.78333</td><td>${\color{red}2.87191}$</td><td>1</td><td>1</td><td>2.78333</td><td>${\color{red}2.87191}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>2.8017</td><td>${\color{red}2.89137}$</td><td>1</td><td>1</td><td>2.8017</td><td>${\color{red}2.89137}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.81173</td><td>${\color{red}2.902}$</td><td>1</td><td>1</td><td>2.81173</td><td>${\color{red}2.902}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.8172</td><td>${\color{red}2.9078}$</td><td>1</td><td>1</td><td>2.8172</td><td>${\color{red}2.9078}$</td><td>1</td><td>1</td></tr></tbody></table></details> |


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
| forward | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.598</td><td>2.598</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.7174</td><td>2.7174</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.82583</td><td>${\color{red}2.84148}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.93331</td><td>${\color{red}2.96658}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.0407</td><td>${\color{red}3.0919}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.14808</td><td>${\color{red}3.21727}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.25546</td><td>${\color{red}3.34265}$</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.36284</td><td>${\color{red}3.46804}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.38629</td><td>${\color{red}3.49542}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.39141</td><td>${\color{red}3.5014}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>3.39141</td><td>${\color{red}3.5014}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| backward | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.402</td><td>2.402</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.2826</td><td>2.2826</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.17417</td><td>${\color{red}2.15852}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.06669</td><td>${\color{red}2.03342}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>1.9593</td><td>${\color{red}1.9081}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>1.85192</td><td>${\color{red}1.78273}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>1.74454</td><td>${\color{red}1.65735}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>1.63716</td><td>${\color{red}1.53196}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>1.61371</td><td>${\color{red}1.50458}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>1.60859</td><td>${\color{red}1.4986}$</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>1.60859</td><td>${\color{red}1.4986}$</td><td>1</td><td>1</td></tr></tbody></table></details> |
| right | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.402</td><td>2.402</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.2826</td><td>2.2826</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.17417</td><td>${\color{red}2.15852}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.06669</td><td>${\color{red}2.03342}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1.9593</td><td>${\color{red}1.9081}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1.85192</td><td>${\color{red}1.78273}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1.74454</td><td>${\color{red}1.65735}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1.63716</td><td>${\color{red}1.53196}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1.61371</td><td>${\color{red}1.50458}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1.60859</td><td>${\color{red}1.4986}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1.60859</td><td>${\color{red}1.4986}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr></tbody></table></details> |
| left | <details><summary>❌</summary><table><thead><tr><th colspan="9">Inputs</th><th colspan="2">X</th><th colspan="2">Y</th><th colspan="2">Z</th><th colspan="2">On Ground</th></tr><tr><th>↑</th><th>←</th><th>↓</th><th>→</th><th>Jump</th><th>Sneak</th><th>Sprint</th><th>Yaw</th><th>Pitch</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th><th>V</th><th>B</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.5</td><td>2.5</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.598</td><td>2.598</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.7174</td><td>2.7174</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.82583</td><td>${\color{red}2.84148}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2.93331</td><td>${\color{red}2.96658}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3.0407</td><td>${\color{red}3.0919}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3.14808</td><td>${\color{red}3.21727}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3.25546</td><td>${\color{red}3.34265}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3.36284</td><td>${\color{red}3.46804}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3.38629</td><td>${\color{red}3.49542}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3.39141</td><td>${\color{red}3.5014}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3.39141</td><td>${\color{red}3.5014}$</td><td>0.875</td><td>0.875</td><td>2.5</td><td>2.5</td><td>1</td><td>1</td></tr></tbody></table></details> |

</details>









