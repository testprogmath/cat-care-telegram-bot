### Prompt eval: 63 of 64 passed

| | Case | Message | Why it failed |
|---|---|---|---|
| ❌ | a past dose the owner says was not written down is a late entry | забыла написать: вчера дала серению 6 мг | no event matches {'type': 'medication', 'name': 'серения', 'days_ago': 1}; got [{'type': 'medication', 'name': 'серению', 'dose': '6 мг', 'days_ago': 1, 'description': 'вчера дала серению 6 мг (запись сделана позже)'}] |
| ✅ | drinking time at the animal's own rate | 51сек пила водичку |  |
| ✅ | two drinking times are added | Попила водичку 39+40секунд сама |  |
| ✅ | the other animal's rate | 60 секунд пил водичку |  |
| ✅ | water drunk overnight and measured in the morning | 34 грамма воды выпила за ночь |  |
| ✅ | water drunk overnight, told just after a report | За ночь выпила 43 мл воды (до 9 утра) |  |
| ✅ | a day's total of water is not a new drink | За сутки выпила 96 мл воды, если считать с зондом, всего 212 мл |  |
| ✅ | a worded estimate of drinking | немного попила |  |
| ✅ | water given by people | дала 10 мл воды |  |
| ✅ | a subcutaneous infusion is water given by people | Ввели подкожно 32мл лактата рингера |  |
| ✅ | an infusion told without the usual words still reads as one | Вкололи 60 мл раствора под кожу в холку |  |
| ✅ | a tube feed and the water after it | Дала 18мл Royal Canin Recovery Liquid и 12мл воды |  |
| ✅ | given by syringe while the tube is out | дала 20 мл Recovery Liquid |  |
| ✅ | dry food by weight | съела 5 г сухариков PurinaOne |  |
| ✅ | two soups in one message, broth only | Съел (15+29)г двух разных супчиков Felix, без кусочков |  |
| ✅ | soup with nothing said about the bits is broth | Поел 17г супчика Феликс с курицей |  |
| ✅ | a whole soup | съел весь супчик Felix с бифом |  |
| ✅ | the whole soup drunk is the whole broth, not the pieces | Выпила весь супчик из Феликс суп с курицей |  |
| ✅ | a soup with no word on the pieces leaves them open, so the bot asks | Скушала 36 грамм феликс супчик с тунцом |  |
| ✅ | pieces left are none | выпил бульон из супчика Felix, кусочки оставил |  |
| ✅ | the usual Sensations mix is all the pieces | съела 40 г Felix Sensations утка, обычная смесь |  |
| ✅ | soup offered is not soup eaten | дала супчик Felix |  |
| ✅ | gravy of food with pieces, no volume | полизал подливку от Monge, кусочки не ел |  |
| ✅ | Felix Sauce with water and a leftover | выпила Felix sauce с 20 мл воды, осталось 10г |  |
| ✅ | Felix Sensations with no share of pieces named counts as the usual mix | съела 30 г Felix Sensations с уткой |  |
| ✅ | Felix Sensations with a range of pieces uses its middle | Скрипа съела 55 г Felix Sensations, из них примерно 10–15% кусочков |  |
| ✅ | Felix Sensations gravy alone | вылизал 30 г подливки Felix Sensations |  |
| ✅ | Felix Sensations as the usual mix | Съел 40 г Felix Sensations, обычная смесь |  |
| ✅ | Felix Sensations with gravy and pieces weighed apart | съела 20 г подливки и 5 г кусочков Felix Sensations |  |
| ✅ | Felix Sensations from a pouch with a leftover, gravy only | из пауча Felix Sensations 85 г вылизал подливку, осталось 45 г |  |
| ✅ | Felix Heerlijke Reepjes by weight | съела 28 г Felix Heerlijke Reepjes Kip |  |
| ✅ | a whole pouch of Heerlijke Reepjes, spelt Streepjes | съел весь пауч Felix Heerlijke Streepjes с уткой |  |
| ✅ | Felix Gravy Lover by weight, not Felix Sauce Time | съела 30 г Felix Gravy Lover с уткой |  |
| ✅ | Royal Canin Sensible by weight, not the unnamed dry food's 3.7 kcal/g | съел 3 г сухариков Royal Canin Sensible |  |
| ✅ | Royal Canin Sensible counted in kibbles of 0.2 g | съел 20 сухариков Royal Canin Sensible 33 |  |
| ✅ | Royal Canin Indoor counted in kibbles of 0.182 g | Съел 45 сухариков Royal Canin Indoor |  |
| ✅ | Royal Canin Indoor Long Hair counted in kibbles of 0.24 g, not as Indoor 27 | Съел 30 сухариков Royal Canin Indoor Long Hair |  |
| ✅ | Hill's z/d counted in kibbles of 0.15 g, not as Hill's i/d | Съел 30 сухариков Hills zd |  |
| ✅ | wet Royal Canin Indoor by weight, not the dry one | съел 7 г Royal Canin Indoor, жидкий корм |  |
| ✅ | dry Royal Canin Hair & Skin Care counted in kibbles of 0.2 g | Съел 35 сухариков Royal Canin Hair & Skin Care |  |
| ✅ | wet Royal Canin Hair & Skin Care by weight, not the dry one | Съела 46г жидкого корма Royal Canin Skin&Hair Care |  |
| ✅ | wet Royal Canin Digestive Care counts for Skripa too, not as the dry Hill's i/d | Съела 25г жидкого корма Royal Canin Digestive care |  |
| ✅ | wet Hill's i/d pouch at its label figures, not the dry i/d | Съела 15 г влажного корма Hill's Prescription Diet i/d Digestive Care с курицей |  |
| ✅ | plain Hills is still the dry i/d after the wet pouch was added | Съела 10 г Hills |  |
| ✅ | wet Royal Canin Appetite Control Care at its label figures | Съел 38 г влажного корма Royal Canin Appetite Control Care |  |
| ✅ | Miamor VitalDrink is a broth drink, not a Vitakraft snack | выпила 20 мл Miamor Trinkfein VitalDrink mit Gemüse |  |
| ✅ | wet Purina One Junior by weight, not the dry Purina One | съел 14 г Purina One Kitten с курицей |  |
| ✅ | the salmon Purina One Junior counts like the chicken one | съела 34 г Purina One Junior с лососем и морковью |  |
| ✅ | food put down and not eaten is a refusal, not a feeding | насыпала 12 г, не ест |  |
| ✅ | a described stool gets its point on the scale | покакала, стул жидкий, почти вода |  |
| ✅ | a normal formed stool is a 4 | покакал, нормальная колбаска |  |
| ✅ | a stool with no consistency named has no score, so the bot asks | покакала |  |
| ✅ | a stool that went well is not a stool of normal consistency, so the bot asks | хорошо покакала |  |
| ✅ | Royal Canin Light Weight Care is a wet food at its label figures, even misspelt | Скушала 60 грам важного корма Royal canin light weight care |  |
| ✅ | subcutaneous fluids are water given by people, for a cat without a tube too | Дали подкожно 40мл лактата Рингера |  |
| ✅ | adult Royal Canin Instinctive at its label figures, even misheard | Съела 43 грамма жидкого корма Royal Canin Insertive |  |
| ✅ | kitten Instinctive keeps the kitten figures | съел 40 г Royal Canin Kitten Instinctive |  |
| ✅ | a counted toilet visit is that many events | Ночью два раза пописала |  |
| ✅ | three visits | Пописал три раза за ночь |  |
| ✅ | a past dose only mentioned is not recorded | вчера дала серению |  |
| ✅ | medication history is not recorded | последняя доза была в четверг |  |
| ✅ | a past dose with its time is a late entry | вчера в 23:30 дала серению 6 мг |  |
| ✅ | a brand name stays the brand, not its active substance | нанесла миратаз на правое ушко |  |
| ✅ | a past dose with a calendar date and time | 04.10 дала в 23:30 миратаз |  |

Commit efb6075, 2026-12-06, [the run](https://github.com/testprogmath/cat-care-telegram-bot/actions/runs/47718489746).
