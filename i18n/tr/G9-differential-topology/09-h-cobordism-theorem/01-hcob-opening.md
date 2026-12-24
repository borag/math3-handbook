---
title: Bir kobordizm ne zaman bir silindirdir?
source: content/G9-differential-topology/09-h-cobordism-theorem/01-hcob-opening.md
source_hash: "89d7584e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V \times [0, 1]$ silindiri, $V$'den $V$'ye giden kobordizmlerin en sıkıcısıdır. İçine birkaç standart kulp çifti koyun, kulpları birbirinin üzerinden kaydırın ve yapıştırma kürelerini hareket ettirin. Elinizdeki hâlâ silindirdir ama @fig:hcob-opening içindeki gibi, bunu kimse göremez. Şimdi böyle bir kulp listesini başka birinden alıyorsunuz. Bunun bir silindir olup olmadığını nasıl anlarsınız?

## Hesaplaması kolay bir test

Bir silindir alt ucuna büzülür, bu yüzden $H_*(V \times [0, 1], V \times 0) = 0$ olur. Bu bir testtir. Kulp listesinden $D_\lambda$ matrislerini elde ederiz ve bunlar $H_*(W, V)$'yi sonlu bir hesapla verir. $V$'den $V'$'ne giden bazı $W$ kobordizmlerine, $\lambda$ indeksli kulpların $c_\lambda$ sayısıyla birlikte bakın.

| $W$ | $V$ ve $V'$ | $c_0, c_1, c_2, \dots$ | $H_*(W, V)$ |
| --- | --- | --- | --- |
| dairesel halka, silindir olarak kurulmuş | çemberler | $0, 0, 0$ | $0$ |
| dairesel halka, bir şerit ve bir kapakla | çemberler | $0, 1, 1$ | $0$ |
| iki delikli simit | çemberler | $0, 2, 0$ | $H_1 = \mathbb{Z}^2$ |
| içinden küçük bir yuvar çıkarılmış $S^2 \times D^4$ | $S^5$ ve $S^2 \times S^3$ | $0, 0, 1, 0, 0, 0, 0$ | $H_2 = \mathbb{Z}$ |

Üçüncü ve dördüncü satırda grup $0$ değildir, bu yüzden bu kobordizmler silindir değildir. İlk iki satırda grup $0$'dır. Bu yeterli midir? Boyut $2$ iken, yüzeylerin sınıflandırılması gereğince yeterlidir. Genel olarak cevap hayırdır: @sec:hcob-spheres kısmında iki küre arasında, testi geçen ama silindir olmayan $6$ boyutlu bir kobordizm vardır. Bu kobordizmin temel grubu aşikâr değildir. Şaşırtıcı olan, tek engelin bu olmasıdır. Bütün temel gruplar aşikârsa ve boyut en az $6$ ise test karar verir.

## Ne kazanırız

Böyle bir teorem cebiri geometriye dönüştürür. Homoloji grupları pürüzsüz dönüşümler hakkında hiçbir şey söylemez, yine de bize bir difeomorfizma verecekler. Sonuçlardan biri küreler hakkındadır. $S^n$'nin homolojisine sahip, kapalı ve basit bağlantılı bir manifold alın ve ondan iki küçük disk kesip çıkarın. Geriye kalan, iki küre arasında testi geçen bir kobordizmdir. Bu bir silindirse manifold iki diskten oluşur ve küreye homeomorftur.

## Plan

Hiç kulp kalmayana kadar kulpları çiftler hâlinde kaldırırız. @fig:hcob-plan sırayı gösteriyor.

::: figure fig:hcob-plan {fig=g9-hcob-plan width=1.0}
$n = 8$ için ispatın dört adımı. Her satır bir adımdan önce kalan indeksleri, oklar da adımı gösterir. Önce $0$ ve $n$ indeksli kulplar, sonra $1$ ve $n - 1$ indeksli kulplar gider. Ardından matrisler indeksleri alttan başlayarak kaldırır: $2$ ile $3$ ve böyle devam eder. Son iki indeks olan $n - 3$ ve $n - 2$, kobordizmi baş aşağı çevirmemizden sonra gider.
:::

1. İki kulp ne zaman birlikte kaldırılabilir? Üsttekinin yapıştırma küresi alttakinin kuşak küresiyle tek bir noktada buluşuyorsa. Bu, @sec:hcob-first kısmının konusudur.
2. Matris bu noktaların sayısını yalnızca işaretleriyle bilir. Zıt işaretli iki noktayı ne zaman kaldırabiliriz? Aralarında bir disk vardır ve boyut bu disk için yeterince büyük olmalıdır. Bu, @sec:hcob-whitney kısmının konusudur.
3. $0$ ve $1$ indeksli kulplar ne olacak? Bir ilmek bir 1-kulbun üzerinden geçebilir ve temel gruba ihtiyacımız vardır (@sec:hcob-second).
4. Matristeki sayıların $\pm 1$ olması gerekmez. Kaydırmalar tabanı değiştirir ve o zaman matris bir birim matrise dönüşür (@sec:hcob-matrix).

İspattan sonra diskler ve küreler için sonuçlar (@sec:hcob-spheres), teoremin sınırları (@sec:hcob-limits) ve matrisler için bir program (@sec:hcob-computing) gelir.

::: check chk:hcob-opening
1. Bir şerit ve bir kapakla kurulan dairesel halka için $D_2$ matrisini yazın.
2. Tablonun son satırında neden $H_2(W, V) = \mathbb{Z}$ olur?
3. $H_*(W, V) = 0$ olması, $V$ ile $V'$'nün aynı Euler karakteristiğine sahip olmasını gerektirir mi?
:::
