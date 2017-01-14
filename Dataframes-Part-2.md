## Data pipelines
![](https://upload.wikimedia.org/wikipedia/en/b/b9/MagrittePipe.jpg)
* Never edit your raw data frame directly; export intermediates or analysis-ready cleaned up data (e.g., `write.csv`, `saveRDS`)
* Try to create separate variables (with meaningful variable names) for intermediate data frames
* You can also export these intermediates with `write.csv` or `saveRDS`
* Given above, it might be useful to organize your files into subfolders, and write code that connects between them
  * `raw` / `data`
  * `source` / `code`
  * `results`
  * `figures`