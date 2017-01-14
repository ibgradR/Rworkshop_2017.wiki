
## Data pipelines
![](https://upload.wikimedia.org/wikipedia/en/b/b9/MagrittePipe.jpg)
### Tip 1: Never edit your raw data frame directly; export intermediates or analysis-ready cleaned up data
* Try to create separate variables (with meaningful variable names) for intermediate data frames
* You should also save these intermediates with `write.csv` or `saveRDS`

### Tip 2: Automate tasks
* This helps with reproducibility, and it is easy to go back to your script to examine the manipulations that have been made to any existing data frame.
* This also keeps the raw file untouched, instead of having to go back to change your raw file whenever you make any changes

### Tip 3: Write modular code
* Related to tip 2, automating tasks also gives you the opportunity to ensure your code is modular. This means that your code is in discrete chunks that are general enough to stand alone by itself. This also ensures that your code can be more easily troubleshooted as errors do not propagate down your script.
* For example, if you find yourself performing the same lines of code on different data frames, it might be easier to incorporate that code into a function (see tomorrow)

## Organizing your data files
So what does one do with all those intermediate analytical products? 

At the start of my project folders, I tend to have sevr

