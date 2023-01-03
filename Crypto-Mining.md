NOTE there is no real crypto mining occurring, we are not using your computers to make real money.

![mining rigs in action](https://user-images.githubusercontent.com/6422050/200231468-d4300aa2-a54d-4a7e-97dc-5a5f1e2411f9.png)

## Introduction

Cryptocurrency mining is an optional way for engineering to convert excess electrical power to credits. The process can be started early in a shift but will require a lot of power and resources to operate at peak performance. Collaborate with Cargo, Mining, and Chemistry to optimize your setup and make huge stonks on the market!

Crypto mining is still being fine-tuned and balanced, feedback appreciated on the discord.

## Unlocking and construction

Crypto starts with mining rigs, which are unlocked early from the Industrial Engineering tech. Rigs can be printed from Engineering lathes and operate on their own, but you won't make it big without upgrading them. Rigs are built from machine frames using the circuit board, 5 cable coil, a pickaxe (haha), and a beaker. The beaker quality will determine how much liquid coolant the rig can hold. Once constructed, drag it to a desired location and touch it to turn on. Rigs will work on mining coin as long as their little lights are blinking. You can start off with some empty rigs sitting around, and slowly upgrade them as the shift progresses.

![crypto rigs in tech web](https://user-images.githubusercontent.com/6422050/204168206-348a9730-c061-48dd-962a-ebfa0a34b878.png)

## Monitoring the market

An app is available on NtOS devices such as your PDA called Crypto Assistant. This app is available to all crew and provides a useful display of the market performance and tracks the history of mining power contributions. Checking the app now and then will be key to running a smooth crypto venture.

![crypto app showing details and graphs](https://cdn.discordapp.com/attachments/1040274332758327307/1048342026707537950/image.png)

The top includes details such as the exchange rate and wallet, which determines how much crypto the station owns and how many NT credits each is worth. Work Units Required describes how much mining effort is required for the next payout. Totals are available, and the market volatility represents how likely it is that a crypto event will occur. These events can shake up the market and are key to huge payouts. The history section is updated once a minute and shows how much progress was mined each minute, how much crypto was paid out, and how the exchange rate is changing. The numbers on the legend describe the value at the top of the chart for scale. The rigs section lists active mining rigs and their live performance.

### Cashing Out

Crypto earned must be exchanged to credits to be useful to the crew. Any head of staff may perform a cash out, which will convert the *entire* wallet amount at the current exchange rate. Will you make early cash outs to fund further mining, or wait for a huge market boom? Be careful, the market will only boom so many times in one shift- you might miss your chance and your coin will become worthless!

![cashing out for big stonks](https://user-images.githubusercontent.com/6422050/205456457-d740014f-8e6b-4fa7-9d95-c0cc5c334fa3.png)

## Upgrading

You've constructed some rigs but they're getting nowhere. What now? Shove a bunch of graphics cards in! Graphics cards will release after certain mining thresholds have been met, and are available for purchase from cargo. Cards can get kinda spendy, but they're vastly more efficient than individual empty rigs. Cards will increase the power consumption of a rig which will increase performance, and each rig can hold up to 4 cards. Whenever a new card is released, you'll want to sink some money into upgrading your rigs. Progress required for payouts increases each time and weaker equipment just won't cut it eventually.

### Graphics cards

* Basic graphics card
  * Unlocked at round start
  * 1000 credits
  * 2x power rating
  * 0x overclock
* Intermediate graphics card
  * Unlocked at 50,000 mining progress
  * 2000 credits
  * 5x power rating
  * 1.5x overclock
* Advanced graphics card
  * Unlocked at 150,000 mining progress
  * 4000 credits
  * 8x power rating
  * 4x overclock
* Experimental graphics card
  * Unlocked at 400,000 mining progress
  * 6000 credits
  * 12x power rating
  * 12x overclock

## Optimizing performance

### Atmospherics

To take your mining to the next level, you're going to need to cool the rigs. Rigs operate most efficiently below 100K, and even cooling them halfway there will help a lot. This temperature index increases the power draw, which directly increases performance. There is also a nice bonus for keeping the rig near 69K, up to double the performance. Inspecting your rig with a gas analyzer will tell you the temperature of the rig along with other useful information. Freon no longer gives a direct bonus but can still help get your rigs to a colder temperature.

### Overclocking

Graphics cards support overclocking to pump out even more coin. Each tier of card supports a different amount. When clicking on a mining rig, you will be able to set the overclock amount based on the cards present. However, overclocking requires liquid cooling to operate properly. If the overclock amount is more than the liquid coolants support, your performance will plummet.

![rig interface](https://user-images.githubusercontent.com/6422050/210204350-181a929b-6d02-4f36-aa67-0492076ba51f.png)

### Coolants

There are a variety of valid coolants, which will be slowly consumed while the rig is operating. Rigs support plumbing connections to make coolant refilling easier. The amount of overclock supported by each coolant is (at max purity):

* Water: 30%
* Cryostylane: 70%
* Super Coolant: 100%

Super Coolant is a new chem that can be created from cryostylane and hollow water (from lavaland), with bluespace dust as a catalyst.

![coolant readout on a rig](https://user-images.githubusercontent.com/6422050/205456441-ba242734-3e4c-4886-975d-691f9809513b.png)

### Calculation details

The mining progress calculation is as follows:

* base power = `1000W * (sum power rating of cards + 1)`
* coolant factor [0, 1] = `sum of coolants: reagent amount / total volume * coolant purity * coolant multiplier`; better purer coolants = bigger number, also don't dilute with unrelated chems
* optimal overclock = `max overclock * coolant factor`
* overclock penalty = `(overclock - optimal + 1000) / 1000` if overclock is greater than optimal
* temperature index [0, 2] = `(e ^ (-0.005 * (temp - 560))) / 10` above 100K or `1 + e ^ (-(((temp - 69) / 5) ^ 2))` below 100K (see graph 1)
* power consumed = `(base power + overclock) * temp index` (this is also the released heat)
* raw progress = `power consumed / overclock penalty`
* progress = `raw progress / 2 + (raw progress / 500) ^ 2` (see graph 2)

Temperature index

![temperature graph](https://user-images.githubusercontent.com/6422050/210205335-780c5748-3c57-49d2-8bf9-607cf25fc284.png)

Progress curve

![progress graph](https://user-images.githubusercontent.com/6422050/210205832-f6a17f0c-ec06-49eb-b26b-5830edbee43d.png)