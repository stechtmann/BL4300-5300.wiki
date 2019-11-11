

# Plotting

### Use dplyr in tidyverse to add a column indicating significance.
```{R}
res=mutate(res,significance=ifelse(padj<0.05,"Significant","Non-significant"))
```
### Make a basic XY scatter plot with Log2FoldChange as the x-axis and adjusted p-value as the y-axis using ggplot
```{R}
ggplot(res)+
  geom_point(aes(x=log2FoldChange, y=padj))
```
- add color for significance
- change to a line plot
- flip the axis

### Volcano plot

```{R}
ggplot(res) +
  geom_point(aes(x=log2FoldChange, y=-log10(padj), colour=significance)) +
  ggtitle("Mov10 overexpression") +
  xlab("log2 fold change") + 
  ylab("-log10 adjusted p-value") +
  #scale_y_continuous(limits = c(0,50)) +
  theme(legend.position = "none",
        plot.title = element_text(size = rel(1.5), hjust = 0.5),
        axis.title = element_text(size = rel(1.25)))  +
  theme_bw()
```

### Plot expression of a particular gene

DESeq has a basic plotting function `plotCounts` which allows you to plot the expression of a particular gene
```{R}
plotCounts(dds, gene="INSERTrowID", intgroup="dex")
```

You can return the raw data for this gene by adding `returnData=TRUE`
```{R}
plotCounts(dds, gene="INSERTrowID", intgroup="dex", returnData=TRUE)
```

This is not the prettiest plot.  Using ggplot2 you have much greater control over what is plotted and make many different types of plots
```{R}
plotCounts(dds, gene="INSERTrowID", intgroup="dex", returnData=TRUE) %>%
  ggplot(aes(dex,count))+
  geom_boxplot()
```

Example plot Final plot
```{R}
plotCounts(dds, gene="INSERTrowID", intgroup="dex", returnData=TRUE) %>%
  ggplot(aes(dex,count))+
  geom_boxplot(aes(fill=dex))+
  scale_y_log10() + 
  ggtitle("INSERT GENE NAME") 
```


### More fun with plotting PCA

Before plotting a PCA you must transform your count data:  Log transformation is often a common transformation to prepare data for PCA.

```{R}
rld=rlog(dds)
```
This is a basic PCA command
```{R}
plotPCA(rld, intgroup = "dex")
```
To have more control of of the plot you can extract the needed information  

This command extracts the PCA coordinates
```{R}
pcaData <- plotPCA(rld, intgroup=c("dex"), returnData=TRUE)
```
This command extracts the percent variance explained by each axis
```{R}
percentVar <- round(100 * attr(pcaData, "percentVar"))
```

This takes that data and uses ggplot to make a prettier plot
```{R}
ggplot(pcaData, aes(PC1, PC2, color=dex, shape=dex)) +
  geom_point(size=3) +
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) + 
  coord_fixed()+
  theme_bw()
```

