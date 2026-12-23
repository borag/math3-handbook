---
title: "Uzayı dolduran yuvarlar"
source: content/D5-coding-theory/03-hamming-golay/01-hgol-opening.md
source_hash: "f7199d76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$t$ hatayı düzelten bir kodun, kod kelimelerinin etrafındaki $t$ yarıçaplı yuvarları ayrıktır (@thm:chan-correct-detect). Çoğu zaman birçok kelime hiçbir yuvarda değildir. Yuvarlar bütün uzayı doldurabilir mi?

::: definition def:hgol-perfect (Mükemmel kod)
$A$, $q$ harfli bir alfabe ve $0 \le t \le n$ olsun. $A^n$'nin her kelimesi tek bir $c$ kod kelimesinin $B(c, t)$ yuvarındaysa, $C \subseteq A^n$ blok koduna, yarıçapı $t$ olan bir **mükemmel kod** (perfect code) denir.
:::

::: lean def:hgol-perfect
:::

A1'in $[7, 4, 3]$ kodu $t = 1$ ile bu özelliği taşır. $d = 3$ olduğu için 16 yuvarı kesişmez. Her yuvarda $1 + 7 = 8$ kelime vardır ve $16 \cdot 8 = 128 = 2^7$'dir, dolayısıyla açıkta kelime kalmaz (@fig:hgol-tiling).

::: figure fig:hgol-tiling {fig=d5-hgol-tiling width=1}
$\mathbb{F}_2^7$'nin 128 kelimesi, 8 noktalı 16 yıldız olarak. Her yıldızın merkezi $[7, 4]$ kodunun bir kod kelimesidir ve bu kelime yıldızın altında yazılıdır; çevresindeki 7 nokta, ona uzaklığı 1 olan kelimelerdir.
:::

Aynı sayım genel olarak da işler. $C$'nin $M \ge 2$ kod kelimesi olsun ve en küçük uzaklığı $d$ olsun.

$d \ge 2t + 1$ ise $t$ yarıçaplı yuvarlar ayrıktır ve toplam $M \, V_q(n, t)$ kelime içerir. Demek ki $C$, ancak ve ancak aşağıdaki eşitlik sağlanıyorsa $t$ yarıçapıyla mükemmeldir:
$$ M \, V_q(n, t) = q^n . $$ {#eq:hgol-perfect-count}

Tersine, $C$ kodu $t$ yarıçapıyla mükemmelse $d = 2t + 1$'dir. Önce $c \ne c'$, $d(c, c') \le 2t$ olan kod kelimeleri olsun. $c$'yi harf harf $c'$'ye dönüştürün. $\min(t, d(c, c'))$ değişiklikten sonra, her ikisine de uzaklığı en çok $t$ olan bir kelime elde ederiz ve bu kelime iki yuvardadır. Bu bir çelişkidir, dolayısıyla $d \ge 2t + 1$. Özel olarak $t < n$'dir, dolayısıyla $c$'ye uzaklığı $t + 1$ olan bir $y$ kelimesi vardır. Bu kelime başka bir $c'$ kod kelimesinin yuvarındadır ve $d(c, c') \le (t + 1) + t$ olur. Demek ki $d \le 2t + 1$.

Demek ki en az iki kelimesi olan bir mükemmel kodun en küçük uzaklığı tek sayıdır.

## Aşikâr mükemmel kodlar

Üç tür mükemmel kod hiç emek istemez.

1. $t = 0$ ile bütün $A^n$ uzayı.
2. $t = n$ ile bir tek kelimesi olan bir kod.
3. Uzunluğu $n = 2t + 1$ tek sayısı olan ikili tekrar kodu. Uzunluğu tek sayı olan bir kelimede ya 0'lar 1'lerden çoktur ya da 1'ler 0'lardan çoktur. Demek ki $00 \dots 0$ ve $11 \dots 1$ kelimelerinden tam olarak birinin ona uzaklığı en çok $t$'dir.

Bunlara aşikâr mükemmel kodlar denir. $q \ge 3$ harfli bir alfabe üzerinde, uzunluğu $n \ge 3$ olan bir tekrar kodu mükemmel değildir. Çift $n$ sayıları için $d = n$ uzaklığı çift sayıdır. $n = 3$ için $012$ kelimesinin her $aaa$ kelimesine uzaklığı en az 2'dir; tek sayı olan öteki uzunlukları @chk:hgol-opening ele alır.

## Mükemmel bir çözücü ne yapar?

Bir mükemmel kod, alınan her $y$ kelimesini, yuvarı $y$'yi içeren kod kelimesine çözer. Hiçbir zaman başarısızlık bildirmez. En çok $t$ hata olursa sonuç doğrudur. $t$'den çok hata olursa $y$, gönderilen kelimenin yuvarının dışındadır, dolayısıyla sonuç her zaman yanlıştır.

İkili simetrik kanal için bu, bir sınır yerine kesin bir formül verir. Yanlış sonuç olasılığı şudur:
$$ 1 - \sum_{i=0}^{t} \binom{n}{i} p^i (1 - p)^{n - i} . $$ {#eq:hgol-fail}
$p = 0.01$'de $[7, 4]$ kodu $0.0020$ olasılıkla başarısız olur. Kodsuz gönderilen dört bit, $1 - 0.99^4 = 0.039$ olasılıkla hatalı ulaşır.

::: pitfall pit:hgol-perfect-best (Mükemmellik sayımla ilgilidir)
“Mükemmel” sözcüğü, yuvarların uzayı doldurduğunu söyler. Kodun bir kanal için en iyi kod olduğunu söylemez. Uzunluğu 127 olan Hamming kodu mükemmeldir ve $p = 0.01$'de $0.36$ olasılıkla başarısız olur. Bu ciltteki iyi kodların büyük bölümü mükemmel değildir.
:::

@eq:hgol-perfect-count gereğince $V_q(n, t)$ sayısı $q^n$'yi bölmelidir. $q = 2$ ve $t = 1$ için bu, $n + 1$'in 2'nin bir kuvveti olduğunu söyler. Sonraki kısım, böyle her $n \ge 3$ için bir kod olduğunu gösterir.

::: check chk:hgol-opening
1. $t = 1$ olan bir ikili mükemmel kodun uzunluğu 6 olabilir mi? 31 olabilir mi ve bu durumda kaç kelimesi olur?
2. İkili alfabe üzerinde, uzunluğu 9 olan bir mükemmel kodun 2 kelimesi vardır. $t$ ve $d$'yi bulun.
3. $n = 2t + 1 \ge 3$ ve $q \ge 3$ olsun. $\{0, \dots, q - 1\}^n$ içinde, her $aa \dots a$ kelimesine uzaklığı $t$'den büyük olan bir kelime bulun.
:::
