# Blockchain Fundamentals

Ali Ahmed ke notes — jo kuch main ne Blockchain Fundamentals me parha hai, apne lafzon me.

## Blockchain kya hai
Blockchain ek shared register hai jis ki copy hazaron computers par hoti hai. Is register ka har page ek block hai, aur har block ke andar transactions likhi hoti hain. Ek dafa block chain me lag jaye to us ka data chup kar badla nahi ja sakta, kyun ke baaki sab computers ke paas purani copy hoti hai aur farq foran pakra jata hai. Isi liye blockchain par bharosa kisi ek bande par nahi, poore network par hota hai.

## Hash
Hash data ki fingerprint hai. Ek hi data ka hash hamesha ek jaisa ayega, lekin data me ek harf bhi badal do to hash bilkul naya ban jayega. Isi fingerprint se pata chalta hai ke data ke saath chher chhaar hui hai ya nahi. Hash se asal data wapas nahi nikala ja sakta, ye sirf ek taraf chalta hai.

## Block aur Chain
Har block ke andar pichle block ka hash rakha hota hai, aur isi tarah saare block ek zanjeer yani chain me jud jate hain. Agar koi beech wala purana block badalne ki koshish kare to us block ka hash badal jayega, agle block me rakha hash us se match nahi karega, aur poori chain toot jayegi. Chher chhaar chhupane ke liye usay wo block aur us ke baad ke saare block dobara banane padenge, jo amal me mumkin nahi.

## Double Spending
Double spending ka matlab hai ek hi paisa do dafa kharch karna, jaise ek hi note se do dukaanon par khareedari karna. Blockchain isay reject kar deta hai kyun ke har node ko pata hota hai ke ye paisa pehle hi kharch ho chuka hai aur block me likha ja chuka hai. Yahi masla hal karna Bitcoin ki sab se bari kamyabi thi.

## Wallet aur Keys
Private key ek khufiya number hai, jis ke paas ye ho paisa asal me usi ka hota hai, is liye ye kabhi kisi ko nahi deni. Public address private key se banta hai aur ye sab ko de sakte hain taake log paisa bhej sakein. Wallet ke andar coin nahi hote, wallet sirf private key rakhta hai aur transaction par sign karta hai, coin hamesha blockchain par rehte hain.

## Mempool
Mempool transactions ki waiting room hai. Jab tum transaction bhejte ho to wo foran block me nahi jati, pehle mempool me khari hoti hai. Miner ya validator wahan se transactions utha kar agle block me dalta hai. Jo transaction zyada fee deti hai, wo aam tor par pehle uthai jati hai, is liye bheed ke waqt fee badha kar transaction jaldi karwayi ja sakti hai.

## Gas
Gas Ethereum par kaam karwane ki fee hai, aur ye ETH me di jati hai. Contract ka har kaam, jaise value save karna ya hisaab karna, kuch na kuch gas leta hai. Gas is liye rakhi gayi hai taake koi network par spam na kare aur koi code hamesha ke liye chal kar network ko phansa na de. Sirf parhne wale kaam par gas nahi lagti, badlav wale kaam par lagti hai.

## Proof of Work
Proof of Work me miner ek mushkil puzzle solve karne ki daud lagate hain. Jo miner pehle puzzle solve kar le, wo agla block lagata hai aur reward leta hai. Puzzle solve karna mehnga hai, bijli aur computer ki taaqat lagti hai, lekin jawab check karna bohat asaan hai. Yahi kharcha Bitcoin ko safe rakhta hai, kyun ke hamla karne wale ko poore network se zyada taaqat chahiye hogi.

## Confirmations
Jab tumhari transaction ek block me lag jati hai to wo pehli confirmation hai. Us block ke upar jitne naye block lagte jayein, confirmations utni badhti jati hain. Zyada confirmations ka matlab hai payment zyada safe, kyun ke hamla karne wale ko tumhara block aur us ke upar lage saare block dobara banane padenge, aur ye kharcha har block ke saath badhta jata hai.

