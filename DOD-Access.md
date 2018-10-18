Gets around firewalls that block R from accessing github or cran (DOD). A.Agedew

Steps:
A: DOWNLOADING DEV TOOLS
1) Download Devtools by going to https://cran.r-project.org/web/packages/devtools/index.html
2) Choose the Option r-release: devtools_1.13.6.zip. Save to your local drive (wherever your R Libraries are)
3) Open R Studio and make sure your Working directory is set to the folder where the devtools_1.13.6 extract lives
4) Run below code
install.packages("C:/Users/bshook/Documents/R/devtools_1.13.6.zip",repos=NULL, type="source")

B: DOWNLOADING ICPI UTILITIES
1) Go to https://github.com/ICPI/ICPIutilities
2) Download entire Repo as zip file
3) Save on local drive (wherever your R Libraries are). It will save as ICPIutilities_master
4) Unzip zip file and rename extracted folder as ICPIutilities
4) Run below code:
library("devtools")
install_local(path="ICPIutilities")
