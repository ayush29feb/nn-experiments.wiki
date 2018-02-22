## Using IPython Notebook with virtualenv
```
source env/bin/activate
pip install ipykernel
python -m ipykernel install --user --name=my-virtualenv-name
```
## Using IPython Notebook on remote server
```
ssh -NL 8888:localhost:8888 user@hostname
```