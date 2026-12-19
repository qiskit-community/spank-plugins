# SPANK Plugin for QRMI

This is a [SPANK plugin](https://slurm.schedmd.com/spank.html) that configures access to Quantum Resources from user jobs. It handles the acquisition and release of access to Quantum Resources and sets the necessary environment variables for executing Quantum workloads. The available Quantum Resources are specified in the qrmi_config.json file, which is managed by the administrator.

## Prerequisites

* Compilation requires the following tools:
  * Rust toolchain [1.91](https://github.com/qiskit-community/qrmi/blob/main/rust-toolchain.toml) to build QRMI library.
  * A C compiler: for example, GCC(gcc) on Linux and Clang(clang-tools-extra) for Rust unknown targets/cross compilations. QRMI and its Spank plugin are compatible with a compiler conforming to the C11 standard.
  * make/cmake (make/cmake RPM for RHEL compatible OS)
  * Slurm header files(slurm/slurm.h etc.) must be available on your host

* Runtime requires the following tools:
  * gcc (libgcc RPM for RHEL compatible OS)


## How to build

```shell-session
. ~/.cargo/env
mkdir build
cd build
cmake ..
make
```

To build against a local QRMI checkout instead of fetching from GitHub:

```shell-session
cmake -DQRMI_ROOT=/shared/qrmi ..
make
```

To build against a specific QRMI tag, branch, or commit hash instead of the default `main` branch:

```shell-session
cmake -DQRMI_GIT_TAG=v0.13.2 ..
make
```

By default, the [CMakeLists.txt](./CMakeLists.txt) file expects the Slurm header file (`slurm.h`) to be located in `/usr/include/slurm`, but this can be customized as shown below.

```shell-session
SLURM_INCLUDE_DIRS=<directory containing slurm/slurm.h> cmake ..
```

## SBATCH option

This SPANK plugin registers the following option. Slurm user can specify which Quantum Resources are used for the Slurm job script.

```bash
--qpu=names             Comma separated list of QPU resources to use.
```

For example,
```bash
#!/bin/bash

#SBATCH --job-name=sampler_job
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --qpu=ibm_quebec,ibm_sherbrooke

# Your script goes here
source /shared/pyenv/bin/activate
srun python /shared/qrmi/examples/qiskit_primitives/ibm/sampler.py
```

## Configuring available Quantum Resources

Refer [qrmi_config.json.example](./qrmi_config.json.example) as example.

The `resources` array contains a set of available Quantum Resources which can be used by Slurm users in the jobs. Each Quantum Resource definition contains:

| properties | descriptions |
| ---- | ---- |
| name | Quantum resource name. e.g. Quantum backend name. |
| type | Resource type (`ibm-quantum-system`, `ibm-quantum-compute-service`, `pasqal-cloud`, `pasqal-local`, `iqm-server` and `alice-bob-felis`) |
| environment | A set of environment variables to work with QRMI. Current implementations assume API endpoint and credentials are specified via environment variable setting. |
| environment_attributes | (Optional) Attributes of environment variables. See [Keeping credentials out of logs](#keeping-credentials-out-of-logs) and [Preventing users from overriding a value](#preventing-users-from-overriding-a-value). |

If a resource given with `--qpu` is not defined in the qrmi_config.json file, or acquiring it fails, the job fails with that error; it does not run with the remaining resources. Resources acquired before the failure are released when the job step exits.

If the user sets the necessary environment variables for job execution themselves, it is not required to specify them in this file. In this case, the environment property will be `{}`.


> [!NOTE]
> If you are using a QPU resource with the resource type `ibm-quantum-compute-service`, use an account that supports [opening a session](https://quantum.cloud.ibm.com/docs/en/guides/run-jobs-session#open-a-session), such as a Premium plan.
> If you are using an account that does not support opening a session, such as an Open plan account, add `QRMI_IBM_QCS_SESSION_MODE="batch"` to the environment variable list in qrmi_config.json as workaround:

### Keeping credentials out of logs

> [!NOTE]
> This requires spank_qrmi 0.15.0 or later, built against [QRMI 0.29.0](https://github.com/qiskit-community/qrmi/blob/main/docs/migration/v0.29.0_environment_attributes.md) or later. Built against an older QRMI, the plugin still builds and runs, but writes all values in plain text. Older QRMI versions ignore `environment_attributes`, so you can add it to qrmi_config.json before upgrading.

The plugin writes the environment variables it sets to the Slurm debug log. To have a value written as `****` instead, give the variable the `credential` attribute in `environment_attributes`:

```json
{
  "name": "ibm_kingston",
  "type": "ibm-quantum-compute-service",
  "environment": {
    "QRMI_IBM_QCS_IAM_APIKEY": "...",
    "QRMI_IBM_QCS_SERVICE_CRN": "crn:..."
  },
  "environment_attributes": {
    "QRMI_IBM_QCS_IAM_APIKEY": ["credential"],
    "QRMI_IBM_QCS_SERVICE_CRN": ["credential"]
  }
}
```

Variable names are written without the `<resource_id>_` prefix. A variable may be listed even if it is not in `environment`, e.g. one that users set in their job environment. Empty values are written as `<empty>`. QRMI versions without this feature ignore `environment_attributes`.

### Preventing users from overriding a value

> [!NOTE]
> This requires spank_qrmi 0.16.0 or later, built against [QRMI 0.29.0](https://github.com/qiskit-community/qrmi/blob/main/docs/migration/v0.29.0_environment_attributes.md) or later. Built against an older QRMI, the plugin still builds and runs, but user values still take precedence over `environment`. Older QRMI versions ignore `environment_attributes`, so you can add it to qrmi_config.json before upgrading.

By default, a value set by the user as `<resource_id>_<KEY>` in the job environment takes precedence over the one in `environment`. To have the value from this file always used by the plugin process (QRMI acquire/release), give the variable the `config_only` attribute:

```json
{
  "name": "PASQAL_LOCAL",
  "type": "pasqal-local",
  "environment": {
    "QRMI_WARDEN_URL": "http://localhost:8006"
  },
  "environment_attributes": {
    "QRMI_WARDEN_URL": ["config_only"]
  }
}
```

If the variable has no value in `environment`, the user's value is ignored and the variable stays unset for the plugin process. The guarantee applies to the plugin process only; the job environment keeps the user's value.

> [!WARNING]
> Matching is on exact key names. Some resource types read alias variables (e.g. `pasqal-local` reads `QRMI_WARDEN_URL` before the deprecated `QRMI_URL`), so mark the canonical name the backend actually reads. Marking only a deprecated alias does not stop a user from setting the canonical one. Marking the canonical name is enough only if it also has a value in `environment`. If it has no value, the backend falls back to the alias, which a user can still set. In that case, either give the canonical name a value or mark its aliases `config_only` as well.

### How environment variables are resolved

The plugin uses each variable in two places: its own process, which calls QRMI acquire/release, and the job environment, which the job script sees. For a variable `<resource_id>_<KEY>`:

| | Not in submission environment | Propagated from submission environment (2) |
| ---- | ---- | ---- |
| **In `environment`** | Plugin process: config value<br>Job environment: config value | Plugin process: user value (1), config value if `config_only`<br>Job environment: user value |
| **Not in `environment`** | Plugin process: unset<br>Job environment: unset | Plugin process: user value (1), unset if `config_only`<br>Job environment: user value |

(1) Only for keys starting with `QRMI_`. Other user variables are not copied into the plugin process.

(2) Set in the shell that ran `sbatch`/`srun` and propagated to the job by Slurm (the default `--export=ALL` behavior).

The plugin always sets the following variables and overwrites any value the user set:

| Variable | Plugin process | Job environment |
| ---- | ---- | ---- |
| `<resource_id>_QRMI_JOB_ACQUISITION_TOKEN` | yes | yes |
| `<resource_id>_QRMI_JOB_TIMEOUT_SECONDS` | no | yes |
| `QRMI_JOB_ID`, `QRMI_JOB_UID` | yes | yes |
| `QRMI_JOB_QPU_RESOURCES`, `QRMI_JOB_QPU_TYPES` and their `SLURM_JOB_QPU_*` aliases | no | yes |
| `--env:` arguments from `plugstack.conf` | yes | yes |

`RUST_LOG` is the exception: the plugin sets it from Slurm's log level only if it is not already set (see [Logging](#logging)).

`--env:` arguments also take precedence over `environment` in `qrmi_config.json`, including keys marked `config_only`. Both are set by the administrator, so `plugstack.conf` can override the config file on a given node. To override a resource variable, use its full name, for example `--env:PASQAL_LOCAL_QRMI_WARDEN_URL=http://localhost:8007`.

## Installation

If the above build step is successful, a Linux shared library named `spank_qrmi.so` will be created under the `build/` directory. 

In addition, add the following 1 line to the `/etc/slurm/plugstack.conf` on the nodes where this plugin is installed.

Note that administrator needs to create `qrmi_config.json` file and specify the path as plugin argument like below.

```bash
required /usr/lib64/slurm/spank_qrmi.so /etc/slurm/qrmi_config.json
```

> [!NOTE]
> There are optional argumentis available. It allows you to add environment variables to the Slurm process where the SPANK plugin is loaded. The format for specifying environment variables is defined as follows.
> ```bash
> --env:{variable name}={value}
> ```
>
> For example, when interacting with Quantum resources via an HTTP proxy, the environment variables `http_proxy`, `https_proxy`, and `no_proxy` are required. These can be added as shown below.
> ```bash
> required /usr/lib64/slurm/spank_qrmi.so /etc/slurm/qrmi_config.json --env:http_proxy=http://192.168.1.128:3128 --env:https_proxy=http://192.168.1.128:3128
> ```
>
> The same mechanism can be used to control QRMI runtime logging for the Slurm daemon process, for example:
> ```bash
> required /usr/lib64/slurm/spank_qrmi.so /etc/slurm/qrmi_config.json --env:RUST_LOG=qrmi=debug,reqwest=warn
> ```
>

For allocator node, your don't need to specify the path to qrmi_config.json like below.

```bash
required /usr/lib64/slurm/spank_qrmi.so
```


The following table shows which Slurm context nodes these files should be copied to.
| Files | Slurm contexts |
| ---- | ---- |
| `plugstack.conf` | local, remote, allocator, slurmd and job_script. For more details of each context, refer [SPANK Plugin documentation](https://slurm.schedmd.com/spank.html#SECTION_SPANK-PLUGINS) |
| `qrmi_config.json` | [remote](https://slurm.schedmd.com/spank.html#OPT_remote) (Compute nodes) |
| `spank_qrmi.so` | [allocator](https://slurm.schedmd.com/spank.html#OPT_allocator) and [remote](https://slurm.schedmd.com/spank.html#OPT_remote) (Login nodes and Compute nodes) |


> [!NOTE]
> Once plugstack.conf is updated, spank plugins will be loaded at runtime during the next job launch, which means administrators do not need to restart Slurm cluster.


Once you complete installation, you must find `--qpu=names` option in the sbatch help message.

```bash
Options provided by plugins:
      --qpu=names             Comma separated list of QPU resources to use.

```

## Logging

This plugin uses Slurm logger for logging. Log messages from this plugin can be found in /var/log/slurm/slurmd.log, etc.

```bash
[2025-07-31T09:43:34.019] [21.batch] debug:  spank: /etc/slurm/plugstack.conf:1: Loaded plugin spank_qrmi.so
[2025-07-31T09:43:34.019] [21.batch] debug:  spank_qrmi_c(6582, 0): -> slurm_spank_init argc=1 remote=1
[2025-07-31T09:43:34.019] [21.batch] debug:  SPANK: appending plugin option "qpu"
[2025-07-31T09:43:34.019] [21.batch] debug:  spank_qrmi_c(6582,0): <- slurm_spank_init rc=0
[2025-07-31T09:43:34.019] [21.batch] debug2: spank: spank_qrmi.so: init = 0
[2025-07-31T09:43:34.019] [21.batch] debug:  spank_qrmi_c: --qpu=[ibm_sherbrooke,ibm_torino]
[2025-07-31T09:43:34.019] [21.batch] debug:  spank_qrmi_c(6582, 0): -> slurm_spank_init_post_opt argc=1 remote=1
[2025-07-31T09:43:34.019] [21.batch] debug:  spank_qrmi_c, fffffffb
[2025-07-31T09:43:34.019] [21.batch] debug:  spank_qrmi_c: argv[0] = [/etc/slurm/qrmi_config.json]
[2025-07-31T09:43:34.020] [21.batch] debug:  spank_qrmi_c: name(ibm_sherbrooke), type(1) found in qrmi_config
```

The plugin also routes QRMI runtime logs from the daemon-side acquire/release
path through Slurm logging. These records are emitted with a `spank_qrmi QRMI`
prefix in the Slurm daemon logs, for example:

```bash
[2026-06-22T12:21:24.012] [17.batch] debug:  spank_qrmi QRMI reqwest::connect: starting new connection: http://c1:4207/
```

By default, QRMI itself logs at `warn`. For QPU jobs, this plugin sets
`RUST_LOG` from Slurm's `SRUN_DEBUG` level when `RUST_LOG` has not already been
set:

|  sbatch/srun option | Slurm log level (SRUN_DEBUG) | QRMI log level (RUST_LOG) |
| ---- | ---- | ---- |
| (default) | 3 | info |
| --quiet | 2 | error |
| --verbose | 4 | debug |
| -vv or more | 5 | trace |

You can override QRMI logging independently of Slurm logging by setting
`RUST_LOG` in `plugstack.conf` with `--env:RUST_LOG=...`. The plugin applies
`--env:` arguments before QRMI is initialized, so the setting applies to both
daemon-side acquire/release calls and the job environment.

Examples:

```bash
# Slurm debug logs, but keep QRMI less verbose.
required /usr/lib64/slurm/spank_qrmi.so /etc/slurm/qrmi_config.json --env:RUST_LOG=warn

# QRMI debug logs without increasing Slurm's requested job verbosity.
required /usr/lib64/slurm/spank_qrmi.so /etc/slurm/qrmi_config.json --env:RUST_LOG=debug

# Target QRMI while keeping HTTP client logs quieter.
required /usr/lib64/slurm/spank_qrmi.so /etc/slurm/qrmi_config.json --env:RUST_LOG=qrmi=debug,reqwest=warn

```

QRMI records still pass through Slurm's logging APIs. QRMI `debug` records are
written with `slurm_debug()`, so Slurm's daemon log level must allow debug logs
for them to appear in `slurmd.log`. QRMI `info`, `warn`, and `error` records are
sent through Slurm info/error logging.

Example:

```bash
srun -vv python /shared/qrmi/examples/qiskit_primitives/ibm/sampler.py
```


## Multiple QPU considerations

At runtime, each QRMI instance is linked to a single QPU resource. To enable the use of multiple Quantum resources within a single job script, this plugin sets environment variables with the resource name as a prefix. For example, if `--qpu=qpu1,qpu2` is specified, the environment variables will be set as follows:

```bash
qpu1_QRMI_IBM_QS_ENDPOINT=http://test1
qpu2_QRMI_IBM_QS_ENDPOINT=http://test2
```

This ensures that each QRMI instance operates with the configuration parameters set for its respective resource during the execution of the Slurm job.

The above environment variable settings are applied only to jobs where the `--qpu=names` option is specified.

This plugin also set the following 2 environment variables which will be referred by QRMI primitives code.

| environment varilables | descriptions |
| ---- | ---- |
| QRMI_JOB_QPU_RESOURCES | Comma separated list of QPU resources to use at runtime. Undocumented resources will be filtered out. For example, `qpu1,qpu2`. |
| QRMI_JOB_QPU_TYPES | Comma separated list of Resource type (`ibm-quantum-system`, `ibm-quantum-compute-service` and `pasqal-cloud`). For example, `ibm-quantum-system,ibm-quantum-system` |
| SLURM_JOB_QPU_RESOURCES | Legacy alias for `QRMI_JOB_QPU_RESOURCES`. |
| SLURM_JOB_QPU_TYPES | Legacy alias for `QRMI_JOB_QPU_TYPES`. |


## License

[GPL-3.0](https://github.com/qiskit-community/spank-plugins/blob/main/LICENSE)
