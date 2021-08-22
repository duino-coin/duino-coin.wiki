### **Q:** Why favor low-powered devices?
**A:** We all live on the same planet. I didn't like the idea of creating something that's taking hundreds of terawatts of power as a whole when I can create something eco-friendly.

##

### **Q:** Which Arduino board is the best for mining?

**A:** Most Arduinos (Uno, Pro Mini, Nano) use the same Atmega 328p chip so they have the same performance (about 196 H/s - 10 DUCO/day).<br>
Boards using the Atmega 16u2 (and similar) chips should also have the same hashrate so you should just choose a board that fits your likings.<br>
The exception to this rule is Arduino DUE, Zero and MKR, because they're ARM based they have their own difficulty - support for them is still experimental.

##

### ~~**Q:** Really? An Arduino board makes more DUCO a day than a threadripper CPU?~~

~~**A:** It may sound weird at first, but if you've read the Whitepaper, you should know we use the original "Kolka system" which is a series of many security steps, reward multipliers and other factors which make the earnings only profitable for low-power devices. That's the whole point of this coin - energy efficient mining. You can learn more about it at the [Kolka system documentation](https://github.com/revoxhere/duino-coin/wiki/Kolka-system) - not ready yet!.~~

Rewards are being changed to logarythmical and this is currently not the case.

##

### **Q:** What is the difference between DUCO-S1 and XXHASH?

**A:** DUCO-S1 is the original Duino-Coin algorithm based on SHA1 cryptographic function, it relies on the CPU to perform the calculations.<br>
Recently we've introduced multi-algo to the Duino-Coin chain. Since we like doing new things in the world instead of copying others, we've chosen XXHASH as an interesting algorithm to implement as it relies on the speed of RAM. You can read more about it on the [official website](https://cyan4973.github.io/xxHash/).<br>
Summing up, **DUCO-S1 = CPU Mining**, **XXHASH = RAM + CPU mining**.<br>
Which one should you chose? It all depends on your equipment.

##

### **Q:** Why use SHA1?

**A:** It's a non-vectorizable cryptographic function that can be relatively easily implemented on almost every device, which is important for making the mining as accessible as possible.<br>
With the way Duino-Coin uses this algorithm, there are no concerns of "breaking" the chain by someone as solving the DUCO-S1 job is **always** faster than brute-forcing the SHA1 - the Kolka system makes sure it's always the case.<br>

##

### **Q:** What about GPU mining?

**A:** GPU mining is possible (an official miner is in the works) but it's even less profitable than mining with a proverbial threadripper mentioned above. Why?<br>
Firstly, DUCO-S1 (implementation of SHA1 Duino-Coin uses) is non-vectorizable by it's nature (unlike SHA256 used in Bitcoin), thus mining with GPU will use a significant portion of CPU and the speed won't be as good as you may expect. SHA1 message is also too short to be easily split onto the relatively big PCI bus to perform a lot of work on.<br>
Second thing is the Kolka system which will give the miner an enormously high difficulty to solve (the share will take a long time to be found).

##

### **Q:** Is Duino-Coin a blockchain project?

**A:** Duino-Coin uses hashchain which is a variant of blockchain, where blocks represent pure hashes.<br>
Each jobs are connected to each other as current hash will be used for creating the new - future - one.<br>
These hashes are also used as identifiers for transactions, which can store information similarly to a conventional blockchain.<br>
The blocks and transactions are publicly available and can be seen at the [explorer](https://explorer.duinocoin.com).

##

### **Q:** From what is Duino-Coin forked from?

**A:** Duino-Coin is a fully original project.

##

### **Q:** I think the idea is flawed. What is the point?

**A:** If it was flawed we certainly wouldn't be going strong for almost 2 years by now and wouldn't have gathered such a big community, spent weeks on programming, received help from so many people, got listed on exchanges, made partnerships with other coins and showed a middle finger to all the haters who didn't believe in us at the beginning.<br>
About the "what's the point" question - same as in mining Bitcoin or any other crypto - it's capitalism - you get paid for the work done.

##

### **Q:** Why is everything so easily accessible and just pleasant to set-up?

**A:** When I was starting out in the crypto world I was literally disgusted by how all the stuff was unclear, scattered across different webpages and full of errors and problems to just get things working. When I got the idea of creating DUCO, my goal was simple: make everything as easy as possible. Money should be for everyone, not just for a few nerds that happen to know how to solve that compilation error.

##

### **Q:** Can I create a mining farm with ESP boards or Arduinos?

**A:** Yes and no (Yesn't!). Since introduction of Kolka system V4, each miner earns a bit less than the previous one to prevent that. Why? It's the best compromise for having small and big miners on the network. Here's a table for the earnings after being affected by Kolka (may be adjusted a bit in the future):

| Worker        | worker earnings (AVR) | worker earnings (PC) |
| :------------ |:----------------------| :--------------------|
| 1             | 100%                  | 100%                 |
| 2             | 96%                   | 80%                  |
| 3             | 92%                   | 64%                  |
| 4             | 88%                   | 51%                  |
| 5             | 84%                   | 40%                  |
| 6             | 81%                   | 33%                  |
| 7             | 75%                   | 26%                  |
| n             | 96% of n-1 earnings   | 80% of n-1 earnings  |

Does that mean more miners = more earnigs? No, just lower efficiency of them. 

##

### **Q:** Can I get rich by mining DUCO?

**A:** Probably not, for sure not instantly. If you intend on making money - get some DUCO and hold it. If you don't want to wait - spend some time on mining. You can instantly convert DUCO to other coin (minding the various exchange rates) and do what you want with it.

##

### **Q:** Is DUCO mining profitable?

**A:** Depends on what you're looking for. If you are searching for a project which is fun, want to be a part of the awesome community in which you will learn something and in the meantime earn some crypto - definitely yes.<br>
If you're looking for a project where you can make a lot of money: definitely not now.<br>
DUCO mining is profitable but only with low-powered devices. If you have a powerful device you can mine any other coin out there.

##

### **Q:** Can Duino-Coin get listed on tip.cc?
**A:** Tip.cc doesn't list centralized coins:

![](https://cdn.discordapp.com/attachments/824322928010723378/839868171530797087/unknown.png)

### **Q:** Why is PC mining not working?
**A:** It is **temporarily** disabled to reduce the main server load. It will be enabled again after pools (more than 3 days from June 9th). We thank you for your patience!

##

### **Q:** Can we list ETH, DOGE, or LTC on the exchange?
**A:** We would love to, but these coins have high fees which requires us to have lots of the coin. We don't have so much money to provide fees and list these coins. Thanks for understanding.

##

### **Q:** Can we list a low fee coin like banano or raven?
**A:** We can list it if you provide us liquidity. Such as, 1000 BANANO, 500 RAVEN, or some amounts like that. If you would like to donate, you can go to the [donate](https://duinocoin.com/donate) section of the main page. Thanks!

##
More Q&As will be added soon. You can suggest things to add on our [Discord server](https://discord.gg/kvBkccy).