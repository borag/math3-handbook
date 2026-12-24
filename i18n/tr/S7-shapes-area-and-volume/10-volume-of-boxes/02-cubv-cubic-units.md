---
title: Santimetreküp ve metreküp
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/02-cubv-cubic-units.md
source_hash: "ea9c446d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in küpleri ile Canan'ın küpleri aynı büyüklükte olmayabilir. O zaman 24 küplük bir sayım ile 27 küplük bir sayım karşılaştırılamaz. Herkesin anlayacağı bir hacim vermek için her yerde aynı olan hacim birimlerine ihtiyacınız var. Bu birimler uzunluk birimlerinden gelir.

## Santimetreküp

Ayrıtları 1 cm olan bir küpün hacmine **santimetreküp** denir. Bunu $\text{cm}^3$ diye yazarız ve “santimetreküp” diye okuruz. Küçük 3, birimin 1 cm'lik üç uzunluğu olan bir küp olduğunu gösterir: uzunluk, genişlik ve yükseklik. Aynı biçimde $\text{cm}^2$ içindeki küçük 2 iki uzunluğu gösterir. Küçük sayısı olmayan $\text{cm}$ ise tek bir uzunluktur.

Bir santimetreküp, küçük bir zarın ya da biraz daha küçük kesilmiş bir kesme şekerin büyüklüğündedir. Bir su bardağı su yaklaşık 200 santimetreküptür. Elinizde tutabileceğiniz şeyler için santimetreküp kullanın.

::: example ex:cubv-ben-cm (Eren'in kutusu santimetreküp cinsinden)
Eren'in küplerinin ayrıtları 1 cm'dir, bu yüzden her küp $1\ \text{cm}^3$'tür. Kutusunda bunlardan 24 tane var, bu yüzden hacmi $24\ \text{cm}^3$'tür. Canan'ın küpleri de aynıdır, bu yüzden onun kutusu $27\ \text{cm}^3$'tür.
:::

## Metreküp

Ayrıtları 1 m olan bir küpün hacmine **metreküp** denir. Bunu $\text{m}^3$ diye yazarız. Bir metreküpü 12 metrelik çubukla yapabilirsiniz: 4 tanesi yerde bir kare oluşturur, 4 tanesi köşelerde dik durur, 4 tanesi de üstte yer alır. İçine üç çocuk oturabilir. Odalar, depolar, kum ve toprak için metreküp kullanın.

::: example ex:cubv-room (Bir odadaki hava)
@fig:cubv-room içindeki resme bakın. Bir odanın tabanı 4 m uzunluğunda ve 3 m genişliğindedir, bu yüzden tabanda 1 m'lik $4 \times 3 = 12$ küp tek katman hâlinde durur. Odanın yüksekliği 2.5 m'dir, bu yüzden 2 katmana ve üçüncü katmanın yarısına yer vardır. Odanın hacmi $12 + 12 + 6 = 30\ \text{m}^3$'tür. Sonraki kısımda bunu tek bir çarpmayla bulacaksınız.
:::

::: figure fig:cubv-room {fig=s7-cubv-room width=0.45}
4 m uzunluğunda, 3 m genişliğinde ve 2.5 m yüksekliğinde bir oda. Tabanda 1 m'ye 1 m'lik 12 kare var.
:::

## Metreküpten santimetreküpe

Bir metreküpte kaç santimetreküp vardır? @fig:cubv-million içindeki gibi, metreküpü 1 cm'lik küplerle adım adım oluşturun.

::: figure fig:cubv-million {fig=s7-cubv-million width=1}
(a) 1 cm'lik 100 küpten oluşan bir sıra, 1 m uzunluğunda bir çubuk yapar. (b) Yan yana 100 çubuk, 1 m'ye 1 m ve 1 cm kalınlığında bir katman yapar. (c) 100 katman, 1 m'lik bir küp yapar. Çizgiler 10 cm arayla çizilmiştir ve 1 cm'lik kalınlık görülebilsin diye daha büyük çizilmiştir.
:::

::: proposition prop:cubv-cubic-metre (Santimetreküp cinsinden bir metreküp)
$$1\ \mathrm{m}^3 = 100 \times 100 \times 100\ \mathrm{cm}^3 = 1\,000\,000\ \mathrm{cm}^3.$$
:::

::: proof (Neden işe yarar)
Bir metre 100 cm'dir. Bu yüzden metreküpün bir ayrıtı boyunca 1 cm'lik küplerden oluşan bir sırada 100 küp vardır. Metreküpün tabanındaki bir katmanda böyle 100 sıra vardır, yani $100 \times 100 = 10\,000$ küp vardır. Metreküp 100 katman yüksekliğindedir, bu yüzden 1 cm'lik $100 \times 10\,000 = 1\,000\,000$ küp içerir.
:::

Uzunluk, alan ve hacim birimleri farklı adımlarla büyür. Tabloya bakın.

| Birim | Bir uzunluk | İki uzunluk (alan) | Üç uzunluk (hacim) |
|:--|--:|--:|--:|
| Metre ve santimetre | $1\ \text{m} = 100\ \text{cm}$ | $1\ \text{m}^2 = 10\,000\ \text{cm}^2$ | $1\ \text{m}^3 = 1\,000\,000\ \text{cm}^3$ |
| Santimetre ve milimetre | $1\ \text{cm} = 10\ \text{mm}$ | $1\ \text{cm}^2 = 100\ \text{mm}^2$ | $1\ \text{cm}^3 = 1000\ \text{mm}^3$ |

Hacim için adım, uzunluk için adımın üç kez alınmasıdır: $100 \times 100 \times 100$ ya da $10 \times 10 \times 10$. Metreküpü santimetreküpe çevirmek için 1 000 000 ile çarpın. Santimetreküpü metreküpe çevirmek için 1 000 000'a bölün.

::: pitfall pit:cubv-hundred (100 ile çarpmak)
Canan, 1 m 100 cm olduğu için $3\ \text{m}^3 = 300\ \text{cm}^3$ yazıyor. Bu yanlıştır. 100, uzunluk için adımdır. Bir metreküpün üç yönünün her birinde 100 cm vardır, bu yüzden hacim için adım $100 \times 100 \times 100$'dür. Cevap $3\,000\,000\ \text{cm}^3$'tür.
:::

::: check chk:cubv-units
1. Bir kibrit kutusunun, bir sınıfın ve bir yüzme havuzunun hacmi için hangi birimi kullanırdınız: $\text{cm}^3$ mü, $\text{m}^3$ mü?
2. $4\ \text{m}^3$ değerini santimetreküp cinsinden, $250\,000\ \text{cm}^3$ değerini metreküp cinsinden yazın.
3. $2\ \text{cm}^3$ içinde kaç milimetreküp vardır?
4. Bir kurşun kalemin uzunluğu, bir posta pulunun alanı ve bir fincanın içindeki yer için doğru birim $\text{cm}$, $\text{cm}^2$ ve $\text{cm}^3$ birimlerinden hangisidir?
:::
