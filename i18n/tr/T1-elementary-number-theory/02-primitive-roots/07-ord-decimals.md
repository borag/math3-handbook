---
title: Ondalık periyotlar ve Artin sanısı
source: content/T1-elementary-number-theory/02-primitive-roots/07-ord-decimals.md
source_hash: "e82fd72a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1'i 7'ye uzun bölmeyle bölün: $1/7 = 0.142857\,142857\ldots$ ve altı basamaklık blok sonsuza kadar tekrar eder. 1'i 13'e bölün: $1/13 = 0.076923\,076923\ldots$, yine altı basamaklık bir blok. Neden altı ve hangi asallar en uzun blokları verir?

$n \geq 2$ ve $\gcd(n, 10) = 1$ olsun. $1/n$ sayısının ondalık basamaklarının ilk basamaktan başlayarak $j$ periyoduyla tekrar ettiği en küçük $j \geq 1$ sayısına $1/n$ sayısının **ondalık periyot**u (decimal period) denir.

::: proposition prop:ord-decimal-period (Periyot bir mertebedir)
$n \geq 2$ ve $\gcd(n, 10) = 1$ olsun. O zaman $1/n$ sayısının ondalık basamakları ilk basamaktan başlayarak tekrar eder ve $1/n$ sayısının ondalık periyodu $\operatorname{ord}_n(10)$'a eşittir.
:::

::: proof
$k = \operatorname{ord}_n(10)$ olsun. O zaman $n$, $10^k - 1$ sayısını böler. $0 < c < 10^k$ olmak üzere $10^k - 1 = nc$ yazalım. Böylece şu eşitlik elde edilir:
$$
\frac{1}{n} = \frac{c}{10^k - 1} = c \left(10^{-k} + 10^{-2k} + 10^{-3k} + \cdots\right),
$$
ve $1/n$ sayısının basamakları, gerekirse başına sıfırlar konmuş $c$ sayısının $k$ basamağının sonsuza kadar tekrarıdır. Tersine, basamakların ilk basamaktan başlayarak $j$ periyoduyla ve $B$ bloğuyla tekrar ettiğini varsayalım. O zaman $10^j/n - 1/n = B$ bir tam sayıdır, yani $n \mid 10^j - 1$ olur ve mertebenin tanımına göre $j \geq k$ bulunur. Demek ki en küçük periyot $k$'dir.
:::

$n = 7$ için $10^6 - 1 = 999\,999 = 7 \cdot 142857$ ve blok $142857$'dir. $p \neq 2, 5$ olan bir asal için periyot $p - 1$ sayısını böler ve periyot ancak ve ancak 10, $p$ modülünde bir ilkel kökse $p - 1$'e eşittir. O zaman $1/p$ mümkün olan en uzun periyoda sahiptir. Bu asallara tam periyotlu asallar denir. 200'ün altında bunlar 7, 17, 19, 23, 29, 47, 59, 61, 97, 109, 113, 131, 149, 167, 179, 181 ve 193'tür. Diğer asalların periyotları kısadır: $1/11 = 0.0909\ldots$ sayısının periyodu 2, $1/37 = 0.027027\ldots$ sayısının periyodu 3, $1/101$ sayısının periyodu 4'tür. @fig:ord-decimal-periods içindeki resim, 200'ün altındaki asalların periyotlarını gösterir.

::: figure fig:ord-decimal-periods {fig=t1-ord-decimal-periods width=0.95}
2 ve 5 dışındaki $p < 200$ asalları için $1/p$ sayısının ondalık periyodu. Her nokta $p - 1$ doğrusunun üzerinde ya da altında, $p - 1$ sayısının bir böleninde durur. On yedi tam periyotlu asal (turuncu) doğrunun üzerindedir.
:::

Aynısı her $b$ tabanında geçerlidir. $b$ tabanında $1/p$ sayısının periyodu $\operatorname{ord}_p(b)$ değeridir. 2 tabanında tam periyotlu asallar, 2'nin ilkel kök olduğu asallardır.

## Artin sanısı

Sonsuz sayıda tam periyotlu asal var mıdır? @fig:ord-decimal-periods içindeki resimde bunlar asalların üçte birinden fazladır. $10^5$'in altındaki asallardan $\%37.7$'si için 10, $\%37.6$'sı için 2 bir ilkel köktür. Sonsuz sayıda oldukları bir sanıdır ve bu kısmın sonu bilinenleri söyler.

::: remark rem:ord-artin (Sanının ifadesi)
$a$, $-1$ olmayan ve tam kare olmayan bir tam sayı olsun. O zaman $a$, sonsuz sayıda asal modülünde bir ilkel köktür.
:::

İki istisna gereklidir. $-1$ tersinir elemanının mertebesi en çok 2'dir. $a = b^2$ tam karesi için, $b$'yi bölmeyen ve tek sayı olan her $p$ asalı için $a^{(p-1)/2} = b^{p-1} \equiv 1$ olur, dolayısıyla mertebesi en çok $(p - 1)/2$'dir. Emil Artin, **Artin sanısı**nı (Artin's conjecture) 1927'de ortaya attı. Ayrıca $a$'nın ilkel kök olduğu asalların oranı için bir tahmin de verdi. $a = 2$ ve $a = 10$ için tahmini yaklaşık $0.3739558$'dir ve bu, yukarıdaki sayımlara yakındır.

Bilinenler daha azdır ve bu kitaptaki her şeyden daha zordur. 1967'de Christopher Hooley, sanıyı Artin'in oranıyla birlikte, sayı cisimlerine bağlı fonksiyonların sıfırları hakkında ispatlanmamış bir iddia olan genelleştirilmiş Riemann hipotezi altında ispatladı [@hooley1967]. 1986'da Roger Heath-Brown, ispatlanmamış hiçbir hipotez olmadan, sanıyı sağlamayan $a$ asallarının en çok iki tane olduğunu ispatladı [@heathbrown1986]. Yani 2, 3 ve 5'ten en az biri sonsuz sayıda asal modülünde bir ilkel köktür. Ama hiçbir $a$ için, 2 için bile, hakem değerlendirmesinden geçmiş bir ispat Aralık 2026 itibarıyla bilinmemektedir. OpenAI'ın 4 Ekim 2026 tarihli bir ön baskısı, $-1$ ve tam kareler dışındaki her $a$ tam sayısının sonsuz sayıda asal modülünde bir ilkel kök olduğunu öne sürüyor [@openai2026l]. Ön baskı Artin'in oranını öne sürmez. 11 Aralık 2026 tarihli ikinci bir ön baskı, Hooley'nin kullandığı hipotezi öne sürüyor [@openai2026da]. Bu satırlar yazılırken iki ön baskı da hakem değerlendirmesinden geçmemiştir ve bu bölüm onları kullanmaz.

::: check chk:ord-decimals
1. @prop:ord-decimal-period ile $1/21$ ve $1/27$ sayılarının ondalık periyotlarını bulun.
2. 4 neden tek sayı olan hiçbir asal modülünde ilkel kök değildir?
3. $10^5 - 1 = 99\,999 = 9 \cdot 41 \cdot 271$ eşitliğini kullanarak $1/p$ sayısının periyodunun 5 olduğu asalları bulun.
:::
