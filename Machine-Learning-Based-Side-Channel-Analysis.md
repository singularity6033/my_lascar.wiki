## Overview

In lascar, there are 3 main class groups: [containers](https://github.com/singularity6033/MLB_SCA/tree/master/Lib_SCA/lascar/container) (define the functionality for traces generation and storage), [engines](https://github.com/singularity6033/MLB_SCA/tree/master/Lib_SCA/lascar/engine) (define functionalities to process traces, such as attack methods, evaluation methods, etc.), and [outputs](https://github.com/singularity6033/MLB_SCA/tree/master/Lib_SCA/lascar/output) (define functionalities to manage results obtained from engines, saving as plots, XML files, txt files, etc.). [Session](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/session.py) in lascar is a combination-like class, it will get the batch of side channel traces from **containers**, distribute them to registered **engines**, and manage results by **outputs**.
<div align=center>
<img src="https://user-images.githubusercontent.com/54566117/215396038-a92fb85e-8f8f-4f3f-b946-f6419411f0d5.png" width="50%">
</div>
<br>

## Dataset

### Simulated Data

In Side Channel Analysis (SCA), we collect power traces from cryptographic devices to analyze. In the context of a given attack scenario, the power consumption of a point of a power trace can be modeled as the sum of the exploitable power consumption $P_{exp}$, the switching noise $P_{sw.noise}$, the electronic noise $P_{el.noise}$, and the constant component $P_{const}$.

$$ P_{total} = P_{exp} + P_{sw.noise} + P_{el.noise} + P_{const} $$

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

### Real Data

The real power traces are physically collected from cryptographic devices, which is usually saved as .sx file and can be opened and read as any .h5 file. In this project, we use [base function](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/hdf5_files_import.py) and two main [interfaces](https://github.com/singularity6033/MLB_SCA/blob/master/real_traces_generator.py) to handle with real power traces. In base function, you can use pre-defined parameters (such as start trace index, end trace index, start time index, end time index...) and also find any key information in the given dataset if you want. In the two main interfaces, they will call the base function inside, preprocess the data and construct them as lascar container class, also output some additional information. The difference is that the 2nd one is used to extract random records in some fixed-random datasets.

## Container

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

## Engine

We will not introduce [engines](https://github.com/singularity6033/MLB_SCA/tree/master/Lib_SCA/lascar/engine) here, you can find detailed and specific implementations in the code file.

## Output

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

## Examples

We list SCA attack methods implemented in this repository: [Correlation Power Attack (CPA)](https://github.com/singularity6033/MLB_SCA/blob/master/my_cpa.py), [Differential Power Attack (DPA)](https://github.com/singularity6033/MLB_SCA/blob/master/my_dpa.py), [Graph-Based Attack](https://github.com/singularity6033/MLB_SCA/blob/master/my_graph_attack.py). For parameters used in those SCA attacks, please refer to [attack_configs.py](https://github.com/singularity6033/MLB_SCA/blob/master/configs/attack_configs.py).

We list SCA evaluation methods implemented in this repository: [Chi2 Test](https://github.com/singularity6033/MLB_SCA/blob/master/my_chi2test.py), [Continuous Mutual Information (CMI)](https://github.com/singularity6033/MLB_SCA/blob/master/my_cmi.py), [T-Test](https://github.com/singularity6033/MLB_SCA/blob/master/my_ttest.py), [Graph-Based Evaluation](https://github.com/singularity6033/MLB_SCA/blob/master/my_ttest.py). For parameters used in those SCA evaluation methods, please refer to [evaluation_configs.py](https://github.com/singularity6033/MLB_SCA/blob/master/configs/evaluation_configs.py).

In most of cases, we have to self-define selection functions for SCA attack and partition functions for SCA evaluation.

### Usage

We will take CPA as an example to demonstrate all necessary procedures needed to be taken and how to run the code in this repository. First, we have to define the functionality for CPA. It will take 3 inputs, **params** is parameters for the CPA engine as well as the real trace information if use (dataset path, number of traces, ...), see the corresponding part in [attack_configs.py](https://github.com/singularity6033/MLB_SCA/blob/master/configs/attack_configs.py); **trace_params** is parameters for simulated traces (only used in 'normal' or 'fixed_random' mode), see details in [simulation_configs.py](https://github.com/singularity6033/MLB_SCA/blob/master/configs/simulation_configs.py); **output_path** is the save path for the result.

```python
def cpa_attack(params, trace_params, output_path):
    container = None
    if params['mode'] == 'normal':
        container = SimulatedPowerTraceContainer(config_params=trace_params)
        # attack bytes and attack time point
        a_byte = container.idx_exp[0]
        attack_time = container.attack_sample_point
    elif params['mode'] == 'real':
        container, t_info = real_trace_container(dataset_path=params['dataset_path'],
                                                 num_traces=params['num_traces'],
                                                 t_start=0,
                                                 t_end=1262)
    attack_byte = params['attack_byte']

    # selection attack regions along the time axis
    # container.leakage_section = params['attack_range']

    # The selection_function in CPA (one input parameter for the cpa engine) will return a modelization of the leakage (hypothetical leakage).
    def selection_function(
            value, guess, ab=attack_byte
    ):  # selection_with_guess function must take 2 arguments: value and guess
        return hamming(sbox[value["plaintexts"][ab] ^ guess])

    guess_range = range(params['no_of_key_guesses'])

    # if you run the code on CPU-only pc or server, pls pass jit=False here
    cpa_engine = CpaEngine(params['engine_name'],
                           selection_function,
                           guess_range,
                           solution=-1)

    if not os.path.exists(output_path):
        os.makedirs(output_path)

    # construct session here, pass container, engine, and output method
    '''
    noted if we pass output step here, session will break at each step, call finialize function of engines and record the result
    the output step is usually set to be equal to the batch size, if not, the session will choose the minimum one to run the code
    if we do not pass output step here or leave it None, the session will only call finialize function of engines once at the end of last batch of data
    we suggest that if you do not need data along trace axis, just do not pass the output step parameters here
    '''
    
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

There are two ways to run the code: **single trail** (just use parameters once) and **multiple trails** (parameters sweeping), we also take CPA as an example.

#### single trail

```python
if __name__ == '__main__':
    # for the single trail (just use parameters once)
    cpa_attack(cpa_config, normal_simulated_traces, output_path='./results/cpa')
```

#### multiple trails

```python
if __name__ == '__main__':
    # for the multiple trails (parameters sweeping)
    # initial parameters for CPA and simulated traces
    gt_params = cpa_config
    trace_info = normal_simulated_traces

    # create .json file to save all parameters setting, parameter is the name of your .json file
    json_config = JSONConfig('graph_direct_test_attack_v1')

    # in this case we only run sweeping on simulated trace parameters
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

    # get .json file just created and read all parameters records
    dict_list = json_config.get_config()
    for i, dict_i in tqdm(enumerate(dict_list)):
        print('[INFO] Processing #', i)
        cpa_attack(gt_params, dict_i, './results/cpa/' + dict_i['_id'])
```

### Graph-Related

We will briefly list some graph-based techniques implemented in this repository. All detials (comments and references) can be found in the specific code files.

#### Graph Construction

We defined some basic and old graph-based classes in [graph_construction_basic.py](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/engine/graph_construction_basic.py), including base graph, phase space reconstruction graph and amplitudes based graph, etc. There are other two graph construction files [graph_construction_test_engine.py](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/engine/graph_construction_test_engine.py) and [graph_construction_attack_engine.py](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/engine/graph_construction_attack_engine.py), which are sepcifically designed for graph evaluation and graph attack (they may use some classes in graph_construction_basic.py anyway). These two files write graph construction methods into the lascar engine class (the **update** function), will mainly accumulate some middle terms used in the construction porcess, these methods consist of phase space reconstruction graph, amplitudes based graph, trace batch graph and trace all graphs (correlation, histogram-based like ks distance and chi2score), the last one is the most important as it is practically feasible.

#### Graph Evaluation

Graph-based evaluation methods are defined in [graph_testing_basic.py](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/engine/graph_testing_basic.py), including 3 direct two-sample graph hypothetical testing methods, graph community based testing (one to one) and etc. Main interfaces of graph evaluation are defined in [graph_testing_engine.py](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/engine/graph_testing_engine.py), which are children classes of those construction classes in [graph_construction_test_engine.py](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/engine/graph_construction_test_engine.py) (also inherited from the lascar engine class), and we only define **finalize** functionalities in those main interfaces of graph evaluation.

#### Graph Attack

We proposed two kinds of graph-based attack. The one is called single-bit attack, which is also a DPA-like attack, where we partition our data in batch based on whether each bit of sbox outputs is 0 or 1, and convert them into graphs then calculate some graph-based distances ([graph_attack_basic.py](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/engine/graph_attack_basic.py)) to measure the difference, maximum result will indicate the correct key. The other is called multi-bits attack, which is also a CPA-like attack, where we do not partition our data in batch into two classes (0 or 1), instead we partition our data in batch based on hamming weight model outputs, in other words we divide data into 9 classes in total (but we will merge them into 5 classes because of some biases), then we do graph construction and use chi2socre-type graph distance to take all classes into consideration. Similarly, main interfaces of graph attack are also defined in [graph_attack_engine.py](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/engine/graph_attack_engine.py), which are children classes of those construction classes in [graph_construction_attack_engine.py](https://github.com/singularity6033/MLB_SCA/blob/master/Lib_SCA/lascar/engine/graph_construction_attack_engine.py) (also inherited from the lascar engine class), and we only define **finalize** functionalities in those main interfaces of graph attack.
