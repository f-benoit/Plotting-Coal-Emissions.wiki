
This small project is the final assignment from the coursera data science specialization (exploratory-data-analysis) course offered by Johns Hopkins University
```r
#read the data
NEI <- readRDS("summarySCC_PM25.rds")
SCC <- readRDS("Source_Classification_Code.rds")

#1
totEmissions <- aggregate(Emissions ~ year,NEI, sum)
barplot(
  totEmissions$Emissions,
  names.arg=totEmissions$year,
  xlab="Year",
  ylab="PM2.5 Emissions",
  col= "red",
  main="Total PM2.5 Emissions in U.S"
)
dev.copy(png, file="plot1.png", width=800, height=600)
dev.off()  
'''
![](https://github.com/f-benoit/Plotting-Coal-Emissions/blob/master/plot1.png)