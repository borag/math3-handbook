---
title: Üç bit
source: content/D14-computational-complexity/12-hardness-of-approximation/07-inap-hastad.md
source_hash: "11f699c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 12.3'ün $\varepsilon_0$ sabiti çok küçüktür. Håstad birkaç problem için kesin sabitleri buldu. Büyük aralıklı etiket örtüsünden başlar ve etiketleri uzun kelimeli bir kodda yazar. Sonra bir doğrulayıcı etiketleri yalnızca üç bitle test eder. Onun teoremini ispatsız ifade ediyor ve ondan üç oran elde ediyoruz.

## Doğrusal denklemler

$2$ modülüne göre bir $x + y + z = b$ denkleminin, değerleri $\{0, 1\}$ içinde olan üç farklı değişkeni ve bir $b$ biti vardır. Rastgele bir atama, bir listenin denklemlerinin ortalama yarısını sağlar, dolayısıyla bir atama her zaman en az yarısını sağlar. Sonraki teorem, neredeyse bütün denklemler aynı anda sağlanabilse bile, bundan daha iyisini yapmanın zor olduğunu söyler.

::: theorem thm:inap-hastad (Håstad'ın üç bit teoremi) {lean="none: a theorem of Håstad that is stated without proof"}
$0 < \varepsilon < \frac14$ olsun. $2$ modülüne göre, her denkleminde üç farklı değişken olan $m \geq 1$ tane $x + y + z = b$ denkleminden oluşan listeler için şu iki durumu ayırt etmek $\mathrm{NP}$-zordur:

1. bir atama en az $(1 - \varepsilon) m$ denklemi sağlar,
2. her atama en çok $(\frac12 + \varepsilon) m$ denklemi sağlar.
:::

Bu, **Håstad'ın üç bit teoremi**dir (Håstad's three-bit theorem) [@hastad2001]. Doğrulayıcılar hakkında bir önerme olarak: $\mathrm{NP}$ içindeki her dilin, $O(\log n)$ rastgele bitli, ispatın *üç* bitini okuyan ve toplamlarını bir $b$ bitiyle karşılaştıran bir doğrulayıcısı vardır. Doğru ispatları en az $1 - \varepsilon$ olasılıkla, yanlış önermelerin bütün ispatlarını ise en çok $\frac12 + \varepsilon$ olasılıkla kabul eder.

::: remark rem:inap-gauss (Olasılık neden bir değil?)
$\mathrm{P} \neq \mathrm{NP}$ ise 1. durumda $1 - \varepsilon$ sayısının yerine $1$ konamaz. Bütün denklemler aynı anda sağlanabiliyorsa $2$ modülüne göre Gauss yok etme bunu polinom zamanda ortaya çıkarır. Doğrusal olan bir testin bedeli budur.
:::

## Üç oran

::: corollary cor:inap-hastad (Üç bitten oranlar) {lean="none: rests on a theorem of Håstad that is stated without proof"}
$\mathrm{P} \neq \mathrm{NP}$ ise Håstad teoremi (@thm:inap-hastad) gereğince şu geçerlidir. Hiçbir $\varepsilon > 0$ için aşağıdakileri yapan bir yaklaşım algoritması yoktur:

1. MAX-3SAT için $\frac78 + \varepsilon$ oranı, her tümcede tam olarak üç literal olsa bile,
2. en küçük köşe örtüsü için $\frac76 - \varepsilon$ oranı,
3. paralel ayrıtlı çizgelerde MAX-CUT için $\frac{16}{17} + \varepsilon$ oranı.
:::

::: proof
$m$ denklemli bir liste verilsin ve $k$, bir atamanın sağladığı en büyük denklem sayısı olsun. Her maddede listeden bir örnek kurar ve $k \geq (1 - \varepsilon) m$ ve $k \leq (\frac12 + \varepsilon) m$ için en iyi değerini hesaplarız. İki sınırın oranı, $\varepsilon \to 0$ için sonuçtaki orana yakınsar. Sonuçtaki verilen bir $\rho$ oranı için, $s = \rho c$ ile @lem:inap-gap lemmasını kullanın. Küçük $\varepsilon$ için hayır örnekleri $s$'nin kesin olarak öbür yanındadır.

*Madde 1.* $x, y, z$'nin sekiz atamasından dördü denklemi ihlal eder. Bu dördünün her biri için, yalnızca o atama için yanlış olan tümceyi yazın. Bir atama denklemi sağlıyorsa dört tümcenin hepsini, sağlamıyorsa tam olarak üçünü sağlar. Demek ki sağlanan tümcelerin en büyük sayısı $3m + k$'dir. Bu en az $(4 - \varepsilon) m$ ya da en çok $(\frac72 + \varepsilon) m$'dir ve $\frac72 : 4 = \frac78$'dir.

*Madde 2.* Çizgenin her denklem için dört köşesi vardır: üç değişkenin denklemi sağlayan dört ataması. Ortak bir değişkene farklı değerler veriyorlarsa iki köşeyi birleştirin. Özel olarak bir denklemin dört köşesi birbiriyle birleştirilir. @thm:inap-clique içindeki gibi, bir bağımsız küme bir atamadan gelir ve en büyüğünün $k$ köşesi vardır. Demek ki en küçük köşe örtüsünün $4m - k$ köşesi vardır. Bu en çok $(3 + \varepsilon) m$ ya da en az $(\frac72 - \varepsilon) m$'dir ve $\frac72 : 3 = \frac76$'dır.

