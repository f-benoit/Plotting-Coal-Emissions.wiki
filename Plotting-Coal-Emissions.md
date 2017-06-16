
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
```
![](https://github.com/f-benoit/Plotting-Coal-Emissions/blob/master/plot1.png)

```r
#2
totEmBaltimore <- aggregate(Emissions ~ year,NEI[NEI$fips=="24510",], sum)
barplot(
  totEmBaltimore$Emissions,
  names.arg=totEmBaltimore$year,
  xlab="Year",
  ylab="PM2.5 Emissions",
  col= "red",
  main="Total PM2.5 Emissions in Baltimore"
)
dev.copy(png, file="plot2.png", width=800, height=600)
dev.off()  
```
![](https://github.com/f-benoit/Plotting-Coal-Emissions/blob/master/plot2.png)

```r

#3
totEmBaltimore <- aggregate(Emissions ~ year + type,NEI[NEI$fips=="24510",], sum)
ggplot(data=totEmBaltimore,
       aes(x=year, y=Emissions, colour=type)) +
  geom_line(size=1) + 
   geom_point(size=3) +
  ggtitle("Total PM2.5 Emissions by Year and Type in Baltimore") +
  theme_bw() +
  theme(plot.title = element_text(hjust = 0.5))
  ggsave("plot3.png")  


ggplot(totEmBaltimore,aes(factor(year),Emissions,fill=type)) +
  geom_bar(stat="identity") +
  facet_grid(.~type) + 
  labs(x="Year", y="Total Emission") + 
  labs(title=expression("Total PM2.5 Emissions by Year and Type in Baltimore"))+
  theme_bw() +
  theme(plot.title = element_text(hjust = 0.5))
ggsave("plot3_otherversion.png")  
```
![](https://github.com/f-benoit/Plotting-Coal-Emissions/blob/master/plot3.png)
![](https://github.com/f-benoit/Plotting-Coal-Emissions/blob/master/plot3_otherversion.png)
```r

#Find all coal combustion-related sources
coalRow <- grep("coal", SCC$EI.Sector, ignore.case=TRUE)
coalRelated <-SCC[coalRow,"SCC"]
emFromCoal<-NEI[NEI$SCC %in% coalRelated,]
totEmCoal <- aggregate(Emissions ~ year ,emFromCoal, sum)

ggplot(data=totEmCoal,
       aes(x=year, y=Emissions)) +
  geom_line(size=1) + 
  geom_point(size=3) +
  ggtitle("Total Coal Emissions by Year") +
  theme_bw() +
  theme(plot.title = element_text(hjust = 0.5))
ggsave("plot4.png")  
```
![](https://github.com/f-benoit/Plotting-Coal-Emissions/blob/master/plot4.png)

```r

vehicleRow<- grep("Vehicle", SCC$EI.Sector, ignore.case = TRUE)
vehicleRelated<-SCC[vehicleRow,"SCC"]
emFromBaltVehicles<-NEI[NEI$SCC %in% vehicleRelated & NEI$fips=="24510",]
totEmBaltVehicles <- aggregate(Emissions ~ year ,emFromBaltVehicles, sum)

ggplot(data=totEmBaltVehicles,
       aes(x=year, y=Emissions)) +
  geom_line(size=1) + 
  geom_point(size=3) +
  ggtitle("Total Vehicles Emissions by Year") +
  theme_bw() +
  theme(plot.title = element_text(hjust = 0.5))
ggsave("plot5.png")  
```
![](https://github.com/f-benoit/Plotting-Coal-Emissions/blob/master/plot5.png)

```r

#6
emFromBaltLAVehicles<- NEI[NEI$SCC %in% vehicleRelated & NEI$fips %in% c("24510","06037"),]
totEmBaltLAVehicles <- aggregate(Emissions ~ year + fips ,emFromBaltLAVehicles, sum)
totEmBaltLAVehicles <- rename(totEmBaltLAVehicles, c("fips"="City"))
totEmBaltLAVehicles$City <- factor(totEmBaltLAVehicles$City, levels=c( "24510","06037"), labels=c( "Baltimore","Los Angeles"))
ggplot(data=totEmBaltLAVehicles,
       aes(x=year, y=Emissions,col=City)) +
  geom_line(size=1) + 
  geom_point(size=3) +
  ggtitle("Total Vehicles Emissions by Year in Baltiimore & LA") +
  theme_bw() +
  theme(plot.title = element_text(hjust = 0.5))
ggsave("plot6.png")  
```
![](https://github.com/f-benoit/Plotting-Coal-Emissions/blob/master/plot6.png)
