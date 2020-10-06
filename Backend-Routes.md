> ## **Back end routes**
---

>> - Get User: GET */api/session*
>>
>> - Login: PUT */api/session*
>>
>> - Get user: GET */api/users/:id*
>>
>> - Sign-up: POST */api/users*
>>
>> - Logout: DELETE */api/session*
>>
>> - Post gear info: POST */api/musician_gear*
>>
>> - Post influence info: POST */api/musician_influence*
>>
>> - Post space info: POST */api/musician_space*
>>
>> - Post skill info: POST */api/musician_skill*
>>
>> - Get user gear info: GET */api/musician_gear/:musicianId*
>>
>> - Get user influence info: GET */api/musician_influence/:musicianId*
>>
>> - Get user space info: GET */api/musician_space/:musicianId*
>>
>> - Get user skill info: GET */api/musician_skill/:musicianId*
>>
>> - Get user wishlist: GET */api/wish/:musicianId*
>>
>> - Get user trades: GET */api/trade/:musicianId*
>>
>> - Get gear info: GET */api/gear/:id
>>
>> - Browse all gear: GET */api/musician_gear*
>>
>> - Browse gear by filter: GET */api/musician_gear/<query>*
>>
>> - Like gear: PUT */api/musician_gear/:id/likes*
>>
>> - Add gear to wishlist: POST */api/wish
>>
>> - Initiate trade: POST */api/trade
