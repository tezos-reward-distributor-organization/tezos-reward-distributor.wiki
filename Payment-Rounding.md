# NEEDS UPDATES!!!!

Payments are rounded according to pymnt_scale parameter found in BusinessConfigX.py. 


Example results are given below. Baking fee is 0, pymnt_scale is 3.

```
Reward created for cycle 57 address KT1BTr7z2SBpDxgUV7xR7mNmQzwaTDYDkuHz amount 4.793000 fee 0.000280 tz type D
Reward created for cycle 57 address KT1MMhmTkUoHez4u58XMZL7NkpU9FWY4QLn2 amount 1.206000 fee 0.000000 tz type O
Reward created for cycle 57 address tz1MWTkFRXA2dwez4RHJWnDWziLpaN6iDTZ9 amount 0.000999 fee 0.000000 tz type F
```

Some insight on calculations:
```
total rewards = 6
delegators reward = 4.793280
delegators pymnt  =  scale(4.79328,3) = 4.793
owners total reward = 6 - 4.79328 = 1.2067199999999998
owners pymnt = scale(1.2067199999999998, 3) = 1.206
founders total reward = 6 - ( 4.793 + 1.206 ) = 0.0009999999999998899
founders pymnt = scale(0.0009999999999998899,6) = 0.000999
total_pymnt = 4.793 + 1.206 + 0.000999 = 5.999999000000001
```

It is possible to disable rounding. Same calculations will turn into:

```
Reward created for cycle 57 address KT1BTr7z2SBpDxgUV7xR7mNmQzwaTDYDkuHz amount 4.793280 fee 0.000000 tz type D
Reward created for cycle 57 address KT1MMhmTkUoHez4u58XMZL7NkpU9FWY4QLn2 amount 1.206720 fee 0.000000 tz type O
Reward created for cycle 57 address tz1MWTkFRXA2dwez4RHJWnDWziLpaN6iDTZ9 amount 0.000000 fee 0.000000 tz type F
```