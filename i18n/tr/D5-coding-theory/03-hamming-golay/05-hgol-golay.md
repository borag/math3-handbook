---
title: "İkili Golay kodu"
source: content/D5-coding-theory/03-hamming-golay/05-hgol-golay.md
source_hash: "aa0776cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$t = 3$ ve $n = 23$ için yuvarın büyüklüğü şudur:
$$ V_2(23, 3) = 1 + 23 + 253 + 1771 = 2048 = 2^{11} . $$ {#eq:hgol-ball-23}
Demek ki $d = 7$ olan $2^{12}$ kod kelimesi $\mathbb{F}_2^{23}$'ü doldururdu. Sayım böyle bir kodun var olduğunu söylemez. Biz bir tane kuruyoruz. İş, kodun öz-dual olduğu 24 uzunluğunda yapılır.

## 11 modülündeki karelerden bir matris

$1, \dots, 10$ sayılarının 11 modülündeki kareleri $1, 4, 9, 5, 3, 3, 5, 9, 4, 1$'dir. $Q = \{1, 3, 4, 5, 9\}$ bu karelerin kümesi ve $D = \{0\} \cup Q$ altı elemanlı bir küme olsun.

::: definition def:hgol-golay (İkili Golay kodları)
$B$, $\mathbb{F}_2$ üzerinde, satırları ve sütunları $0, \dots, 11$ diye numaralanmış ve elemanları aşağıdaki gibi olan $12 \times 12$ matris olsun:

- $b_{00} = 0$, ve $i, j \ge 1$ için $b_{0j} = b_{i0} = 1$;
- $i, j \ge 1$ için, ancak ve ancak $j - i$ 11 modülünde $D$'deyse $b_{ij} = 1$.

Üreteç matrisi $[\, I_{12} \mid B \,]$ olan ikili koda **genişletilmiş Golay kodu** (extended Golay code) denir ve bu kod $\mathcal{G}_{24}$ ile gösterilir. $\mathcal{G}_{24}$'ün 24. konumda delinmiş kodu olan $\mathcal{G}_{23}$'e **ikili Golay kodu** (binary Golay code) denir.
:::

::: lean def:hgol-golay
:::

$B$'nin $1, \dots, 11$ satırları, birinci sütun olmadan, bir tek satırın kaydırmalarıdır; dolayısıyla $B$'nin bu parçası dolaşımlı bir matristir (@fig:hgol-golay-matrix).

::: figure fig:hgol-golay-matrix {fig=d5-hgol-golay-matrix width=1}
$\mathcal{G}_{24}$'ün $[\, I_{12} \mid B \,]$ üreteç matrisi. Koyu bir hücre 1'dir. $B$'nin birinci satırı ve birinci sütunu kenarı oluşturur. Geri kalanında her satır, üstündeki satırın bir adım kaydırılmış hâlidir ve bunların ilkinin 1'leri $D = \{0, 1, 3, 4, 5, 9\}$'dadır.
:::

::: algorithm alg:hgol-golay (Genişletilmiş Golay kodunun üreteç matrisi)
Çıktı: $[\, I_{12} \mid B \,]$'nin $g_0, \dots, g_{11}$ satırları.

1. $x = 0, \dots, 10$ için 11 modülündeki $x^2$ kalanlarını işaretleyin
2. $i = 0, \dots, 11$ için
3. | $g_i$, $i + 1$ konumunda 1 olan birim kelime olsun
4. | $j = 0, \dots, 11$ için
5. | | $i$ ile $j$'den yalnızca biri 0 ise $g_i$'nin $13 + j$ konumuna 1 koyun
6. | | $i, j \ge 1$ ise ve $j - i$ 11 modülünde işaretliyse $g_i$'nin $13 + j$ konumuna 1 koyun
:::

::: lean alg:hgol-golay
:::

```go file=examples/D5/golay/golay.go region=golay
var square [11]bool // 0 and the squares 1, 3, 4, 5, 9 modulo 11
for x := range 11 {
    square[x*x%11] = true
}
for i := range 12 {
    g[i] = 1 << i // the identity matrix
    for j := range 12 {
        border := (i == 0) != (j == 0)
        circulant := i > 0 && j > 0 && square[(j-i+11)%11]
        if border || circulant {
            g[i] |= 1 << (12 + j)
        }
    }
}
```

## Kod öz-dualdir

Dolaşımlı matrisin iki satırının ortak 1'lerinin sayısı $D$'deki farklara bağlıdır.

::: proposition prop:hgol-golay-self-dual (Genişletilmiş Golay kodu öz-dualdir)
1. 11 modülünde her $a \not\equiv 0$ için $x - y \equiv a$ olan tam olarak 3 tane $(x, y) \in D \times D$ ikilisi vardır.
2. $\mathbb{F}_2$ üzerinde $B B^{\mathsf T} = I_{12}$'dir.
3. $\mathcal{G}_{24}$ bir öz-dual $[24, 12]$ kodudur ve bütün ağırlıkları 4'e bölünür.
:::

::: proof
*Madde 1.* $N(a)$ bu ikililerin sayısı olsun. $x$ ile $y$'nin yer değiştirmesi $N(-a) = N(a)$ verir. $s \in Q$ olsun. Sıfırdan farklı iki karenin çarpımı sıfırdan farklı bir karedir, dolayısıyla $s$ ile çarpma $Q$'yu $Q$ üzerine ve $D$'yi $D$ üzerine gönderir. Farkı $a$ olan ikilileri, farkı $sa$ olan ikililer üzerine gönderir. Demek ki $N(sa) = N(a)$'dır ve $a = 1$ ile her $s \in Q$ için $N(s) = N(1)$ elde ederiz. Şimdi $-1 \equiv 10$, $Q$'da değildir ve $1, 3, 4, 5, 9$ sayılarının ters işaretlileri $10, 8, 7, 6, 2$'dir. Demek ki her $a \not\equiv 0$ ya $Q$'dadır ya da $-Q$'dadır ve on $N(a)$ sayısının hepsi eşittir. $x \ne y$ olan $6 \cdot 5 = 30$ ikili vardır. Demek ki $N(a) = 3$'tür.

*Madde 2.* $B B^{\mathsf T}$'nin $i$ ve $i'$ satırlarına karşılık gelen elemanı, ortak 1'lerin 2 modülündeki sayısıdır.

- 0 numaralı satırda on bir tane 1, $i \ge 1$ satırında $1 + 6 = 7$ tane 1 vardır. İkisi de tek sayıdır, dolayısıyla köşegen elemanları 1'dir.
- $b_{00} = 0$ olduğu için, 0 numaralı satır ile $i \ge 1$ satırı dolaşımlı parçanın altı 1'ini paylaşır. Bu çift sayıdır, dolayısıyla eleman 0'dır.
- $i, i' \ge 1$ olmak üzere $i \ne i'$ olsun. Satırlar 0 numaralı sütundaki 1'i paylaşır. Bir $j \ge 1$ sütununda, $x = j - i$ ve $y = j - i'$ sayılarının ikisi de $D$'de olduğunda iki satırda da 1 vardır ve o zaman $x - y \equiv i' - i$ olur. 1\. madde gereğince böyle 3 sütun vardır. Demek ki satırlar $1 + 3 = 4$ konumu paylaşır ve eleman 0'dır.

*Madde 3.* $G = [\, I \mid B \,]$ matrisinin rankı 12'dir ve $G G^{\mathsf T} = I + B B^{\mathsf T} = I + I = 0$'dır. Demek ki kod $k = 12 = 24/2$ ile öz-ortogonaldir, dolayısıyla öz-dualdir. $G$'nin 0 numaralı satırının ağırlığı $1 + 11 = 12$, öteki satırların ağırlığı $1 + 7 = 8$'dir. Bunlar 4'e bölünür, dolayısıyla @prop:lcod-even-weights gereğince bütün ağırlıklar 4'e bölünür.
:::

::: lean prop:hgol-golay-self-dual
:::

## Ağırlığı 4 olan kelime yoktur

Geriye 4 ağırlığını dışlamak kalır. Uzunluğu 24 olan bir kelimeyi, iki yarısı $u, v \in \mathbb{F}_2^{12}$ olmak üzere $(u, v)$ biçiminde yazın. Kod kelimeleri $(u, uB)$ kelimeleridir. Yarıların rollerinin yer değiştirdiği ikinci bir betimleme vardır. $B$ matrisi karedir ve $B B^{\mathsf T} = I$'dır, dolayısıyla $B^{\mathsf T} B = I$ da doğrudur. Demek ki $B^{\mathsf T} \, [\, I \mid B \,] = [\, B^{\mathsf T} \mid I \,]$. $B^{\mathsf T}$ tersinir olduğu için $[\, B^{\mathsf T} \mid I \,]$ aynı kodun bir üreteç matrisidir. Kod kelimeleri aynı zamanda $(v B^{\mathsf T}, v)$ kelimeleridir. $B^{\mathsf T}$'nin satırları $B$'nin sütunlarıdır. 0 numaralı sütunun ağırlığı 11, ötekilerinki 7'dir. Demek ki ikinci matrisin satırlarının ağırlıkları da 12 ve 8'dir.

::: proposition prop:hgol-no-weight-4 (Ağırlığı 4 olan kelime yoktur)
$\mathcal{G}_{24}$ kodunun ağırlığı 4 olan hiçbir kod kelimesi yoktur.
:::

::: proof
$c = (u, v)$ ağırlığı 4 olan bir kod kelimesi olsun; böylece $\operatorname{wt}(u) + \operatorname{wt}(v) = 4$ olur. $\operatorname{wt}(u)$'nun bütün değerlerini tek tek ele alırız.

- $\operatorname{wt}(u) = 0$. O zaman $v = uB = 0$'dır, dolayısıyla $c = 0$.
- $\operatorname{wt}(u) = 1$. O zaman $c$, $[\, I \mid B \,]$'nin bir satırıdır ve ağırlığı 8 ya da 12'dir.
- $\operatorname{wt}(u) = 2$. O zaman $v$, $B$'nin iki satırının toplamıdır. @eq:lcod-weight-sum ve yukarıdaki sayımlar gereğince, iki $i, i' \ge 1$ satırı $\operatorname{wt}(v) = 7 + 7 - 2 \cdot 4 = 6$ verir. 0 numaralı satır ile bir $i \ge 1$ satırı $\operatorname{wt}(v) = 11 + 7 - 2 \cdot 6 = 6$ verir. Demek ki $\operatorname{wt}(c) = 8$.
- $\operatorname{wt}(u) = 3$. O zaman $\operatorname{wt}(v) = 1$'dir, dolayısıyla $c = (v B^{\mathsf T}, v)$, $[\, B^{\mathsf T} \mid I \,]$'nın bir satırıdır ve ağırlığı 8 ya da 12'dir.
- $\operatorname{wt}(u) = 4$. O zaman $v = 0$'dır, dolayısıyla $u = v B^{\mathsf T} = 0$ ve $c = 0$.

Her durum $\operatorname{wt}(c) = 4$ ile çelişir.
:::

::: lean prop:hgol-no-weight-4
:::

::: theorem thm:hgol-golay24 (Genişletilmiş Golay kodu)
$\mathcal{G}_{24}$ bir öz-dual $[24, 12, 8]$ kodudur ve her ağırlığı $0, 8, 12, 16, 24$ sayılarından biridir.
:::

::: proof
Bütün ağırlıklar 4'e bölünür ve 4 bulunmaz. Demek ki $d \ge 8$'dir ve üreteç matrisinin 1 numaralı satırının ağırlığı 8'dir. Kod $11 \dots 1$ kelimesini içerir (@exr:lcod-self-dual-ones). $c$'nin ağırlığı 20 olsaydı, $c + 11 \dots 1$ ağırlığı 4 olan bir kod kelimesi olurdu. Demek ki 20 bulunmaz.
:::

::: lean thm:hgol-golay24
:::

## Uzunluğu 23 olan mükemmel kod

::: theorem thm:hgol-golay23-perfect (İkili Golay kodu mükemmeldir)
$\mathcal{G}_{23}$ bir $[23, 12, 7]$ kodudur ve 3 yarıçapıyla mükemmeldir.
:::

::: proof
Üreteç matrisinin $i = 11$ satırının ağırlığı 8'dir ve $0 \in D$ olduğu için son elemanı $b_{11, 11} = 1$'dir. Demek ki @prop:hgol-modify bir $[23, 12, 7]$ kodu verir. @eq:hgol-ball-23 gereğince $2^{12} \cdot V_2(23, 3) = 2^{12} \cdot 2^{11} = 2^{23}$'tür; bu, $t = 3$ ile @eq:hgol-perfect-count eşitliğidir.
:::

::: lean thm:hgol-golay23-perfect
:::

Son konumun ötekilerden bir farkı yoktur. Her konum için, iki üreteç matrisinden birinde, o konumda 1 bulunan ve ağırlığı 8 olan bir satır vardır. Demek ki $\mathcal{G}_{24}$'ü herhangi bir konumda delmek mükemmel bir $[23, 12, 7]$ kodu verir. Öteki yönde, $\mathcal{G}_{24}$'ün bütün kelimelerinin ağırlığı çift sayıdır, dolayısıyla son harfi ötekilerin parite bitidir. Demek ki $\mathcal{G}_{24}$, $\mathcal{G}_{23}$'ün genişletilmiş kodudur.

$\mathcal{G}_{23}$ mükemmel olduğu için, $2^{11}$ sendromunun her biri, ağırlığı en çok 3 olan tek bir hataya aittir. 2048 liderlik bir tablo eksiksiz bir çözücüdür. @eq:hgol-fail gereğince, $p = 0.01$'de ikili simetrik kanal 23 bitte $7.6 \cdot 10^{-5}$ olasılıkla 3'ten çok hata yapar. Kodsuz gönderilen on iki bitte $0.11$ olasılıkla bir hata bulunur.

## Ağırlıkları saymak

Bir program 4096 kelimenin hepsine bakabilir. Sonraki algoritma her yeni kelime için, en çok $k$ satır yerine, yalnızca bir satır ekler.

::: algorithm alg:hgol-weights (Bir Gray koduyla ağırlık dağılımı)
Girdi: $p$ asal olmak üzere, $\mathbb{F}_p$ üzerinde satırları $g_0, \dots, g_{k-1}$ olan bir üreteç matrisi. Çıktı: ağırlığı $w$ olan kod kelimelerinin $A_w$ sayıları.

1. $x = 0$, $A_0 = 1$ ve $w \ge 1$ için $A_w = 0$ olsun
2. $i = 1, 2, \dots, p^k - 1$ için
3. | $p^m$, $p$'nin $i$'yi bölen en büyük kuvveti olsun
4. | $x \leftarrow x + g_m$ olsun
5. | $w = \operatorname{wt}(x)$ ve $A_w \leftarrow A_w + 1$ olsun
6. $A$'yı döndürün
:::

Her kod kelimesinin bir kez ortaya çıktığını görmek için $i$'yi $p$ tabanında $i_0, i_1, \dots$ basamaklarıyla yazın. $i$. adımdan sonra $x$'teki $g_m$ katsayısının $p$ modülünde $i_m - i_{m+1}$ olduğunu ileri sürüyoruz. $p^m$, $p$'nin $i$'yi bölen en büyük kuvveti olsun. $i - 1$'den $i$'ye geçiş, $0, \dots, m - 1$ basamaklarını $p - 1$'den 0'a değiştirir ve $m$ basamağını 1 artırır. $p$ modülünde bu $m + 1$ basamağın hepsi 1 artar. Demek ki $m$'nin altındaki farklar aynı kalır ve $m$'deki fark 1 artar. Bu, 4. adımdır. Farklar, son basamaktan aşağıya doğru, basamakları belirler. Demek ki farklı $i$'ler farklı katsayılar verir.

```go file=examples/D5/golay/golay.go region=gray
word := uint64(0)
count[0] = 1
for i := uint64(1); i < 1<<len(g); i++ {
    word ^= g[bits.TrailingZeros64(i)]
    count[bits.OnesCount64(word)]++
}
```

Program şu tabloyu verir (@fig:hgol-golay-weights). Bu, burada bir hesabın sonucudur ve Bölüm 10 onu ispatlar.

| ağırlık | 0 | 7 | 8 | 11 | 12 | 15 | 16 | 23 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathcal{G}_{24}$ | 1 | | 759 | | 2576 | | 759 | | 1 |
| $\mathcal{G}_{23}$ | 1 | 253 | 506 | 1288 | 1288 | 506 | 253 | 1 | |

::: figure fig:hgol-golay-weights {fig=d5-hgol-golay-weights width=1}
$\mathcal{G}_{23}$ ve $\mathcal{G}_{24}$'ün ağırlık dağılımları. Delme, 8'deki sütunu 7 ve 8'deki sütunlara, 12'deki sütunu 11 ve 12'dekilere, 16'daki sütunu da 15 ve 16'dakilere ayırır.
:::

Yöntem $p^k - 1$ adım gerektirir. $k = 40$ olan bir ikili kod için bu, yaklaşık $1.1 \cdot 10^{12}$ adımdır.

::: check chk:hgol-golay
1. $B$'nin 2 numaralı satırının dolaşımlı parçasındaki 1'lerin altı konumunu yazın.
2. $\mathcal{G}_{24}$'ün $A_w$ sayılarının toplamı 2'nin bir kuvvetidir. Hangisi ve neden?
3. @prop:hgol-no-weight-4 önermesinin ispatında ikinci üreteç matrisi neden gereklidir?
:::
