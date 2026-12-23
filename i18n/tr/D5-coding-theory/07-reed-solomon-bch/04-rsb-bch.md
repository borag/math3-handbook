---
title: "BCH kodları"
source: content/D5-coding-theory/07-reed-solomon-bch/04-rsb-bch.md
source_hash: "1029a279"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 7.3'teki ispat ardışık sıfırlardan oluşan bir dizi kullandı. Ardışık bir sıfır dizisi, her cisim üzerinde, her devirli kod için bir uzaklık verir.

## Ardışık sıfırlardan bir sınır

::: theorem thm:rsb-bch-bound (BCH sınırı)
$\gcd(n, q) = 1$ olsun ve $\alpha$, $\mathbb{F}_q$'nun bir genişlemesinde mertebesi $n$ olan bir eleman olsun. $C \ne \{0\}$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve $\alpha$'ya göre tanımlayıcı kümesi $T$ olan devirli bir kod olsun. Bir $b \in \mathbb{Z}$ ve $2 \le \delta \le n$ olan bir $\delta$ için $T$, ardışık $\delta - 1$ tane
$$ b, \ b + 1, \ \dots, \ b + \delta - 2 \pmod n $$
üssünü içeriyorsa $C$'nin en küçük uzaklığı en az $\delta$'dır.
:::

::: lean thm:rsb-bch-bound
:::

Buna **BCH sınırı** (BCH bound) denir. Dizi $n - 1$'den 0'a geçebilir.

