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

In this project, we divide simulated power traces into two categories: [normal power traces](https://github.com/singularity6033/my_lascar/blob/master/configs/simulation_configs.py) and [fix-random power traces](https://github.com/singularity6033/my_lascar/blob/master/configs/simulation_configs.py), where the previous one is used in SCA attacks (CPA, DPA, MI...) while the latter one is used in SCA evaluations (T-Test, Chi2-Test, CMI...). Most parameters of these two classes are the same, except for the plaintexts, which are randomly generated from a uniform distribution in normal power traces but manually given in fix-random power traces. Moreover, there is no switching noise power component and the attack time sample point in the fix-random power trace. In the normal power trace, the attack time sample point is replaced with 3 artificial time sample points: one real attack time sample point and two reference attack time sample points right behind. One reference point is almost the same as the real attack time sample point except for the amplitude while the other is except for the electronic noise term. Besides, all traces can be implemented with countermeasures (masking, shuffle, shift...).

<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/215259361-edd494e6-2140-4ce4-9aa1-c9b65c6e2a95.png" width="60%">
</div>

<be>

For simulated power traces (normal and fix-random), [configuration parameters](https://github.com/singularity6033/my_lascar/blob/master/configs/simulation_configs.py) can be set manually for one trial or viewed as unchanged values in multiple trials, they are listed below:
- **number_of_traces**: total number of traces
- **number_of_bytes**: total number of bytes for each time sample in one trace
- **fixed_set**: give a list of ciphertext for corresponding bytes (assuming each byte has the same ciphertext along the time axis) (only in fixed-random power traces)
- **number_of_time_samples**: total number of time sample points one trace has
- **attack_sample_point**: position (index) of time sample point we presumptively attack (only in normal power traces)
- **linear_coefficient_exp**: linear coefficients of power of the exploitable signal
- **linear_coefficient_switch**: linear coefficients of power of the switching noise (only in normal power traces)
- **idx_exploitable_bytes**: index of bytes represented for exploitable signal
- **idx_switching_noise_bytes**: index of bytes represented for switching noise (only in normal power traces)
- **noise_sigma_el**: mean of electronic noise
- **noise_sigma_el**: variance of electronic noise
- **constant**: the constant term used in the calculation of trace power
- **sp_curve**: this parameter is used to adjust the magnitude of the 3 artificial time samples (attack time sample and the other 2 behind)
- **bytes_curve**: this parameter is used to adjust linear coefficients of power of both exploitable signal and switching noise
- **leakage_model_name**: leakage model used in simulated power traces
- **masking + number_of_masking_bytes**: masking countermeasure
- **shuffle + shuffle_range**: shuffle countermeasure
- **shift + shift_range**: shift countermeasure

### Usage
In lascar, each trace has two components: leakage (power values, ndarray) and value (middle term along with the leakage, dictionary), for our simulated power traces, the ["value"](https://github.com/singularity6033/my_lascar/blob/master/Lib_SCA/lascar/container/simulation_container.py) contains 'plaintext', 'leakage_model_output', 'keys', 'power_components' (used to calculate SNR), 'mask', 'trace_idx' (used to partition fixed and random traces), etc.
#### Generation
We take normal power traces as an example.
```
from Lib_SCA.lascar import SimulatedPowerTraceContainer
from configs.simulation_configs import normal_simulated_traces

# create instance for simulated power traces (normal)
container = SimulatedPowerTraceContainer(config_params=normal_simulated_traces)

# then we can access the trace like a python list to get traces we want

# get 1st simulated traces
x1 = container[0]

# get 5th to 9th simulated traces
x2 = container[4:9]

# get all simulated traces
x3 = container[:]

# the instance and all returns are also python generator can be used in for loop

# print each trace info in x2
for tr in x2:
    print(tr)

# for single trace (x1), the return is a 'Trace' object, which has two main attributes: leakage and value
# we can obtain by
x1_leakage = x1.leakage  # ndarray
x1_value = x1.value  # dict
# get middle components...
x1_plain_text = x1_value['plaintext']
x1_lmo = x1_value['leakage_model_output']

# for multiple traces (x2, x3), the return is a 'TraceBatchContainer' object, which has two main attributes: leakages and values
# we can obtain by
x2_leakages = x2.leakages  # ndarray
x2_values = x2.values  # dict

# obtain customized traces (intercept along time axis)
# can pass a generator-like, or just desired time sample index list

# get traces for the first 5 time samples
container.leakage_section = range(5)
x4 = container[:].leakages

# get traces for 1st, 3rd, 5th time samples
container.leakage_section = [0, 2, 4]
x5 = container[:].leakages
```
#### Single Trail
##### Attack
##### Evaluation
#### Multiple Trails

