1. Add the "solution" tag to any cells you want to hide using the tag editor built into the notebook or JupyterLab (To start using tags, select Tags in the View / Cell Toolbar menu in a notebook)
2. Convert with nbconvert:

''' shell
jupyter nbconvert exercices.ipynb --TagRemovePreprocessor.enabled=True --TagRemovePreprocessor.remove_cell_tags='{"solution"}' --to notebook --output exercice-etu.ipynb
'''

Any cells with the tag "solution" will be removed from the output.