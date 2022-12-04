NOTE there is no real crypto mining occurring, we are not using your computers to make real money.

![mining rigs in action](https://user-images.githubusercontent.com/6422050/200231468-d4300aa2-a54d-4a7e-97dc-5a5f1e2411f9.png)

Cryptocurrency mining is an optional way for engineering (or anyone) to convert excess electrical power to credits. Mining rigs can be researched early on and built from engineering lathe. Rigs can be constructed with a beaker, wire, and a literal pickaxe. Beaker size determines how much liquid coolant the rig can hold.

Simply bolt the mining rig down in a desired location and click it to turn it on. The lights will turn on and the machine will quietly begin "hashing" on the blockchain. After enough power has been spent, the blockchain will be computed and the machine will announce the payout.

Payouts will go to a shared wallet and must be cashed out for credits (to the cargo budget only currently). The exchange rate will vary over time and be affected by events. Pick the best time to convert your hard-earned coin to credits. Any head of staff can perform the exchange. Crypto payouts start at 800 to 1,200 credits. The first payout requires 10,000 work units and will increase by 1% multiplicatively. Thus each payout takes longer. Optimize your rigs to earn payouts quickly!

To simulate the real crypto experience, the market will crash and boom as the shift progresses. These events increase or decrease the exchange rate by a random factor, and will not occur unless people are doing some crypto mining that shift. Events will also occur at certain thresholds to release new graphics cards for purchase. Upgrading your cards will be key to earning big stonks on the market.

Additionally the mining rigs generate heat. Their performance scales with their heat, lower is better. They will spark and potentially explode when overheating. Keep them somewhere safe (or not). Liquid coolant can be inserted into rigs to dramatically improve performance at the cost of more heat production. Valid coolants are:

* Water, 0.1 bonus
* Cryostylane, 0.5 bonus
* Super Coolant, 1.0 bonus

Super coolant can be created by combining cryostylane and hollow water with bluespace dust as a catalyst. Cooperate with miners and chemists to hook you up with the good stuff. Coolant is consumed at a slow rate and will need refilled eventually. An additional bonus is provided for using freon to cool the rigs.

The progress calculation is as follows:

* ideal temperature = (cosmic microwave background) 3 Kelvin-ish
* temperature index [0ish, 2.2ish] = `(ideal temp / abs(current temp - ideal temp)) ^ 0.2`; so it is 1 when you're 50 degrees from ideal, slowly shrinks above that temp and quickly grows below it
* power consumed = `base 500W * cards' power ratings * temperature index`; at low temps rigs use extra power for more performance
* dissipation index/coolant factor [0.1, 1.1] = `0.1 + sum of coolants: reagent amount / total volume * coolant purity * coolant multiplier`; better purer coolants = bigger number, also don't dilute with unrelated chems
* dissipated heat = `power consumed * coolant factor`; this is how much heat we release into the air. unreleased heat impairs performance significantly
* freon bonus [0, 0.5] = `min(freon content / 100 moles * 0.5, 0.5)`; bonus factor for freon up to 100 moles
* freon consumed = `1 mole * freon bonus`; can't just make a can and forget
* progress = `dissipated heat * (1 + freon bonus)`

Some of these factors can be seen by using a multitool or gas analyzer on the rig. There is also a NtOS app available on your tablets that displays useful information about the currency.