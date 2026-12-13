############################################
# Load the data and understand the structure
############################################
BiocManager::install(GEOquery)
library(GEOquery); library(Biobase)

gset <- getGEO("GSE39923", GSEMatrix = TRUE)[[1]]

ex <- exprs(gset)    # expression matrix: probe x sample
pd <- pData(gset)    # sample info (group, patient etc.)
fd <- fData(gset)    # probe info (gen symbol etc.)

dim(ex); dim(pd); dim(fd)
stopifnot(all(colnames(ex) == rownames(pd)))   # control alignment
annotation(gset) # platform: GPL570?
