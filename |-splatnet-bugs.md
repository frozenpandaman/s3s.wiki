## Current bugs

### Floating point display error

> Pay grades can be displayed incorrectly in the app, e.g. an in-game pay grade of 2.30 is shown as 2.29 on SplatNet.
> 
> Following the equation shown, ⌊(114 × 2.29) + 50⌋ = 311, but the point total is given as 312p.
> 
> This is a user-facing, visual error only; in this example, the SplatNet JSON records the pay grade as `jobRate: 2.3`, which is the number actually used in the calculation.
> 
> | In-game display | SplatNet display |
> | :-------------: | :--------------: |
> | ![image](https://user-images.githubusercontent.com/7245874/202724211-2b9a45cf-54ec-41ff-ac6f-c858e07eca8c.png) | ![image](https://user-images.githubusercontent.com/7245874/202724641-93d74d43-7b3a-4555-a5ba-445760673c7e.png) |


## Former bugs

### ~~Incorrect power egg counts~~

_Fixed around Fresh Season 2023._

> Users' (and thus total) power egg counts can sometimes be off by one.
> 
> | In-game display | SplatNet display |
> | :-------------: | :--------------: |
> | ![image](https://user-images.githubusercontent.com/7245874/202717432-445cd357-e161-4bfa-886e-ed270393925a.png) | ![image](https://user-images.githubusercontent.com/7245874/202717245-638524f9-9a62-4145-9472-7876edad34c6.png) |
> | ![image](https://user-images.githubusercontent.com/7245874/202717816-94ddf381-50ac-4bd4-85a6-8a5f841433d9.png) | ![image](https://user-images.githubusercontent.com/7245874/202717729-3df54917-1509-4c98-a860-864b2ed0174b.png) |


### ~~King Salmonid bonus discrepancy~~

_Fixed around Chill Season 2022._

> The game awards a bonus of +100 even when losing to a King Salmonid, rather than +50 as SplatNet shows. However, SplatNet still uses the "100" value in its point total calculation.
> 
> ⌊(84 × 1.95) + 50⌋ = 213, but the point total is given as 263p.
> 
> | In-game display | SplatNet display |
> | :-------------: | :--------------: |
> | ![image](https://user-images.githubusercontent.com/7245874/202726287-d71b6e6a-03b6-4f50-9ad8-b9ecb369a2e9.png) | ![image](https://user-images.githubusercontent.com/7245874/202725897-703d40c6-b164-469f-9d1f-ca3407211e76.png) |


### ~~Mothership Golden Egg count discrepancy~~

_Fixed around Chill Season 2022._

>The counts for Golden Eggs collected by each player does not account for those stolen by the Mothership.
> 
>Display at top: 108
> 
>Wave totals: 32 + 38 + 38 = 108
> 
>Player totals: 26 + 18 + 28 + 39 = 111
> 
>| In-game display | SplatNet display |
>| :-------------: | :--------------: |
>| – | <img width="441" alt="image" src="https://user-images.githubusercontent.com/7245874/207315095-15cf4920-513b-4d89-8bc7-57e7169b6549.png"> |