::: proof
Bir $c \ne 0$ kod kelimesinin ağırlığının $w \le \delta - 1$ olduğunu ve sıfırdan farklı harflerinin $i_1, \dots, i_w$ konumlarında bulunduğunu varsayın. $X_r = \alpha^{i_r}$ olsun. Bu elemanlar birbirinden ve sıfırdan farklıdır. @thm:cycc-zeros gereğince $0 \le s \le \delta - 2$ için $c(\alpha^{b+s}) = 0$'dır. Bu denklemlerin ilk $w$ tanesini kullanın:
$$ \sum_{r=1}^{w} c_{i_r} X_r^b \, X_r^s = 0 \qquad (s = 0, 1, \dots, w - 1) . $$ {#eq:rsb-bch-system}
Bu, $c_{i_r} X_r^b$ sayıları için doğrusal bir sistemdir ve matrisi bir Vandermonde matrisidir. @prop:rsb-vandermonde gereğince tersinirdir. Demek ki her $r$ için $c_{i_r} X_r^b = 0$ ve $c_{i_r} = 0$'dır; bu bir çelişkidir.
:::

::: example ex:rsb-golay-bound (Golay kodu)
@prop:cycc-golay-cyclic önermesindeki devirli Golay kodunun 23 modülündeki tanımlayıcı kümesi $T = \{1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18\}$'dir. $1, 2, 3, 4$ dizisi, Bölüm 6'nın söz verdiği gibi, $d \ge 5$ verir. Gerçek değer 7'dir ve karekök sınırı (@thm:cycc-square-root) $d \ge 7$ olduğunu ispatlar. Demek ki en uzun ardışık dizi bazı kodlarda gerçek uzaklığı vermez.
:::

## Tasarlanan uzaklığı olan kodlar

Şimdi diziden başlayın. Onu içeren en küçük tanımlayıcı küme en büyük kodu verir.

::: definition def:rsb-bch (BCH kodu)
$\gcd(n, q) = 1$ olsun, $\alpha$'nın $\mathbb{F}_q$'nun bir genişlemesindeki mertebesi $n$ olsun ve $2 \le \delta \le n$ ile $b \in \mathbb{Z}$ olsun. $\mathbb{F}_q$ üzerinde uzunluğu $n$, **tasarlanan uzaklık** (designed distance) değeri $\delta$ ve başlangıcı $b$ olan **BCH kodu** (BCH code), tanımlayıcı kümesi aşağıdaki küme olan devirli koddur:
$$ T = K_b \cup K_{b+1} \cup \dots \cup K_{b + \delta - 2} . $$ {#eq:rsb-bch-set}
Burada $K_s$, $q$'nun $n$ modülündeki, $s$'yi içeren siklotomik yan kümesidir.
:::

::: lean def:rsb-bch
:::

Bir başlangıç belirtmezsek $b = 1$'dir. Bu durumda $0 \notin T$'dir, çünkü bir yan küme yalnızca $\{0\}$ ise 0'ı içerir. Demek ki kod $11 \cdots 1$ kelimesini içerir ve $\{0\}$ değildir. Tasarlanan uzaklık koda değil, kuruluşa aittir. $\delta$'nın iki değeri aynı kodu verebilir ve en küçük uzaklık $\delta$'dan büyük olabilir. Sınır $d \ge \delta$ olduğunu söyler.

$q - 1 = n$ için her yan kümenin tek bir elemanı vardır ve $q \ge 3$ için, @thm:rsb-cyclic-rs gereğince, tasarlanan uzaklığı $\delta$ olan BCH kodu $\operatorname{RS}_q[n, n - \delta + 1]$'dir.

::: proposition prop:rsb-bch-dimension (Bir BCH kodunun boyutu) {lean="none: rests on thm:cycc-zeros"}
$m$, $q$'nun $n$ modülündeki mertebesi olsun. Tasarlanan uzaklığı $\delta$ olan bir BCH kodunun boyutu en az $n - m(\delta - 1)$'dir. $q = 2$, $b = 1$ ve $\delta = 2t + 1 \le n$ için boyut en az $n - mt$'dir.
:::

::: proof
@thm:cycc-zeros gereğince boyut $n - |T|$'dir ve her yan kümenin en çok $m$ elemanı vardır (@prop:ffc-coset-degree). Bu, birinci iddiayı verir. $q = 2$ için $K_{2i} = K_i$'dir. Demek ki çift sayı olan üsler hiçbir şey eklemez ve $T = K_1 \cup K_3 \cup \dots \cup K_{2t-1}$, $t$ yan kümenin birleşimidir.
:::

Sınır negatifse ya da 0 ise hiçbir şey söylemez.

::: algorithm alg:rsb-bch (Bir BCH kodunun üreteç polinomu)
1. girdi: $q$, mertebesi $n$ olan bir $\alpha$ elemanı, $b$ başlangıcı ve $\delta$ tasarlanan uzaklığı
2. $T \leftarrow \varnothing$ ve $g \leftarrow 1$
3. $i = b, b + 1, \dots, b + \delta - 2$ için, $i \bmod n \notin T$ ise:
4. $M_i$, $\alpha^i$'nin $\mathbb{F}_q$ üzerindeki minimal polinomu olmak üzere $g \leftarrow g \, M_i$
5. $T \leftarrow T \cup K_i$
6. çıktı: $T$ ve $g$
:::

Programda cisim $\alpha$'yı içerir ve `MinPoly`, Bölüm 5'teki fonksiyondur.

```go file=examples/D5/rs/rs.go region=bch
g = gf.Poly{1}
for i := b; i <= b+delta-2; i++ {
    s := i % n
    if slices.Contains(zeros, s) {
        continue // a conjugate of an earlier zero
    }
    g = f.PolyMul(g, f.MinPoly(f.Pow(alpha, s), q))
    for j := s; !slices.Contains(zeros, j); j = j * q % n {
        zeros = append(zeros, j)
    }
}
```

## Uzunluk 15 ve 31

@ex:ffld-f16 örneğindeki $\alpha \in \mathbb{F}_{16}$ ile $q = 2$ ve $n = 15$ alın. Yan kümeler $K_1 = \{1, 2, 4, 8\}$, $K_3 = \{3, 6, 9, 12\}$, $K_5 = \{5, 10\}$, $K_7 = \{7, 11, 13, 14\}$ ve $K_0 = \{0\}$'dır. @fig:rsb-bch bunların üç birleşimini gösterir.

::: figure fig:rsb-bch {fig=d5-rsb-bch width=1}
$\delta = 3$, $5$ ve $7$ için uzunluğu 15 olan ikili BCH kodlarının tanımlayıcı kümeleri. Dolu noktalar $T$'deki üslerdir. Yay, kuruluşun istediği $1, \dots, \delta - 1$ dizisini işaretler.
:::

::: example ex:rsb-fifteen (Uzunluğu 15 olan üç kod)
$\delta = 3$ için 1 ve 2 üsleri gerekir. Bunlar $K_1$'dedir, dolayısıyla boyut $15 - 4 = 11$'dir ve bir sonraki önerme bunun bir Hamming kodu olduğunu gösterir. $\delta = 5$ için 1'den 4'e kadar olan üsler gerekir. Bunlar $K_1 \cup K_3$'tedir, dolayısıyla boyut $15 - 8 = 7$'dir. Program şunu bulur:
$$ g = 1 + x^4 + x^6 + x^7 + x^8 . $$
Sınır $d \ge 5$ verir ve $g$, ağırlığı 5 olan bir kod kelimesidir. Demek ki bu bir $[15, 7, 5]$ kodudur. $\delta = 7$ için $K_5$'i ekleriz. Boyut 5'tir ve $g = 1 + x + x^2 + x^4 + x^5 + x^8 + x^{10}$'un ağırlığı 7'dir. Demek ki bu bir $[15, 5, 7]$ kodudur. Uzunluk 15 ve $d = 5$ için Hamming sınırı en çok 270 kelimeye izin verir, birinci kodun ise 128 kelimesi vardır.
:::

::: proposition prop:rsb-hamming-bch (Hamming kodları BCH kodlarıdır) {lean="none: rests on prop:cycc-hamming-cyclic"}
$m \ge 2$ ve $n = 2^m - 1$ olsun ve $\alpha$, $\mathbb{F}_{2^m}^\times$ grubunu üretsin. Uzunluğu $n$ ve tasarlanan uzaklığı 3 olan ikili BCH kodu $\operatorname{Ham}(m, 2)$ koduna denktir.
:::

::: proof
Tanımlayıcı küme $K_1 \cup K_2 = K_1$'dir. Bu, @prop:cycc-hamming-cyclic önermesindeki koddur.
:::

Aşağıdaki tablo, tek sayı olan $\delta = 2t + 1$ değerleri için uzunluğu 31 olan ikili BCH kodlarını listeler. Çift sayı olan bir $\delta$, $\delta + 1$ ile aynı kodu verir, çünkü yeni $\delta$ üssü $K_{\delta/2}$'dedir. Program, sayısı en çok $2^{26}$ olan bütün kod kelimelerini dolaşarak gerçek en küçük uzaklık $d$'yi buldu.

| $\delta$ | $k$ | $n - mt$ | $d$ |
| --- | --- | --- | --- |
| 3 | 26 | 26 | 3 |
| 5 | 21 | 21 | 5 |
| 7 | 16 | 16 | 7 |
| 9 | 11 | 11 | 11 |
| 11 | 11 | 6 | 11 |
| 13 | 6 | 1 | 15 |
| 15 | 6 | $-4$ | 15 |
| 17-31 | 1 | negatif | 31 |

$\delta = 9$ için üsler 1'den 8'e kadardır. $K_5 = \{5, 10, 20, 9, 18\}$ yan kümesi 9 ve 10'u da içerir, dolayısıyla ardışık dizinin uzunluğu 10'dur. Kod, $\delta = 11$ için olanla aynıdır. $\delta = 5$ için, 10 denetim bitiyle iki hatayı düzelten $[31, 21, 5]$ kodunu elde ederiz.

::: check chk:rsb-bch
1. Uzunluğu 15 olan ikili devirli bir kodun tanımlayıcı kümesi $\{0\} \cup K_1$'dir. BCH sınırı hangi uzaklığı verir?
2. Uzunluğu 63 ve $\delta = 5$ olan ikili BCH kodunun boyutunu bulun. 63 modülünde $K_3$ yan kümesinin 6 elemanı vardır.
3. @thm:rsb-bch-bound neden $C \ne \{0\}$ olmasını gerektirir? $T$, hangi devirli kod için ardışık $n$ üs içerir?
:::
