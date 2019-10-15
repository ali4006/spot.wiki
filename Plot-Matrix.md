## plot_matrix

`plot_matrix.py` plot heatmaps of difference matrices produced by
`verifyFiles.py`. For instance, `./plot_matrix.py
test/test_differences_plot.txt output.png` will produce the following
plot:

![Alt text](./reprotools/test/test_differences_plot.png?raw=true "Title")

`-t` argument gives the possibility to superimpose the predicted matrices achived by `predict.py` over the difference matrices produced by `verifyFiles.py`. For example, `python plot_matrix.py test/predict_test/test_differences.txt -t test/predict_test/triangular-S_0.6_test_data_matrix.txt test_plot_matrix.png` will make the following plot:  

![Alt text](./reprotools/test/test_plot_matrix.png?raw=true "Title")