*Madde 3.* $b$ bitlerinden daha çoğunu $0$ yapıyorsa her değişkenin yerine karşıtını koyun. Bir denklemin üç değişkeni olduğundan bu, her $b$'yi $1 - b$ yapar. Demek ki denklemlerin en az yarısında $b = 0$ olduğunu varsayabiliriz. Çizgenin bir $o$ köşesi ve her değişken için bir köşesi vardır. Bir kesim bir atama verir: $x$ ve $o$ farklı taraflardaysa $x = 1$, değilse $x = 0$. Her denklem için dört $o, x, y, z$ *ucunu* yeni köşelerle ve ayrıtlarla birleştiririz. $j$, $x, y, z$ uçlarından değeri $1$ olanların sayısı olsun.

$b = 0$ ise her $T$ ucu için iki yeni $p_T$, $q_T$ köşesi ve $T p_T$, $p_T q_T$ ayrıtları ile $q_T$'den öbür üç uca giden üç ayrıtı alın. Bunlar $20$ ayrıttır. Uçların tarafları sabit olsun. $q_T$, $T$'nin tarafındaysa $T, p_T, q_T$ yolunun en çok iki, değilse en çok bir kesilen ayrıtı vardır. Dört bite bakın: öbür üç ucun bitleri ve $T$'nin karşıt biti. $T$'nin beş ayrıtının katkısı en çok, $1$ artı bu dört bitten $q_T$'nin bitinden farklı olanların sayısıdır. Dört bitin $h$ tanesi $1$ olsun. $q_T$'nin en iyi seçimi $1 + \max(h, 4 - h)$ verir.

- $j$ çift sayıysa her $T$ için $h$ tek sayıdır ve her $T$'nin katkısı $4$'tür. Bunlar birlikte $16$ ayrıttır.
- $j$ tek sayıysa bir ucun biti öbür üç bitten farklıdır. Bu uç için $h$, $0$ ya da $4$'tür ve katkısı $5$'tir. Öbürleri için $h = 2$'dir ve katkıları $3$'tür. Bunlar birlikte $14$ ayrıttır.

$b = 1$ ise, her uca dört paralel ayrıtla bağlı bir yeni $q$ köşesi ve her uç çifti arasında iki paralel ayrıt alın. Çiftlerin katkısı $2 j (4 - j)$'dir ve $q$'nun en iyi tarafı $4 \max(j, 4 - j)$ verir. Toplam $j = 0$ ve $j = 2$ için $16$, $j = 1$ ve $j = 3$ için $18$'dir.

Demek ki $b = 0$ için sağlanan bir denklemin katkısı $16$, ihlal edilen birininki $14$'tür. $b = 1$ için sayılar $18$ ve $16$'dır. $M$, $b = 0$ olan denklemlerin sayısının $16$ katı artı $b = 1$ olanların sayısının $18$ katı olsun. O zaman en büyük kesimin $M - 2(m - k)$ ayrıtı vardır. Bu en az $M - 2\varepsilon m$ ya da en çok $M - (1 - 2\varepsilon) m$'dir. Denklemlerin en az yarısında $b = 0$'dır, dolayısıyla $M \leq 17m$ olur ve
$$
\frac{M - (1 - 2\varepsilon) m}{M - 2\varepsilon m} \leq \frac{17 - 1 + 2\varepsilon}{17 - 2\varepsilon} \to \frac{16}{17} .
$$
:::

Madde 3'teki iki küçük çizgeye *gadget* denir. Trevisan, Sorkin, Sudan ve Williamson, en iyi gadget'ların doğrusal programlamayla nasıl bulunacağını gösterdi ve $\frac{16}{17}$ sayısını elde etti [@trevisanetal2000]. Bu bölümün testleri $16$, $14$ ve $18$ sayılarını uçların bütün tarafları için kontrol eder.

Tablo sonuçları karşılaştırır. İkinci sütun bir algoritmanın ulaştığı, üçüncü sütun @cor:inap-hastad sonucunun dışladığı değerdir.

| Problem | Ulaşılan | Dışlanan |
|---|---|---|
| doğrusal denklemler, üç değişken | $\frac12$, rastgele atama | $\frac12 + \varepsilon$ |
| MAX-3SAT, tam olarak üç literal | $\frac78$, @exr:inap-random-assignment | $\frac78 + \varepsilon$ |
| köşe örtüsü | $2$, @exr:inap-vertex-cover-two | $\frac76 - \varepsilon$ |
| MAX-CUT | ortalama $0.878$, rastgele bitlerle, Kısım 12.8 | $\frac{16}{17} + \varepsilon$, burada $\frac{16}{17} = 0.941\dots$ |

İlk iki problem için sayılar buluşur: koşullu beklenen değerler yöntemiyle (@def:drnd-conditional-method) rastgele atama, rastgele bitleri olmayan bir algoritmaya dönüşür. Son ikisi için bu kitap aralarında bir boşluk bırakır. Kısım 12.8 ve 12.9, MAX-CUT için bu boşluk hakkındadır.

::: check chk:inap-hastad
1. $x + y + z = 1$ denklemi için 1. maddedeki dört tümceyi yazın.
2. Madde 3'te bütün denklemlerde $b = 1$ olsaydı hangi oran çıkardı?
3. Bir listede yalnızca iki değişkenli $x + y = 1$ denklemleri var. Hangi çizge için sağlanan denklemlerin en büyük sayısı en büyük kesime eşittir?
:::
