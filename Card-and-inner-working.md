### Basic Prerequisites
It is require that you know at least the basic of c# programming and tmodloader code

***
Card item is a stats increases item

Can be get from :
- Transmuting weapons/accessories using Transmutation Tablet
- Obtaining card packet

Card have 4 tiers ( a card can't never have a tier lower than 1 ) with each tier slightly increases how good a card is.
However there are special exception to this

For how many tier a card have, the more stats they can increases ( with max out at 5 ), a card will never have contain duplicate stats increases, the code that responsible for this can be found [here.] (https://github.com/LowQualityTrashXinim/BossRush/blob/master/Contents/Items/Card/CardUI.cs#L108)

If your stats increases is one of the following :
`ChestLootDropIncrease`
`MaxMinion`
`MaxSentry`
`Defense`
`MaxHP`
`MaxMana`
`CritChance`
`RegenHP`
`RegenMana`
`ChestLootDropIncrease`
Then the calculation that will take place will take a random number range from 1 to 3 and then multiply it if it have any

_Stats number = Main.rand.Next(1, 4) * multi_

There also another exception to this calculation, if the following stats increases is 
`ChestLootDropIncrease`
`MaxMinion`
`MaxSentry`
Then the calculation that will take place will instead be 
_Stats number = Main.rand.Next(1, 4) / 2 * multi_

And in the case where Stats number = 0 then it will do addition with the multiply number ( which the multiply number will never be 0 ) 

If there are no exception met then this will be calculation take place 

if your card tier is 1 then 
=> _Stats number = Main.rand.Next(1, 4) * multi * 0.01_

if your card tier is 2 then 
=> _Stats number = (Main.rand.Next(1, 4) + Main.rand.Next(1,3) + 1) * multi * 0.01_

if your card tier is 3 then 
=> _Stats number = (Main.rand.Next(1, 4) + Main.rand.Next(2,5) + 1) * multi * 0.01_

if your card tier is 4 then 
=> _Stats number = (Main.rand.Next(1, 4) + Main.rand.Next(4,7) + 1) * multi * 0.01_

if your card have higher tier then
=> _Stats number = (Main.rand.Next(1, 4) + Main.rand.Next(1, 11 + PostTierModify)) * multi * 0.01_ 

Note : PostTierModify is the real tier of your card and all of the value above get rounded to 2 digit float number

The code that responsible for all the calculation can be found [here.]
(https://github.com/LowQualityTrashXinim/BossRush/blob/master/Contents/Items/Card/CardUI.cs#L76)

The process of adding stats and calculating stats will goes as following :
Check Card Tier if > 0 => Modify card Tier => Create 3 options 
During creating 3 option, Roll a rng number to add bad stats => Add stats increases and stats increases number => finishing and cleaning up and repeat until all 3 options are all created