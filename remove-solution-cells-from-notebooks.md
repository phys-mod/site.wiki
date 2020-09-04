1. Add the "solution" tag to any cells you want to hide using the tag editor built into the notebook or JupyterLab (To start using tags, select Tags in the View / Cell Toolbar menu in a notebook)
2. Convert with nbconvert:

```shell
jupyter nbconvert exercices.ipynb --TagRemovePreprocessor.enabled=True --TagRemovePreprocessor.remove_cell_tags='{"solution"}' --to notebook --output exercice-etu.ipynb
```

Any cells with the tag "solution" will be removed from the output.

Source:
- https://stackoverflow.com/questions/31517194/how-to-hide-one-specific-cell-input-or-output-in-ipython-notebook
- https://stackoverflow.com/questions/52834910/remove-cells-from-jupyter-notebook-with-nbconvert
- https://blog.jupyter.org/jupyter-notebook-5-0-909c6c172d78