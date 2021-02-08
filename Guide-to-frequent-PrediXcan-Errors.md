PrediXcan's Most Common Issues

This is an R file that goes through the most common problems encountered when running PrediXcan and how to address them.

1) Low % of snps used
  When running PrediXcan, you will see a message that reads # % of model snps used. If that number is small (but greater than zero), that could indicate you're only using genotype information on a subset of chromosomes. 
  
  i.e. If you see a message "30% of model snps used" that would indicate that 30% of the SNPs are not present in your genotype data. This will affect the quality of the prediction. The total number of SNPs per gene and the number of SNPs used for prediction are listed in the summary file as part of the output. 
  
2) 0% of model SNPs used
  If you see the message that 0% of snps are being used that means prediXcan is not able to correctly run.
  
  One issue could be with assebling  `--on_the_fly_mapping METADATA \ `
  The inputed parameter specifies a format string to be used when building a variant id from     its liftover coordinates and alleles. Then these ids will be matched to the ids in the model.  
  If the genotype file you're using is imputed, also check the whether it was successful and check the header of your vcf genotype file. Check the intersection of variants in the model and genotype data. Model files are sqlite databases, here is a [link](https://github.com/hakyimlab/PrediXcan/blob/master/Software/query-db.Rmd) on how to inspect the models.
  

  `--vcf_mode genotyped` is the best practice, if your variants are code as 0/1 or 0|0 
  
  Another solution is to use elastic net models. Elastic Net models use a reduced set of about 200000 variants from the HapMap EUR track. These are fairly common and might have a good overlap with the variants


3) Ran PrediXcan and returned a p-value of zero
A p-value of zero should be interpreted as an extremely small positive value. It is also accpetable to have a p-vaue of zero and is a result of numeric precision. The numerical implementation of numpy/scipy on python and norm in R can't compute survival function at this zscore. 
One way to get around this is to use zscores. When using any of the softwares (S-PrediXcan or PrediXcan) will also provide zscores. You can calculate the p-value using the zscore.
For example, if you have a zscore of 30, you can find the p-value using this command in R

`Zscore = 30`
`pnorm(-abs(Zscore) , log.p = TRUE)`


4) Models gives all 0 for individual level gene expression
Having all 0's in prediction means that PrediXcan wasn't able to match the model's variants to the genotypes' variants. A common cause for this is that the models and genotypes have different forms (hg19 vs hg38). In that case, `--liftover` would be required. 


Overall, the best practices for using PrediXcan is to check if using the appropriate flags and check your models and genotype data. A tutorial for using PrediXcan is linked [here](https://github.com/hakyimlab/MetaXcan/wiki/Individual-level-PrediXcan:-introduction,-tutorials-and-manual). 