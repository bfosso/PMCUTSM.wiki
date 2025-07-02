## Jupyter Notebook connection:
First, set the correct conda environment:
```
conda deactivate 
conda activate r_notebook
```

Next, open jupiter notebook with the following command (you can see your port [here](https://docs.google.com/spreadsheets/d/17zbJIjaj1G7Gs2hAEzQq5cHbOj7RtzKpXKKlmNwrDSY/edit?gid=0#gid=0)) :
```
jupyter notebook /data/ML_pynb/prima_parte_ai.ipynb --allow-root --no-browser --port=[YOUR_PORT_NUMBER] --ip=127.0.0.1
```

Next, open up a new terminal and type:
```
ssh -i <YOUR_PRIVATE_KEY> -N -L 8888:localhost:8888 <YOUR_USER_NAME>@212.189.202.106
```

Note it holds but doesn't do anything. It means that a tunnel is open
Then, copy the URL that the server prompt is suggesting you into YOUR BROWSER:

Es.:
```
http://127.0.0.1:8888/tree?token=(SEE_YOUR_TOKEN_ON_THE_FIRST_TERMINAL)
```
press ctrl + c, type y and exit jupyter