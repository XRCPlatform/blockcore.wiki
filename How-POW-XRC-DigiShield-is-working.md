DigiShield re-targets a coin’s difficulty to protect against multi-pools and an over-inflation of easily mined new coins. DigiShield was created to account for such wild fluctuations, so that the blockchain doesn't "freeze" when a large exodus of hash power occurs. It also means miners cannot flood a few consecutive blocks with a high amount of hash power and benefit from low difficulty, giving blocks near instantly one after another before traditional difficulty retargeting occurs.

XRC DigiShield is set to target 10 minutes block time. It will try every next block to set right difficult for next block to reach 10 minutes block time.

How calculation works (it is using 50 blocks window):

1. We have block height for calculation(B). 

> a) We get block time of first block in window (BF) ( = B - 50) 

> b) We get block time of last block in window (BL) ( = B - 1)

2. We will get block time window (10) of first and last in first block 

> a) We get block time of first block in window (BFF) ( = BF - 10) 

> b) We get block time of last block in window (BFL) ( = BF) 

> c) BFL - BFF = averagetime of first block (BAF)

3. We will get block time window (10) of first and last in last block 

> a) We get block time of first block in window (BLF) ( = BL - 10) 

> b) We get block time of last block in window (BLL) ( = BL) 

> c) BLL - BLF = averagetime of last block (BAL)

4. Check difference BAL - BAF = BDIFF
5. If BDIFF > 50 * 10(min) = difficult-
6. If BDIFF < 50 * 10(min) = difficult+

Difference between original and XRC DigiShield is that XRC is using average time between first window (2) and last block window (3).