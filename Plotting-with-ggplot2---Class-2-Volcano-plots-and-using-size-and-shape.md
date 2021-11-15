# Class Notes
-  Differential Expression Activity
- Tidyverse
- Plotting with ggplot

# In class Exercise
## Access your libraries
```{R}
library(readr)
library(tidyverse)
library(DESeq2)
```
## Rerun all of the DESeq analysis if you need files to use.

### Note on saving processed data.

#### Saving files as `.RDS` objects
`.RDS` objects are R data objects that can be saved, shared, and imported.

```{R}
saveRDS(res.df.labeled,"res.df.labeled.RDS")
```
To reimport the RDS object
```{R}
res.df.labeled<-readRDS("res.df.labeled.RDS")
```
#### Saving objects as text files
You can also save objects as `.csv`, `.tsv`, or `.txt` files
```{R}
write_csv(res.df.labeled,"res.df.labeled.csv")
write_tsv(res.df.labeled,"res.df.labeled.tsv")
```

## Making Volcano Plots

A volcano plot is a representation of which genes are up and down regulated and how up and down regulated they are.  

Let's start with a very simple plot.  Let's plot log fold change on x axis and p-value on the y axis

To allow us to label points we're going to use the `res.df.labeled` object

```{R}
ggplot(res.df.labeled)+
  geom_point(aes(x=log2FoldChange, y=padj,color=significance))
```

The problem with this is that some of the very significant genes have very low p-values which get merged together at the very bottom of this plot.

If we take the log of the adjusted p-values, it will convert those very small numbers to very big negative numbers. Therefore, if we take the negative log we can convert those highly significant p-values into very large positive numbers.  This is a volcano plot.

```{R}
ggplot(res.df.labeled)+
  geom_point(aes(x=log2FoldChange, y=-log10(padj),color=significance))
```

Let's add some labels and title.
```{R}
ggplot(res.df.labeled)+
  geom_point(aes(x=log2FoldChange, y=-log10(padj),color=significance))+
  ggtitle("Normal gravity versus Three times gravity") +
  xlab("log2 fold change") + 
  ylab("-log10 adjusted p-value") 
```

Now to make things a little clearer let's draw dashed lines where we are calling significant genes - adjusted p-values of less than 0.05 (which is -log10(0.05) = 1.3) and log2FoldChange of less than -2 or greater than 2.

```{R}
ggplot(res.df.labeled) +
  geom_point(aes(x=log2FoldChange, y=-log10(padj), colour=significance)) +
  ggtitle("Three-times gravity versus normal gravity") +
  xlab("log2 fold change") + 
  ylab("-log10 adjusted p-value") +
  scale_fill_manual(values=c("blue", "orange", "red"))+
  geom_hline(yintercept = 1.3, colour="#990000", linetype="dashed") + geom_vline(xintercept = 2, colour="#990000", linetype="dashed") + geom_vline(xintercept = -2, colour="#990000", linetype="dashed")
```

Finally we can add a theme to the plot to make things look pretty

```{R}
ggplot(res.df.labeled) +
  geom_point(aes(x=log2FoldChange, y=-log10(padj), colour=significance)) +
  ggtitle("Three-times gravity versus normal gravity") +
  xlab("log2 fold change") + 
  ylab("-log10 adjusted p-value") +
  scale_fill_manual(values=c("blue", "orange", "red"))+
  geom_hline(yintercept = 1.3, colour="#990000", linetype="dashed") + geom_vline(xintercept = 2, colour="#990000", linetype="dashed") + geom_vline(xintercept = -2, colour="#990000", linetype="dashed")+
  theme_bw()
```

# Group activity 

Make the following plots as a group

1. A volcano plot with shapes representing the significance category.  
2. A volcano plot with the size being proportional to the `baseMean`  
3. A volcano plot with the color being proportional to the `baseMean`  
4. An MA plot with the size of the points proportional to the -log10(padj).
