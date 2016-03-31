# Running the samples

## Using vagrant

* Clone this repository - `git clone git@github.com:snowplow/factotum.git`
* `cd factotum`
* Set up a vagrant box and ssh into it - `vagrant up && vagrant ssh`
   * This will take a few minutes
* `cd /vagrant`
* Compile and run a demo - `cargo run -- samples/echo.factotum` 

## Using stable rust without vagrant 

* [Install rust](https://www.rust-lang.org/downloads.html)
   * on Linux/Mac - `curl -sSf https://static.rust-lang.org/rustup.sh | sh`
* Clone this repository - `git clone git@github.com:snowplow/factotum.git`
* `cd factotum`
* Compile and run a demo - `cargo run -- samples/echo.factotum` 

# Creating a job

Factotum factfiles must adhere to [this self describing JSON schema](https://github.com/snowplow/factotum/blob/release/0.1.0/src/factotum/fileparser/jsonschemas/factotum.json) which defines jobs in factotum. 

## Field glossary

| Field                                      | Description                                                                                                                                                               |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                     | A user defined title for the job                                                                                                                                          |
| `steps`                                    | An array of the steps that this job is comprised from. A step is a single task that a job must complete (a single node in the [DAG](https://en.wikipedia.org/wiki/Directed_acyclic_graph)) |
| `steps/*/name`                             | A title for the step |
| `steps/*/executor`                         | A method of execution for the step. This is reserved as "shell" for now |
| `steps/*/command`                          | The command to invoke. For example with the executor "shell" this can be a bash script, or an executable on your path (e.g. `echo`) |
| `steps/*/arguments`                        | Arguments to pass to your command |
| `steps/*/dependsOn`                        | A list of the steps (by their name) this step depends on (and so must be executed after). For example, if step B depends on step A, step A will aways be executed before step B |    
| `steps/*/onResult/terminateJobWithSuccess` | A list of return codes that if returned by this step will cause any running jobs to finish and factotum to stop processing the rest of the job. This is sometimes described as a "no-op". |
| `steps/*/onResult/continueJob`             | A list of expected return codes for the step. If the step returns a code in this set, the job will continue normally. |

## How are step return codes handled

`steps/*/onResult/terminateJobWithSuccess` and `steps/*/onResult/continueJob` are mutually exclusive. If a step returns a code in the list specified by "continueJob" the 
step is considered a success and the job will continue. If a step returns a code in the list specified by "terminateJobWithSuccess" the job will finish running the jobs it's currently running, and break out of the job early
without considering the job a failure. If a return code is encountered that is not present in either "continueJob" or "terminateJobWithSuccess" the step is regarded as erroring, and the job will exit as an error after any other running steps complete. 

# Logging

A more verbose log is created under `.factotum/factotum.log` in the working directory in which factotum was invoked. If this directory is not-writable factotum will fail to run. 

# Current limitiations

This list is not exhaustive, but everything listed here will be fixed soon. 

* Steps cannot "forward reference" each other with dependencies - #31
* In some cases, factotum will execute jobs with a sub-optimal order - #30
* Factfiles do not support variables
* Factotum only really supports Linux - #29