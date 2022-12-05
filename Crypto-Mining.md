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

The top includes details such as the exchange rate and wallet, which determines how much crypto the station owns and how many NT credits each is worth. Work Units Required describes how much mining effort is required for the next payout. Totals are available, and the market volatility represents how likely it is that a crypto event will occur. These events can shake up the market and are key to huge payouts. The history section is updated once a minute and shows how much progress was mined each minute, how much crypto was paid out, and how the exchange rate is changing. The numbers on the legend describe the value at the top of the chart for scale.

### Cashing Out

Crypto earned must be exchanged to credits to be useful to the crew. Any head of staff may perform a cash out, which will convert the *entire* wallet amount at the current exchange rate. Will you make early cash outs to fund further mining, or wait for a huge market boom? Be careful, the market will only boom so many times in one shift- you might miss your chance and your coin will become worthless!

![cashing out for big stonks](https://user-images.githubusercontent.com/6422050/205456457-d740014f-8e6b-4fa7-9d95-c0cc5c334fa3.png)

## Upgrading

You've constructed some rigs but they're getting nowhere. What now? Shove a bunch of graphics cards in! Graphics cards will release after certain mining thresholds have been met, and are available for purchase from cargo. Cards can get kinda spendy, but they're vastly more efficient than individual empty rigs. Cards will increase the power consumption of a rig which will increase performance, and each rig can hold up to 4 cards. Whenever a new card is released, you'll want to sink some money into upgrading your rigs. Progress required for payouts increases each time and weaker equipment just won't cut it eventually.

### Graphics cards

* Basic graphics card
  * Unlocked immediately (at first event, may take a few minutes after turning on rigs)
  * 1000 credits
  * 2x power rating
* Intermediate graphics card
  * Unlocked at 50,000 mining progress
  * 2000 credits
  * 5x power rating
* Advanced graphics card
  * Unlocked at 150,000 mining progress
  * 4000 credits
  * 8x power rating
* Experimental graphics card
  * Unlocked at 400,000 mining progress
  * 6000 credits
  * 12x power rating

## Optimizing performance

### Atmospherics

To take your mining to the next level, you're going to need to cool the rigs. Rigs operate most efficiently at near-absolute-zero temperatures, and even cooling them halfway there will help a lot. Inspecting your rig with a gas analyzer will tell you the temperature of the rig along with other useful information. Freon present in the air will provide an extra bonus to production rates and can help get your rigs to a colder temperature.

### Coolants

Additionally, rigs are fitted with liquid cooling systems that will help get more heat out of the rigs and into the environment. There are a variety of valid coolants, which will be slowly consumed while the rig is operating. Coolants make a huge difference, but even if you can't get help from chem you can throw in some plain water for a significant difference.

* Water: 0.1 bonus
* Cryostylane: 0.5 bonus
* Super Coolant: 1.0 bonus

Super Coolant is a new chem that can be created from cryostylane and hollow water (from lavaland), with bluespace dust as a catalyst.

![coolant readout on a rig](https://user-images.githubusercontent.com/6422050/205456441-ba242734-3e4c-4886-975d-691f9809513b.png)

### Calculation details

The mining progress calculation is as follows:

* ideal temperature = (cosmic microwave background) 3 Kelvin-ish
* temperature index [0ish, 2.2ish] = `(ideal temp / abs(current temp - ideal temp)) ^ 0.2`; so it is 1 when you're 50 degrees from ideal, slowly shrinks above that temp and quickly grows below it
* power consumed = `base 500W * cards' power ratings * temperature index`; at low temps rigs use extra power for more performance
* dissipation index/coolant factor [0.1, 1.1] = `0.1 + sum of coolants: reagent amount / total volume * coolant purity * coolant multiplier`; better purer coolants = bigger number, also don't dilute with unrelated chems
* dissipated heat = `power consumed * coolant factor`; this is how much heat we release into the air. unreleased heat impairs performance significantly
* freon bonus [0, 0.5] = `min(freon content / 100 moles * 0.5, 0.5)`; bonus factor for freon up to 100 moles
* freon consumed = `1 mole * freon bonus`; can't just make a can and forget
* progress = `dissipated heat * (1 + freon bonus)`