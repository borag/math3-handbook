---
title: "Kodlar ve düzelttikleri hatalar"
source: content/D5-coding-theory/01-codes-channel/03-chan-codes.md
source_hash: "c08c6b7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:chan-block-code (Blok kod)
$A$, $q \ge 2$ harfli bir alfabe ve $n \ge 1$ olsun. $A$ üzerinde uzunluğu $n$ olan bir **blok kod** (block code), boş olmayan bir $C \subseteq A^n$ alt kümesidir. Elemanlarına **kod kelimeleri** (codewords) denir. $q = 2$ olduğunda $C$'ye ikili, genel olarak $q$'lu kod deriz.
:::

::: lean def:chan-block-code
:::

Gönderen, $M$ iletiyi $M$ kod kelimesiyle birebir eşler. Kanal bir $y \in A^n$ kelimesi verir ve alıcı kod kelimesini tahmin etmelidir.

::: definition def:chan-min-distance (En küçük uzaklık)
En az iki kod kelimesi olan bir $C$ kodu için şu sayıya **en küçük uzaklık** (minimum distance) denir:
$$ d(C) = \min \{ d(c, c') : c, c' \in C, \ c \ne c' \} . $$
$q$ harf üzerinde, uzunluğu $n$, kod kelimesi sayısı $M$ ve en küçük uzaklığı $d$ olan bir kod bir $(n, M, d)_q$ kodudur; $q = 2$ olduğunda buna $(n, M, d)$ kodu denir.
:::

::: lean def:chan-min-distance
:::

$\{000, 111\}$ tekrar kodu bir $(3, 2, 3)$ kodudur ve aramanın 6 uzunluğunda bulduğu kod bir $(6, 8, 3)$ kodudur. A1'in Hamming kodu bir $(7, 16, 3)$ kodudur: paketin testi, kelimelerinin 120 ikilisinin hepsini kontrol eder. A1'in parite kodu (@ex:parity-code), yani uzunluğu 3 olan ve çift sayıda 1 içeren kelimeler, bir $(3, 4, 2)$ kodudur.

::: definition def:chan-rate (Oran ve göreli uzaklık)
$q$ harf üzerinde, uzunluğu $n$ ve kod kelimesi sayısı $M$ olan bir $C$ kodu alın. Bu **kodun oranı** (rate of a code) $R = (\log_q M)/n$'dir. $\delta = d(C)/n$ sayısına ise $C$ için **göreli uzaklık** (relative distance) denir.
:::

::: lean def:chan-rate
:::

$M = q^k$ kod kelimesi olan bir kod, $n$ harfte iletinin $k$ harfini taşır, bu yüzden $R = k/n$ olur. Hamming kodunun oranı $4/7$, göreli uzaklığı $3/7$'dir. Hem $R$'nin hem $\delta$'nın 1'e yakın olmasını isteriz; Bölüm 4 ikisinin birden 1'e yakın olamayacağını gösterir.

## En yakın kod kelimesine çözme

::: definition def:chan-nearest (En yakın kod kelimesine çözme)
$C \subseteq A^n$ bir kod olsun. **En yakın kod kelimesine çözme** (nearest codeword decoding), alınan bir $y \in A^n$ kelimesini, $d(y, c)$'nin olabildiğince küçük olduğu bir $c \in C$ kod kelimesine gönderir. Kod kelimeleri arasında eşitlik olduğunda çözücü bir başarısızlık bildirebilir ya da sabit bir kurala göre birini seçebilir.
:::

::: lean def:chan-nearest
:::

Bu kural, az hatanın çok hatadan daha olası olduğunu varsayar; @sec:chan-channel bunun ne zaman doğru olduğunu gösterir.

::: algorithm alg:chan-nearest (Aramayla en yakın kod kelimesine çözme)
1. $b \leftarrow$ yok ve $\mathit{best} \leftarrow \infty$ olsun
2. $C$'nin her $c_i$ kod kelimesi için, sırayla
3. | $e = d(c_i, y)$'yi hesaplayın
4. | $e < \mathit{best}$ ise $b \leftarrow i$, $\mathit{best} \leftarrow e$ olsun ve $b$'yi “en yakın tek” diye işaretleyin
5. | değilse ve $e = \mathit{best}$ ise $b$'yi “en yakın tek değil” diye işaretleyin
6. $b$'yi ve işaretini döndürün
:::

::: lean alg:chan-nearest
:::

```go file=examples/D5/channel/channel.go region=nearest
bestDist := math.MaxInt
for i, c := range code {
    d := Dist(c, y)
    if d < bestDist {
        best, bestDist, unique = i, d, true
    } else if d == bestDist {
        unique = false
    }
}
return best, unique
```

## Hataları saptamak ve düzeltmek

En az 1 ve en çok $s$ konumu değiştirilmiş bir kod kelimesi hiçbir zaman bir kod kelimesi değilse, $C$ kodu $s$ hatayı saptar. $d(y, c) \le t$ olan her $y$ ve her $c \in C$ için $c$, $y$'ye en yakın tek kod kelimesiyse, en yakın kod kelimesine çözme $t$ hatayı düzeltir.

::: theorem thm:chan-correct-detect (Saptama ve düzeltme)
$C$, en küçük uzaklığı $d$ olan bir kod olsun.

1. $d \ge s + 1$ ise $C$, $s$ hatayı saptar.
2. $d \ge 2t + 1$ ise en yakın kod kelimesine çözme $t$ hatayı düzeltir.
:::

::: proof
1\. madde için $y$, $c \in C$'den $1 \le i \le s$ olmak üzere $i$ konumda farklı olsun. O zaman $y \ne c$ ve $d(y, c) \le s < d$'dir, dolayısıyla $y \notin C$.

2\. madde için $d(y, c) \le t$ ve $c' \ne c$ başka bir kod kelimesi olsun. Üçgen eşitsizliği şunu verir:
$$ 2t + 1 \le d(c, c') \le d(c, y) + d(y, c') \le t + d(y, c') , $$
dolayısıyla $d(y, c') \ge t + 1 > d(y, c)$.
:::

::: lean thm:chan-correct-detect
:::

Demek ki $c \in C$ için $B(c, t)$ yuvarları kesişmez ve çözücü, @fig:chan-balls ile gösterildiği gibi, her yuvarı merkezine gönderir. İki sınır da keskindir: $d$ hata bir kod kelimesini başka bir kod kelimesine dönüştürebilir ve $2t \ge d$ olan $t$ hata yarı yolda durabilir (@exr:chan-correct-sharp).

::: figure fig:chan-balls {fig=d5-chan-balls width=1}
Aralarındaki uzaklık en az $2t + 1$ olan kod kelimelerinin (noktalar) $t$ yarıçaplı yuvarları ayrıktır. En çok $t$ hatası olan bir $y$ kelimesi, gönderilen kod kelimesinin yuvarında kalır. Gri bölgedeki kelimelerin her kod kelimesine uzaklığı $t$'den büyüktür.
:::

::: example ex:chan-no-six (Uzunluğu 6 olan hiçbir kod 4 biti bir hataya karşın taşımaz)
Uzunluğu 6 olan, 16 kod kelimeli ve bir hatayı düzelten bir ikili kod için, @sec:chan-opening kısmında gösterildiği gibi, $d \ge 3$ olur. 1 yarıçaplı 16 yuvarı kesişmez ve her biri $V_2(6, 1) = 7$ kelime içerir. Bu 112 kelime gerektirir, ama yalnızca $2^6 = 64$ kelime vardır. 7 uzunluğu için $16 \cdot 8 = 2^7$'dir, dolayısıyla Hamming kodunun yuvarları uzunluğu 7 olan bütün kelimeleri doldurur. Bölüm 3 böyle kodlara mükemmel der.
:::

::: example ex:chan-detect-correct (Her kodun yaptığı)
Parite kodu için $d = 2$'dir, dolayısıyla bu kod, A1'in bulduğu gibi, bir hatayı saptar ve hiçbir hatayı düzeltmez. Hamming kodu için $d = 3$'tür, dolayısıyla bu kod iki hatayı saptar ya da bir hatayı düzeltir, ama ikisini aynı anda yapmaz. İki hata $0000000$'ı $1100000$'a dönüştürür; bu bir kod kelimesi değildir, dolayısıyla hatalar saptanır. Ama çözücü $1100000$'ı $1110000$ kod kelimesine gönderir ve bu yanlıştır.
:::

## Silintiler

Bazı kanallar bir harfi kaybeder ve alıcı onun yerinde bir $?$ işareti, yani bir silinti görür. Alıcı silintilerin nerede olduğunu bilir ve bu, silintilerin bedelini hataların bedelinin yarısına indirir.

::: proposition prop:chan-erasures (Hatalar ve silintiler)
$C$'nin en küçük uzaklığı $d$ olsun. $2t + e \le d - 1$ olmak üzere, bir $c$ kod kelimesinin gönderildiğini, $e$ konumunun silindiğini ve öteki konumların en çok $t$ tanesinin yanlış olduğunu varsayın. O zaman $c$, silinmeyen konumlarda $y$'ye en yakın tek kod kelimesidir. Özel olarak $d \ge e + 1$ olduğunda $C$, $e$ silintiyi düzeltir.
:::

::: proof
$d_S(u, v)$, $u$ ile $v$'nin, silinmeyen $n - e$ konumdan oluşan $S$ içinde farklı olduğu konumları saysın. $c \ne c'$ kod kelimelerinin farklı olduğu konumların en çok $e$ tanesi $S$'nin dışındadır, dolayısıyla $d_S(c, c') \ge d - e \ge 2t + 1$. $d_S$ uzaklığı üçgen eşitsizliğini sağlar, bu yüzden @thm:chan-correct-detect teoreminin 2. maddesinin ispatı $d_S$ için de geçerlidir.
:::

::: lean prop:chan-erasures
:::

Hamming kodu iki silintiyi ya da bir hatayı düzeltir, ama birlikte gelen bir silinti ile bir hatayı bazı durumlarda düzeltemez. $0000000$'ı gönderin, 1. biti silin ve 2. biti çevirin. Alınan $?100000$ kelimesi, silinmeyen konumlarda $0000000$'dan ve $1110000$'dan yalnız birer yerde farklıdır. Paketin `NearestErasures` fonksiyonu bu biçimde çözer.

::: check chk:chan-codes
1. @sec:chan-opening kısmındaki $(6, 8, 3)$ kodunun oranını, en küçük uzaklığını ve göreli uzaklığını bulun.
2. Bir kodun en küçük uzaklığı 7'dir. @prop:chan-erasures önermesinin izin verdiği, $t \ge 1$ olan $(t, e)$ ikililerini listeleyin.
3. Aralarındaki uzaklık 4 olan iki kod kelimesi bulunan hiçbir kod neden iki hatayı düzeltemez?
:::
