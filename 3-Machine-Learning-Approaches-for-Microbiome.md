## Jupyter Notebook connection:
First, set the correct conda environment:
```
conda deactivate 
conda activate r_notebook
```

Next, open jupiter notebook:
```
jupyter notebook /data/Jupyter/Alpha_diversity.ipynb --allow-root --no-browser --port=8888 --ip=127.0.0.1
```

Next, open up a new terminal and type:
```
ssh -N -L 8888:localhost:8888 <YOURNAME>@212.189.202.106
```

Note it holds but doesn't do anything. It means that a tunnel is open
Then, copy the URL that the server prompt is suggesting you into YOUR BROWSER:

Es.:
```
http://127.0.0.1:8888/tree?token=(see your token on the first terminal)
```
press ctrl + c, type y and exit jupyter