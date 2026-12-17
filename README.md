# Curious-Machine
A machine that is curious.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Did you notice anything curious, machine?" \
  | uvx curious-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install curious-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
curious-machine -a multilogue.txt
```
Or:
```bash
curious-machine multilogue.txt > response.txt
```
Or:
```bash
curious-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import curious_machine
```
