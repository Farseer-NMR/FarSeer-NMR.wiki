**The Backbone/ and Sidechains/ folders** are created in the main calculation folder and separate the results obtained for backbone atoms and for side-chains atoms (if present). Farseer-NMR separates these two types of results because, by experience, concatenating results for backbone atoms and side-chains atoms inside the same tables and plots results in awkward representations.

**the *Calculations/* folder:** appears under *Backbone/* or *Sidechains/* folders and store data generated for the different titration sets analysed along each condition.

**Conditions subfolders** are numbered accordingly to the analysed conditions (*cond1/*, *cond2/* and *cond3/*). Each of these folders store the **Farseer-NMR generated files** for the respective set of titrations.

**Inside each *cond\*/* subfolder the generated results are stored.** Those are organized hierarchically equal to the *spectra/* folder according to the defined experimental conditions. **Example:** a titration performed at *298K* for ligand *L1*, will have the following folder tree: *Backbone/Calculations/cond1/298/L1/*.

![Example of a Farseer-NMR calculation folder](https://lh6.googleusercontent.com/Jt6MY002hlfvEKaxYW0-YSUB4zD0eHaa-jGKs8QeODy8I847luk-eYhPL1YtS321nRqmduVTxg1amNI=w1680-h905)

Continue with ...[reading the results](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Reading-the-results)...