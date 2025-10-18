# Physics comparison with vanilla

This page contains the reports of the automated physics tests for all supported versions that have been tested. It is automatically updated every time a new build is created in the github actions.

It works by comparing the trajectories of a vanilla client and a botcraft client in a given configuration with the same player inputs (keyboard and mouse). A checkmark means that for all the ticks the difference between the position of the botcraft bot and the vanilla client was below the threshold. A cross means the position was too far away from the vanilla one. For more informations on the automated physics tests, you can check the physics [wiki page](https://github.com/adepierre/Botcraft/wiki).

(if you are viewing this page from the doxygen documentation, it may not be up-to-date, please refer to the [wiki page](https://github.com/adepierre/Botcraft/wiki/Physics-comparison-with-vanilla) for the latest version)
## 1.21.10
Last run on 12-10-2025 14:37, commit [b8fbcf3f3e37dc4ae4079444d58d940aaafa2748](https://github.com/adepierre/Botcraft/tree/b8fbcf3f3e37dc4ae4079444d58d940aaafa2748)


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



## 1.21.8
Last run on 04-09-2025 19:32, commit [100715fab248ded7750d3c153c0262f36e331c25](https://github.com/adepierre/Botcraft/tree/100715fab248ded7750d3c153c0262f36e331c25)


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
Last run on 26-09-2025 17:02, commit [100715fab248ded7750d3c153c0262f36e331c25](https://github.com/adepierre/Botcraft/tree/100715fab248ded7750d3c153c0262f36e331c25)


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

