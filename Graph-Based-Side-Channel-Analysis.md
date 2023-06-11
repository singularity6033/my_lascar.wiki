# Overview

In lascar, there are 3 main class groups: [containers](https://github.com/singularity6033/MLB_SCA/tree/master/Lib_SCA/lascar/container) (define the functionality for traces generation and storage), [engines](https://github.com/singularity6033/MLB_SCA/tree/master/Lib_SCA/lascar/engine) (define functionalities to process traces, such as attack methods, evaluation methods, etc.), and [outputs](https://github.com/singularity6033/MLB_SCA/tree/master/Lib_SCA/lascar/output) (define functionalities to manage results obtained from engines, saving as plots, XML files, txt files, etc.). [Session](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/session.py) in lascar is a combination-like class, it will get the batch of side channel traces from **containers**, distribute them to registered **engines**, and manage results by **outputs**.
<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/215396038-a92fb85e-8f8f-4f3f-b946-f6419411f0d5.png" width="50%">
</div>
<br>

# Dataset

## Simulated Data

In Side Channel Analysis (SCA), we collect power traces from cryptographic devices to analyze. In the context of a given attack scenario, the power consumption of a point of a power trace can be modeled as the sum of the exploitable power consumption $P_{exp}$, the switching noise $P_{sw.noise}$, the electronic noise $P_{el.noise}$, and the constant component $P_{const}$.

$$ P_{total} = P_{exp} + P_{sw.noise} + P_{el.noise} + P_{const}$$

For $P_{exp}$ and $P_{sw.noise}$, they start from plaintexts XOR with secret keys, then go through sbox operations in AES (Advanced Encryption Standard) and power models (hamming weight, hamming distance, etc.). Noted that the aforementioned procedure is only for one byte, if there are multiple exploitable bytes or switching noise bytes, all of them should be calculated, summed together, and multiplied by optional linear coefficients to construct $P_{exp}$ and $P_{sw.noise}$. For the electronic noise power, it is randomly generated from a pre-defined multi-Gaussian distribution. The constant power is trivial and usually set to zero in our case.

<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/215254199-571610b0-a355-4e35-b11f-763f0be52c81.png" width="60%">
</div>
<br>

In this project, we divide simulated power traces into two categories: normal power traces and fixed-random power traces, where the previous one is usually used in SCA attacks (CPA, DPA, MI...) while the latter in SCA evaluations (T-Test, Chi2-Test...). Most parameters of these two classes are the same, except for the plaintexts, which are randomly generated from a uniform distribution in normal power traces but manually given in fixed-random power traces. Moreover, there is no switching noise power component and the attack time sample point in the fix-random power trace.

In the normal power trace, the attack time sample point is replaced with 3 artificial time sample points: one real attack time sample point and two reference attack time sample points right behind. One reference point is almost the same as the real attack time sample point except for the amplitude while the other is except for the electronic noise term. Besides, all traces can be implemented with countermeasures (masking, shuffle, shift...).

<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/215259361-edd494e6-2140-4ce4-9aa1-c9b65c6e2a95.png" width="60%">
</div>

<br>

For simulated power traces (normal and fixed-random), [configuration parameters](https://github.com/singularity6033/MLB_SCA/blob/master/configs/simulation_configs.py) can be set manually for one trial or viewed as unchanged values in multiple trials, they are listed below:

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

## Real Data

The real power traces are physically collected from cryptographic devices, which is usually saved as .sx file and can be opened and read as any .h5 file. In this project, we use [base function](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/hdf5_files_import.py) and two main [interfaces](https://github.com/singularity6033/MLB_SCA/blob/master/real_traces_generator.py) to handle with real power traces. In base function, you can use pre-defined parameters (such as start trace index, end trace index, start time index, end time index...) and also find any key information in the given dataset if you want. In the two main interfaces, they will call the base function inside, preprocess the data and construct them as lascar container class, also output some additional information. The difference is that the 2nd one is used to extract random records in some fixed-random datasets.

## Usage

In lascar, all data should be constructed in lascar container class (simulated data is generated from children class of the container so it doesn't need additional conversion), which is the collection for the trace class in lascar. Each trace has two components: leakage (power values, ndarray) and value (middle term along with the leakage, dictionary). For simulated data, the "value" contains 'plaintext', 'leakage_model_output', 'keys', 'power_components' (used to calculate SNR), 'mask', 'trace_idx' (used to partition fixed and random traces), etc; for real data, the "value" contains 'plaintexts', 'ciphertexts', 'trace_idx'.

We take simulated data (normal) as an example (real data is the same).

```python
from Lib_SCA.lascar import SimulatedPowerTraceContainer
from configs.simulation_configs import normal_simulated_traces

# create an instance for simulated power traces (normal)
container = SimulatedPowerTraceContainer(config_params=normal_simulated_traces)

# then we can access the trace like a python list to get the traces we want

# get 1st simulated traces
x1 = container[0]

# get 5th to 9th simulated traces
x2 = container[4:9]

# get all simulated traces
x3 = container[:]

# the instance and all returns are also python generators that can be used in for loop

# print each trace info in x2
for tr in x2:
    print(tr)

# for a single trace (x1), the return is a 'Trace' object, which has two main attributes: leakage and value
# we can obtain them by
x1_leakage = x1.leakage  # ndarray
x1_value = x1.value  # dict
# get middle components...
x1_plain_text = x1_value['plaintext']
x1_lmo = x1_value['leakage_model_output']

# for multiple traces (x2, x3), the return is a 'TraceBatchContainer' object, which has two main attributes: leakages and values
# we can obtain them by
x2_leakages = x2.leakages  # ndarray
x2_values = x2.values  # dict

# obtain customized traces (intercept along the time axis)
# can pass a generator-like, or just desired time sample index list

# get traces for the first 5 time samples
container.leakage_section = range(5)
x4 = container[:].leakages

# get traces for 1st, 3rd, 5th time samples
container.leakage_section = [0, 2, 4]
x5 = container[:].leakages
```

# Engine
We will not introduce [engines](https://github.com/singularity6033/MLB_SCA/tree/master/Lib_SCA/lascar/engine) here, you can find detailed and specific implementations in the code file.

# Output

In lascar, there are many ways to output results obtained from the session, such as plotting figures, generating .h5, and .pickle files, etc. In our project, we designed many self-defined [plotting methods](https://github.com/singularity6033/my_lascar/blob/master/Lib_SCA/lascar/output/my_output_method.py) to handle different session outputs. There are 5 basic types: SingleMatrixPlotOutputMethod, SingleVectorPlotOutputMethod, SingleOnePlotOutputMethod, MultipleMatrixPlotsOutputMethod, and NonIncrementalOutputMethod.

The first 3 types are mainly designed for single output (the return value does not belong to any multiple data containers (list, tuple...)), to plot 2-d arrays, 1-d arrays (vectors), and single values respectively. MultipleMatrixPlotsOutputMethod is designed for multiple outputs, such as that the return value belongs to a 2-d tuple. The first 4 types just mentioned have two types of plotting figures, one is along the time axis and the other is along the trace axis (incremental plotting), which are common kinds of figures used in SCA.

NonIncrementalOutputMethod is also designed output with no incremental plotting.

All plotting methods can also generate a raw data file (.txt) for further analysis and plotting.

We take CPA as an example, the output type of CPA is a single 2-d array, where the size is number of key guesses * number of time samples, therefore we choose SingleMatrixPlotOutputMethod (we only show the functionality). Some parameters can be found in [cpa](https://github.com/singularity6033/MLB_SCA/blob/master/configs/attack_configs.py) configuratoin file.

```python
# our self-defined output method is used as one input parameter of the Session class (output method).
session = Session(container,
                  engine=cpa_engine,
                  output_method=SingleMatrixPlotOutputMethod(
                          figure_params_along_time=params['figure_params_along_time'],  # plotting setting for the figure along the time axis
                          figure_params_along_trace=params['figure_params_along_trace'], # plotting setting for the figure along the time axis
                          output_path=output_path, # outpath to save figures and potential raw files
                          filename='cpa', # the name of figures and potential raw files
                          contain_raw_file=True), # whether to output the raw data file also (.txt)
                  output_steps=200)
```

The output results are shown below:
Along the time axis:
<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/218250172-d4d37500-effa-415f-b6ee-665cac8554fe.png" width="50%">
</div>

<br>

Along the trace axis:
<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/218250297-9c294f2d-8d7d-41ab-9006-2dd685bece51.png" width="50%">
</div>

<br>

Output path structure (containing raw data files):
<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/218250389-f12c70b8-30bf-4e5c-bfea-8db2512d5154.png" width="50%">
</div>

<br>

# Examples
## Attack

We just list a few of the SCA attack methods implemented in this repository. For parameters used in SCA attacks, please refer to [attack_configs.py](https://github.com/singularity6033/my_lascar/blob/master/configs/attack_configs.py).

##### Correlation Power Attack (CPA)

The selection_function in CPA (one input parameter for the cpa engine) will return a modelization of the leakage (hypothetical leakage). In our case (simulation), it will take the attack byte and the attack time sample point as inputs to get the plaintext we assume to attack.

```python
def cpa_attack(params, trace_params, output_path):
    container = None
    if params['mode'] == 'normal':
        container = SimulatedPowerTraceContainer(config_params=trace_params)
    elif params['mode'] == 'real':
        pass

    # attack bytes and attack time sample point
    a_byte = container.idx_exp[0]
    attack_time = container.attack_sample_point

    # selection attack regions along the time axis
    # container.leakage_section = params['attack_range']

    def selection_function(
            value, guess, attack_byte=a_byte, at=attack_time
    ):  # selection_with_guess function must take 2 arguments: value and guess
        return hamming(sbox[value["plaintext"][attack_byte][at] ^ guess])

    guess_range = range(params['no_of_key_guesses'])

    cpa_engine = CpaEngine(params['engine_name'],
                           selection_function,
                           guess_range,
                           solution=params['idx_of_correct_key_guess'])

    if not os.path.exists(output_path):
        os.makedirs(output_path)

    session = Session(container,
                      engine=cpa_engine,
                      output_method=SingleMatrixPlotOutputMethod(
                          figure_params_along_time=params['figure_params_along_time'],
                          figure_params_along_trace=params['figure_params_along_trace'],
                          output_path=output_path,
                          filename='cpa',
                          contain_raw_file=True),
                      output_steps=params['batch_size'])

    session.run(batch_size=params['batch_size'])

```

There are two ways to run the CPA as well as other SCA attack methods and SCA evaluation methods, they are almost the same:

```python
if __name__ == '__main__':
    # for the single trail (just use parameters once)
    cpa_attack(cpa_config, normal_simulated_traces, output_path='./results/cpa')

    # for the multiple trails (parameters sweeping)
    # initial parameters for CPA and simulated traces
    gt_params = cpa_config
    trace_info = normal_simulated_traces

    # create .json file to save all parameters setting
    json_config = JSONConfig('graph_direct_test_attack_v1')\

    for m_number_of_traces in [5000, 10000, 50000]:
        for m_noise_sigma_el in [0, 0.5]:
            for shuffle_state in [True, False]:
                for shift_state in [True, False]:
                    trace_info['number_of_traces'] = m_number_of_traces
                    trace_info['noise_sigma_el'] = m_noise_sigma_el
                    trace_info['shuffle'] = shuffle_state
                    trace_info['shift'] = shift_state
                    # create '_id' to identify each record
                    trace_info['_id'] = '_el_' + str(m_noise_sigma_el) + '_#shift_' + str(shift_state) + \
                                        '_#trace_' + str(trace_info['number_of_traces'] // 1000) + 'k'
                    json_config.generate_config(trace_info)

    # get .json file just created and read all parameters setting
    dict_list = json_config.get_config()
    for i, dict_i in tqdm(enumerate(dict_list)):
        print('[INFO] Processing #', i)
        cpa_attack(gt_params, dict_i, './results/cpa/' + dict_i['_id'])
```

##### Differential Power Attack (DPA)

The selection_function in DPA (one input parameter for the dpa engine) will return a value to partition different groups of traces. In our case, it will take the Least Significant Bit (LSB) of the modelization of the leakage as the threshold.

```python
def dpa_attack(params, trace_params, output_path):
    container = None
    if params['mode'] == 'normal':
        container = SimulatedPowerTraceContainer(config_params=trace_params)
    elif params['mode'] == 'real':
        pass
        # container = real_trace_generator()

    attack_byte = container.idx_exp[0]
    attack_time = container.attack_sample_point

    # selection attack regions along time axis
    # container.leakage_section = params['attack_range']
    """
    Then we build the DpaEngine.
    
    If you take a look at the help for DpaEngine, you'll see that it needs 3 things to be instantiated:
    - a name for the engine ("dpa" in our case)
    - a selection function (under guess hypothesis): this function will separate the traces into two sets, depending on a hypothesis: "guess". This function will be applied on every trace values, for every possible guess.
    - a guess_range: what are the guesses you want to test?
    """

    def selection_function(value, guess, ab=attack_byte, at=attack_time):
        # LSB
        return sbox[value["plaintext"][ab][at] ^ guess] & 1

    guess_range = range(params['no_of_key_guesses'])

    dpa_engine = DpaEngine(params['engine_name'],
                           selection_function,
                           guess_range,
                           solution=params['idx_of_correct_key_guess'])

    if not os.path.exists(output_path):
        os.makedirs(output_path)

    session = Session(container,
                      engine=dpa_engine,
                      output_method=SingleMatrixPlotOutputMethod(
                          figure_params_along_time=params['figure_params_along_time'],
                          figure_params_along_trace=params['figure_params_along_trace'],
                          output_path=output_path,
                          filename='dpa',
                          contain_raw_file=True),
                      output_steps=params['batch_size'])

    session.run(batch_size=params['batch_size'])
```

#### Evaluation

We just list a few of the SCA evaluation methods implemented in this repository. For parameters used in SCA evaluations, please refer to [evaluation_configs.py](https://github.com/singularity6033/my_lascar/blob/master/configs/evaluation_configs.py).

##### T-Test

The partition_function in t-test will return the threshold to partition the random and fixed traces.

```python
def tt_test(params, trace_params, output_path):
    container = None
    if params['mode'] == 'fix_random':
        container = SimulatedPowerTraceFixedRandomContainer(config_params=trace_params)

    def partition_function(value):
        # partition_function must take 1 argument: the value returned by the container at each trace
        # fix and random sets have already been partitioned in the container
        return int(value["trace_idx"] % 2 == 0)

    ttest_engine = TTestEngine(params['engine_name'], partition_function)

    # We choose here to plot the resulting curve
    session = Session(container,
                      engine=ttest_engine,
                      output_method=SingleVectorPlotOutputMethod(
                          figure_params_along_time=params['figure_params_along_time'],
                          figure_params_along_trace=params['figure_params_along_trace'],
                          output_path=output_path),
                      output_steps=params['batch_size'])
    session.run(batch_size=params['batch_size'])
```

##### Continuous Mutual Information (CMI)

A powerful SCA evaluation method, the paper link is [here](https://github.com/singularity6033/my_lascar/files/10533238/2011-A.statistical.test.for.information.leaks.using.continuous.mutual.information.pdf). CMI will also require the secret key information to get the mutual information as attack results first and then calculate the evaluation metrics, so in simulation, it will use the normal simulated power traces.

```python
def continuous_mutual_information(params, trace_params, output_path):
    params = params
    container = None
    if params['mode'] == 'normal':
        container = SimulatedPowerTraceContainer(config_params=trace_params)
    elif params['mode'] == 'real':
        pass

    a_byte = container.idx_exp[0]
    attack_time = container.attack_sample_point

    # selection attack regions along time axis
    # container.leakage_section = params['attack_range']

    def selection_function(
            value, guess, ab=a_byte, at=attack_time
    ):
        return hamming(sbox[value["plaintext"][ab][at] ^ guess])

    guess_range = range(params['no_of_key_guesses'])

    def calc_best_num_of_hist_bins(no_of_bytes, no_of_masking_bytes):
        return no_of_bytes * (no_of_masking_bytes + 1) * 8 + 1

    if not container.masking:
        num_bins = calc_best_num_of_hist_bins(container.number_of_bytes, 0)
    else:
        num_bins = calc_best_num_of_hist_bins(container.number_of_bytes, container.number_of_masking_bytes)  # or 0 ('auto')
        
    hist_boundary = [0, num_bins-1]  # or None

    mi_engine = CMI_Engine_By_Histogram(params['engine_name'],
                                        selection_function,
                                        guess_range,
                                        num_bins=num_bins,
                                        hist_boundary=hist_boundary,
                                        num_shuffles=params['num_shuffles'],
                                        solution=params['idx_of_correct_key_guess'])
    
    session = Session(container,
                      engine=mi_engine,
                      output_method=MultipleMatrixPlotsOutputMethod(figure_params_along_time=params['figure_params_along_time'],
                                                                    figure_params_along_trace=params['figure_params_along_trace'],
                                                                    output_path=output_path,
                                                                    display=False),
                      # output_steps=params['batch_size']
                      )
    session.run(batch_size=params['batch_size'])

    del container
    del mi_engine
    del session
```

##### Graph-Related

In progress...



# Real Traces

In progress...
