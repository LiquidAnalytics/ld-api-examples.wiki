#InfoCard Configuration
##Description/Overview
1. This is the specification for the Configuration of InfoCards.
2. An InfoCard Is always found in a [[Card]] with a label in the bottom and an image in the background of that InfoCard.

##Basic Information about InfoCard
1. An InfoCard looks like the example shown below.
<img src="https://raw.githubusercontent.com/wiki/LiquidAnalytics/ld-api-examples/images/InfoCard1.png" width="300">
2. Touching on an InfoCard you can either go to a [[Card]], [[DataGrid]] or a [[Pivot Report]].
3. The user can change the background Image the label on the InfoCard but not the font Style and Font Color.

##Steps To Configure InfoCard
1. LiquidInsightPop with liquidInsightPopType should be “InfoCard”
2. InfoCard
  1. insightPopId, and actionInsightPopId same as liquidInsightPop item.
  2. Title is a [[statement]].

##Some common mistakes related to InfoCard
###Could not see InfoCard
1. Then go to MC and do Send To Device on the InfoCard item
2. Or the LiquidInsightPop Item for that InfoCard does not exist. 

###Blank InfoCard
1. If you see a blank InfoCard like shown below. That indicates the associated InfoCard is not Created. 

   <img src="https://raw.githubusercontent.com/wiki/LiquidAnalytics/ld-api-examples/images/InfoCard2.png" width="300">

###Unable to find InsightPop Item
1. Clicking on an InfoCard gives the error shown below indicates that Either the Card/DataGrid/Pivot Report does not exist or one has misspelled it while configuring InfoCard.So check The InsightPopId of the dataGrid, actionInsightPopId of LiquidInsightPop, and actionInsightPopId of InfoCard.
<img src="https://raw.githubusercontent.com/wiki/LiquidAnalytics/ld-api-examples/images/InfoCard3.png" width="300">
