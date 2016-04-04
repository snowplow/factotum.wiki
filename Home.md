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
| `tasks`                                    | An array of the tasks that this job is comprised from. A task is a single task that a job must complete (a single node in the [DAG](https://en.wikipedia.org/wiki/Directed_acyclic_graph)) |
| `tasks/*/name`                             | A title for the task |
| `tasks/*/executor`                         | A method of execution for the task. This is reserved as "shell" for now |
| `tasks/*/command`                          | The command to invoke. For example with the executor "shell" this can be a bash script, or an executable on your path (e.g. `echo`) |
| `tasks/*/arguments`                        | Arguments to pass to your command |
| `tasks/*/dependsOn`                        | A list of the tasks (by their name) this task depends on (and so must be executed after). For example, if task B depends on task A, task A will aways be executed before task B |    
| `tasks/*/onResult/terminateJobWithSuccess` | A list of return codes that if returned by this task will cause any running jobs to finish and factotum to stop processing the rest of the job. This is sometimes described as a "no-op". |
| `tasks/*/onResult/continueJob`             | A list of expected return codes for the task. If the task returns a code in this set, the job will continue normally. |

## How are task return codes handled

`tasks/*/onResult/terminateJobWithSuccess` and `tasks/*/onResult/continueJob` are mutually exclusive. If a task returns a code in the list specified by "continueJob" the 
task is considered a success and the job will continue. If a task returns a code in the list specified by "terminateJobWithSuccess" the job will finish running the jobs it's currently running, and break out of the job early
without considering the job a failure. If a return code is encountered that is not present in either "continueJob" or "terminateJobWithSuccess" the task is regarded as erroring, and the job will exit as an error after any other running tasks complete. 

# Logging

A more verbose log is created under `.factotum/factotum.log` in the working directory in which factotum was invoked. If this directory is not-writable factotum will fail to run. 

# Current limitiations

This list is not exhaustive, but everything listed here will be fixed soon. 

* Tasks cannot "forward reference" each other with dependencies - #31
* In some cases, factotum will execute jobs with a sub-optimal order - #30
* Factfiles do not support variables
* Factotum only really supports Linux - #29