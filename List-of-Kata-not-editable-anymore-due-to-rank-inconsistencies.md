Here are listed the known kata that aren't editable anymore without a trick, due to rank inconsistencies

### Reason

Ranking has been changed to a value not provided by the front-end, causing the rank select to become unset by default. When trying to re-publish, this cases an empty value to be passed to the server, which is treated as setting kata to beta, which is blocked by back-end as this requires additional privileges.  
(note: unknown behaviour about translations approval, for now).

### Symptoms

if you see something like this in the edit panel of an approved kata:  
![](https://files.gitter.im/55a6cd165e0d51bd787b7d36/irU7/image.png)  
(_no rank set despite being approved_)

Then this kata needs to be added to the current list.

### Work around

If you need to update one of those kata, contact a mod, giving him [this link](https://github.com/codewars/issues/issues/100) _(note: private repo, you cannot access it)_.

Alternatively, you can check the current rank of the kata, and change the `<option>` elements in the Rank `<select>` element so the current rank is available for selection; then the kata rank will be correctly set during re-publish.

### Known affected kata

* [4x4 Skyscrapers](https://www.codewars.com/kata/5671d975d81d6c1c87000022/)
* [Brainscrambler - Esoteric programming #3](https://www.codewars.com/kata/56941f177c0a52aef50000a2)
* maybe [The builder of things](https://www.codewars.com/kata/5571d9fc11526780a000011a/) (_B4B: I know the rank has been changed but I cannot access the edit panel to check if that's causing a problem or not_)
* [String searching with wildcard](https://www.codewars.com/kata/546c7f89bed2e12fb300056f)
* [Javascript filter - 3](https://www.codewars.com/kata/525f0459fb9570f9ff00005d)
* [String searching with wildcard](https://www.codewars.com/kata/546c7f89bed2e12fb300056f/) (Alternative approach is not possible; the actual rank is not present in the rank choices)
