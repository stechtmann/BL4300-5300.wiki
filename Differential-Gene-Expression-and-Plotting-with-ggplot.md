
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
## Join the annotations with results file
```{R}
res.df.labeled<-rownames_to_column(res.df.labeled)%>%
  inner_join(annotation, by=c("rowname"="GeneID"))
```
`res.df.labeled<-` - overwrite the res.df.labeled object  
`rownames_to_column(res.df.labeled)` - open up `res.df.labeled` and add another column called `rowname` to the file that is filled with the   rownames from the original `res.df.labeled` file.  
`%>%` - pipe that data to the next command.  
`inner_join()` - join two data frames together based on data in the input file.  
`annotation` - join the data in `res.df.labeled` with the data in `annotation`  
`by=c("rowname"="GeneID")` - Join the data in the `rowname` column of `res.df.labled` and the `GeneID` column in `annotation`.  


# Plotting

## Basic plotting

DESeq has a basic plotting function `plotCounts` which allows you to plot the expression of a particular gene

```{R}
plotCounts(dds, gene="INSERTrowID", intgroup="dex")
```
In this command the `"InsertrowID" should be replaced with the gene ID.  For example if we wanted to plot the expression of the gene `lox` the command would be

```{R}
plotCounts(dds, gene="lox", intgroup="dex")
```

You can return the raw data for this gene by adding `returnData=TRUE`
```{R}
plotCounts(dds, gene="lox", intgroup="dex", returnData=TRUE)
```

This is not the prettiest plot.  Using ggplot2 you have much greater control over what is plotted and make many different types of plots

Example plot
```{R}
plotCounts(dds, gene="lox", intgroup="dex", returnData=TRUE) %>%
  ggplot(aes(x=dex, y=count))+
  geom_boxplot(aes(fill=dex))+
  scale_y_log10() + 
  ggtitle("Expression of lox") 
```
Logic of this command.

`plotCounts(dds, gene="lox", intgroup="dex", returnData=TRUE) %>%` - Extract the raw counts and pipe to `ggplot`  
`ggplot(aes(x=dex, y=count))` - create a plot with `dex` as the x value and `count` as the y value
`+` - send that data to the next line
`geom_boxplot(aes(fill=dex))+` - create a box plot with the boxes filled with a color that corresponds to the values in the `dex` column
`scale_y_log10() +` - scale the y axis so that it's on a log scale
`ggtitle("Expression of lox")` - Add a title to the figure

**Figure out which of the genes is the most significantly different and make a box plot**

## Add another layer to the box plot

We can add the points on top of the box plot with another layer with the `geom_point()+` line
```{R}
plotCounts(dds, gene="lox", intgroup="dex", returnData=TRUE) %>%
  ggplot(aes(x=dex, y=count))+
  geom_boxplot(aes(fill=dex))+
  geom_point()+
  scale_y_log10() + 
  ggtitle("expression of lox") 
```

## More fun with plotting PCA

Before plotting a PCA you must transform your count data:  Log transformation is often a common transformation to prepare data for PCA.

```{R}
rld=rlog(dds)
```
This is a basic PCA command
```{R}
plotPCA(rld, intgroup = "dex")
```
To have more control of of the plot you can extract the needed information  


## Plotting an MA

MA plots are used to show if the most highly expressed genes are the most significantly different.  This is a blot of baseMean on the x-axis and log2fold change on the y-axis.

```{R}
ggplot(res.df.labeled)+
  geom_point(aes(x=baseMean, y=log2FoldChange))
```

We can also add colors to this using the significance column of our dataframe
```{R}
ggplot(res.df.labeled)+
  geom_point(aes(x=baseMean, y=log2FoldChange,color=significance))
```

## Plotting a Volcano Plot using ggplot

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