## Fork
Fork tab hota hai jab do miner taqreeban ek hi waqt me sahi block bana lein aur chain kuch dair ke liye do hison me bant jaye. Har node us branch par kaam karta hai jo usay pehle mili thi. Aakhir me jo branch lambi ho jati hai wahi jeet jati hai, aur doosri branch ke block khatam ho jate hain, un ki transactions wapas mempool me chali jati hain.

## Block Candidate aur Node ki Qismein
Block candidate wo block hai jo miner ne mempool se transactions chun kar tayyar kiya hota hai aur jis par wo puzzle solve kar raha hota hai. Puzzle solve ho jaye aur network maan le to wahi asal block ban jata hai. Node ki teen qismein parhi hain: full node har block aur transaction khud check karta hai aur kisi par bharosa nahi karta, light node sirf block header rakhta hai aur baaki maloomat full node se mangta hai, aur mining ya validator node full node ke saath saath naye block bhi banata hai.

## Merkle Tree
Block ki saari transactions ko jodi jodi me hash kiya jata hai, phir un hash ko bhi jodi jodi me hash karte jate hain, aakhir me ek hi hash reh jata hai jisay Merkle Root kehte hain. Ye poore block ki mohar hai. Agar ek bhi transaction badli jaye to us ka hash badlega, upar wali jodi badlegi, aur aakhir me Merkle Root bhi badal jayega, is liye chher chhaar foran pakri jati hai. Is ka doosra faida ye hai ke light node poora block liye baghair ek transaction ki tasdeeq kar sakta hai.

## Block Header
Block header block ki chhoti si slip hai jis me poore block ka khulasa hota hai. Is me pichle block ka hash, Merkle Root, time, nonce aur difficulty hoti hai. Nonce wo number hai jo miner puzzle solve karte hue baar baar badalta rehta hai. Miner puzzle poore block par nahi, header par solve karta hai, aur light node sirf header hi rakhta hai, isi liye wo halka rehta hai.

## Proof of Stake
Proof of Stake me validator apne ETH bandh kar stake kar deta hai, Ethereum par validator banne ke liye 32 ETH chahiye hote hain. Phir bari bari validator chuna jata hai jo agla block banata hai aur reward leta hai. Agar validator jhoot bole ya dhoka kare to us ke stake ka hissa kat jata hai, is saza ko slashing kehte hain. Yahan hifazat bijli ke kharche se nahi, bandhe hue paisay ke khatre se hoti hai.

## UTXO vs Account Model
Bitcoin me paisa jeb me rakhe alag alag notes ki tarah hota hai, isay UTXO model kehte hain. Kharch karte waqt poora note dena padta hai aur baaqi paisa change ki surat me naya note ban kar wapas mil jata hai, koi ek balance number nahi hota. Ethereum me bank account wala hisaab hai, har address ka ek hi balance ek jagah save hota hai, bhejne wale ka balance kam aur lene wale ka zyada ho jata hai.

## Halving
Bitcoin ka block reward har 210,000 block ke baad aadha ho jata hai, taqreeban har chaar saal baad. Ye 50 se 25, 25 se 12.5, 12.5 se 6.25 aur ab 3.125 BTC hai. Isi wajah se Bitcoin ki kul tadaad kabhi 21 million se zyada nahi hogi, aur waqt ke saath naye Bitcoin banna kam hota jayega.

## Bitcoin vs Ethereum
Bitcoin digital paisa hai, qeemat sambhalne aur payment ke liye bana hai, aur Proof of Work se chalta hai. Ethereum ek world computer hai jis par smart contracts yani blockchain par rehne wale program chalte hain, aur ye Proof of Stake se chalta hai.

## Abhi Parhna Baaki Hai
- Difficulty Adjustment
- Seed Phrase
- Layer 2

---

*Ye meri Blockchain & Smart Contract Development ki parhai ka pehla topic hai. Jaise jaise aage parhta jaunga, notes badhata jaunga.*
