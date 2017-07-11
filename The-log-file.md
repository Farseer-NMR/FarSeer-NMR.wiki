Farseer-NMR outputs to the terminal window all the operations performed. This output is stored externally in a text .log file (defaults to farseer.log).

**Example of the .log file:**

*******************************************************************************
                             Initiates Farseer Set                             
*******************************************************************************


path: /home/user/Farseer/Example1/spectra
side chains: False
FASTA starting residue: 1



*******************************************************************************
                          READING INPUT FILES *.csv*                           
*******************************************************************************

/home/user/Farseer/Example1/spectra/298/L1/0000.csv
/home/user/Farseer/Example1/spectra/298/L1/0125.csv
/home/user/Farseer/Example1/spectra/298/L1/0250.csv
/home/user/Farseer/Example1/spectra/298/L1/0500.csv
/home/user/Farseer/Example1/spectra/298/L1/1000.csv
/home/user/Farseer/Example1/spectra/298/L1/2000.csv
/home/user/Farseer/Example1/spectra/298/L1/4000.csv
> All <.csv> files found - OK


*******************************************************************************
                         READING INPUT FILES *.fasta*                          
*******************************************************************************

/home/user/Farseer/Example1/spectra/298/L1/pseq.fasta
1-MDAVEKNQFFELEQNPMCRGDSTMGLPVEMEECQINIQDKIDNPLQLNWTMNEVDQAGNFWKPNDSECSDRRYYPEIPSWCLSNMIEPCNMCMGMQHYEP-100
> All <.fasta> files found - OK


*******************************************************************************
                        IDENTIFIED TITRATION VARIABLES                         
*******************************************************************************

> 1st titration variables (cond1): ['0000', '0125', '0250', '0500', '1000', '2000', '4000']
> 2nd titration variables (cond2): ['L1']
> 3rd titration variables (cond3): ['298']



*******************************************************************************
             IDENTIFIES RESIDUE INFORMATION FROM ASSIGNMENT COLUMN             
*******************************************************************************

[298][L1][0000] | * new columns inserted:  OK  * sidechains user setting: False * sidechains identified: False ** SD count: 0
[298][L1][0125] | * new columns inserted:  OK  * sidechains user setting: False * sidechains identified: False ** SD count: 0
[298][L1][0250] | * new columns inserted:  OK  * sidechains user setting: False * sidechains identified: False ** SD count: 0
[298][L1][0500] | * new columns inserted:  OK  * sidechains user setting: False * sidechains identified: False ** SD count: 0
[298][L1][1000] | * new columns inserted:  OK  * sidechains user setting: False * sidechains identified: False ** SD count: 0
[298][L1][2000] | * new columns inserted:  OK  * sidechains user setting: False * sidechains identified: False ** SD count: 0
[298][L1][4000] | * new columns inserted:  OK  * sidechains user setting: False * sidechains identified: False ** SD count: 0