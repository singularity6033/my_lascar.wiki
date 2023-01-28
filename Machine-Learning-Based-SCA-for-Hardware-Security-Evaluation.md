## Simulated Traces Container
### Background
In simulated power traces, each time sample point of one power trace is modeled as a sum of four power components: exploitable power, switching noise power, electronic noise power, and constant power (shown below).

<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/213442203-2c793e88-5c4d-4d04-bdbd-98f7cd347273.png">
</div>

<br>

For the previous two power components (P_{exp} and P_{sw.noise}), the calculation starts from plaintexts, xor with secret keys, then processed by the sbox operation in AES (Advanced Encryption Standard) and outputted the power model (hamming weight, hamming distance, etc.). Noted that the aforementioned calculation is just for one byte, if there are multiple exploitable bytes or switching noise bytes, all of them should be calculated, summed together, and multiplied by an optional linear coefficient to form P_{exp} or P_{sw.noise}. For the electronic noise power, it is randomly generated from a pre-defined multi-Gaussian distribution. The constant power is trivial and usually set to zero in our case.

<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/215254199-571610b0-a355-4e35-b11f-763f0be52c81.png" width="60%">
</div>

<br>

In this project, we divide simulated power traces into two categories: [normal power traces](https://github.com/singularity6033/my_lascar/blob/master/configs/simulation_configs.py) and [fix-random power traces](https://github.com/singularity6033/my_lascar/blob/master/configs/simulation_configs.pyy), where the previous one is used in SCA attacks (CPA, DPA, MI...) while the latter one is used in SCA evaluations (T-Test, Chi2-Test, CMI...). Most parameters of these two classes are the same, except for the plaintexts, which are randomly generated from a uniform distribution in normal power traces but manually given in fix-random power traces. Moreover, there is no switching noise power component and the attack time sample point in the fix-random power trace. In the normal power trace, the attack time sample point is replaced with 3 artificial time sample points: one real attack time sample point and two reference attack time sample points right behind. One reference point is exactly the same as the real attack time sample point except for the amplitude while the other is also almost same except for the electronic noise component.

<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/215259361-edd494e6-2140-4ce4-9aa1-c9b65c6e2a95.png" width="60%">
</div>

<br>

