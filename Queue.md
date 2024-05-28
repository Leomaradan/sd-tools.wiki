# Queue command

The queue command can be trigger with `sd-tools queue your_prompts.json`

The prompt file can be a JSON file of a (C)JS file

Allowed parameters:

- **--silent**: Do not display anything in the terminal
- **--no-log**: Don't log the queries output to a file
- **--verbose**: Display additional information in the terminal
- **--simulate**: Run the whole process but don't send the queries to the API
- **-v, --validate**: Only validate the prompts file

## Prompt files
The prompt files must follow specific format

### $schema
This property is optional, but using it in a code editor can enable auto-completion. The $schema value can be https://raw.githubusercontent.com/Leomaradan/sd-tools/master/schema/queue.json

### prompts
A list of prompt configuration. See below for explaination

### extends
The property allow cascading configurations. For example, you can have a file containing a base prompt, then a file extending it and adding LORA, OpenPose or styles

### basePrompt
A basic prompt configuration that will be applied on each prompts. Usefull if, for example, your prompts list use the same CFG or Checkpoints

### permutations
A list of behavior for generating more prompts from the existing prompts. See below

### multiValueMethod
By default, prompt configuration with multiple values (eg: `cfg: [7,9,11]`) produce multiple prompts. If you set multiValueMethod to "random-selection", it will instead pick a random item in each multiple values

## prompt configuration
A prompt configuration has a huge list of possible values:

### prompt
Only required value. You can use a string, or an array of string

### adetailer
Array of Add Details configs. A config contains the following sub-properties
* model. Required. Model to use. must exists, or it will fail
* prompt
* negative
* height
* width
* strength

### autoCutOff
Enable or disable the Cutoff extension in automatic mode (auto-detecting color token). You can also use "both" for generating with and without it

### autoLCM
Enable or disable the injection of the LCM Lora, if it exists. It can also change the CFG and step number to match the parameters. You can also use "both" for generating with and without it enabled

### CFG
CFG Scale. Accept number or array of numbers

(Work In Progress)