---
title: Bir ifade, bir değer
source: content/S4-big-numbers/07-which-comes-first/01-ord-one-value.md
source_hash: "817fdca8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$5 + 3 \times 4$ gibi sayılardan ve işaretlerden oluşan bir satır bir *ifade*dir. Onu hesaplayınca bulduğunuz sayı ifadenin *değer*idir. Bu kısımda bir ifadenin neden tek bir değeri olması gerektiğini ve hangi işaretin önce geldiğini göreceksiniz.

## İki yol, iki cevap

Canan ile Kim $5 + 3 \times 4$ ifadesini iki yolla hesapladı. @fig:s4-ord-two-paths iki yolu sayı makineleri olarak gösteriyor.

::: figure fig:s4-ord-two-paths {fig=s4-ord-two-paths width=1}
$5 + 3 \times 4$ ifadesini hesaplamanın iki yolu. (a) Canan önce toplar: $5 + 3 = 8$, sonra $8 \times 4 = 32$. (b) Kim önce çarpar: $3 \times 4 = 12$, sonra $12 + 5 = 17$.
:::

İki yol aynı makineleri farklı bir sırayla kullanıyor, bu yüzden cevaplar farklı çıkıyor. Kâğıda yazılmış bir işlem her okuyan için aynı anlama gelmelidir. Eren bir mektuba $5 + 3 \times 4$ yazarsa arkadaşı, Eren'in aklındaki sayıyı bulmalıdır. Bu yüzden insanlar tek bir sıra üzerinde anlaşmıştır. Bu anlaşmaya göre doğru yol Kim'in yoludur.

## Çarpım tek bir miktardır

Anlaşma neden Kim'in yolunu seçiyor? @fig:s4-ord-opening içindeki resme yeniden bakın. $3 \times 4$ içindeki $\times$ işareti 3 ile 4'ü birleştirir. “4'lü 3 paket” demektir. 3 paket, tek bir çıkartma miktarıdır: 12 çıkartma. Sonra Eren bu miktara 5 tek çıkartmasını ekler. Bu yüzden önce çarpımı hesaplar, sonra toplarız:
$$5 + 3 \times 4 = 5 + 12 = 17.$$

Canan'ın yolu önce 5'e 3 ekler. Ama 3, çıkartma sayısı değildir. Paket sayısıdır. Canan 3 paketi 5 tek çıkartmaya ekliyor ve bunun bir anlamı yok.

Aynısı bölme için de geçerlidir. $20 - 12 \div 3$ ifadesinde $12 \div 3$ kısmı tek bir miktardır: 12, 3'e paylaştırılınca her paya 4 düşer. Böylece $20 - 12 \div 3 = 20 - 4 = 16$ olur.

::: proposition prop:ord-times-first (Önce çarpın ve bölün)
Parantezsiz bir ifadede önce her çarpmayı ve her bölmeyi yapın. Sonra toplayın ve çıkarın.
:::

::: proof (Neden işe yarar)
Bu kural bir anlaşmadır, bu yüzden onu ispatlamayız. Ama iyi bir nedeni vardır. $3 \times 4$ gibi bir çarpım eşit grupları, yani 4'lü 3 grubu anlatır. Bir hikâyede gruplar tek bir miktar oluşturur, tıpkı @fig:s4-ord-opening içindeki 3 paketin 12 çıkartma etmesi gibi. Bu yüzden önce bu miktarı buluruz, sonra onu öbür sayılara ekleriz ya da onlardan çıkarırız. $12 \div 3$ gibi bir bölüm de tek bir miktardır: bir payın büyüklüğü.
:::

## Birden fazla çarpım

Bir ifadede iki çarpım olabilir. O zaman her çarpımı hesaplarsınız ve en son toplarsınız.

::: example ex:ord-eggs (Kutudaki ve tepsideki yumurtalar)
Bir kutuda 2 sıra yumurta var, her sırada 6 yumurta. Bir tepside 3 sıra yumurta var, her sırada 4 yumurta. Yumurta sayısı için tek bir ifade yazın ve değerini bulun.

*Cevap.* Kutuda $2 \times 6$ yumurta, tepside $3 \times 4$ yumurta vardır. Yani yumurta sayısı $2 \times 6 + 3 \times 4$ olur. Önce iki çarpımı da yapın: $2 \times 6 + 3 \times 4 = 12 + 12 = 24$.
:::

::: example ex:ord-mixed (Çarpımlar ve bölümler)
Her ifadenin değerini bulun.

1. $40 - 8 \times 3$
2. $9 + 18 \div 2$
3. $6 \times 3 - 20 \div 4$

*Cevap.*

1. Önce çarpın: $40 - 8 \times 3 = 40 - 24 = 16$.
2. Önce bölün: $9 + 18 \div 2 = 9 + 9 = 18$.
3. İkisini de önce yapın: $6 \times 3 - 20 \div 4 = 18 - 5 = 13$.
:::

::: pitfall pit:ord-left-to-right (Her zaman soldan sağa değil)
Eren $7 + 6 \times 5$ ifadesini şöyle hesaplıyor: $7 + 6 = 13$ ve $13 \times 5 = 65$. İşaretleri, sözcükleri okuduğu gibi soldan sağa okuyor. Ama $\times$ işareti 6 ile 5'i birleştirip tek bir miktar yapar, bu yüzden önce o gelir. Değer $7 + 30 = 37$ olur. Başlamadan önce ifadenin tamamına bakın. Önce her $\times$ ve her $\div$ işaretini bulun.
:::

Adımları izlemek için her adımı yeni bir $=$ işaretinden sonra yazın, $40 - 8 \times 3 = 40 - 24 = 16$ örneğindeki gibi. Son sayı değerdir.

::: check chk:ord-one-value
1. $4 + 5 \times 2$ ve $30 - 4 \times 5$ ifadelerinin değerini bulun.
2. $3 \times 3 + 4 \times 4$ ifadesinin değerini bulun.
3. Canan $10 + 10 \div 2 = 10$ diyor. Haklı mı? Nedenini söyleyin.
:::
