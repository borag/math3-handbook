---
title: Bir itmeden sonra sayma
source: content/G9-differential-topology/02-transversality/09-trnv-computing.md
source_hash: "06f20686"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki eğri kaç kez kesişir? Bu kısım bu sayıyı hesaplar ve ispatlar, üstelik yakındaki bütün eğriler için de.

## Eğriler ve kutular

$P$ ve $Q$, düzlemde parametreleri $[0, 1]$ aralığında olan pürüzsüz kapalı eğriler olsun. Bileşenleri $a \cos 2\pi kt$ ve $b \sin 2\pi kt$ terimlerinin sonlu toplamlarıdır. Şöyle tanımlayalım:
$$ F(s, t) = P(s) - Q(t) , \qquad DF(s, t) = \bigl( P'(s) \;\; {-Q'(t)} \bigr) . $$ {#eq:trnv-crossing-map}
Kesişme noktaları $F$'nin sıfırlarıdır. Bir sıfırda $P$ ve $Q$, ancak ve ancak $2 \times 2$ matris $DF$ tersinir ise transversaldir. @fig:trnv-count iki eğriyi kesişme noktalarıyla birlikte gösteriyor.

::: figure fig:trnv-count {fig=g9-trnv-count width=0.95}
İki kapalı eğri ve kesişme noktaları. (a) Düzlemdeki eğriler; her kesişme noktasında bir nokta işareti var. (b) $(s, t)$ parametrelerinin karesi. $F$'nin birinci bileşeni mor çizgiler üzerinde, ikincisi yeşil çizgiler üzerinde sıfır olur. Kutular sertifikanın kutularıdır, $F$'nin her sıfırının çevresinde bir tane vardır.
:::

$s$ ve $t$ aralıkları için bir program, $F$'nin bileşenlerini $B = s \times t$ kutusu üzerinde içeren iki aralık, $DF$'nin elemanları için de dört aralık hesaplayabilir. Her işlem alt ucunu aşağı, üst ucunu yukarı yuvarlar. Bu yüzden kuşatmalar, yuvarlama hatalarına rağmen doğrudur.

::: algorithm alg:trnv-crossings (İki kapalı eğrinin kesişme noktaları)
Girdi: @eq:trnv-crossing-map eşitliğindeki gibi $F$, bir en küçük genişlik $w$ ve bir itme için bir $\mu \geq 0$ sınırı. Bütün kuşatmalar her iki uçta $\mu$ kadar genişletilir.

1. $[0, 1]^2$ karesini kutulara bölün ve bunları bir listeye koyun. Liste boşalıncaya kadar 2 ile 4 arasındaki adımları tekrarlayın.
2. Listeden bir $B$ kutusu alın. $F(B)$'nin bir kuşatması, $F$'nin bir bileşeninin $B$ üzerinde sıfırı olmadığını gösteriyorsa $B$'yi atın.
3. Değilse @alg:trnv-certificate algoritmasını biraz daha büyük bir $B'$ kutusu üzerinde kullanın. Algoritma $B'$ içinde tek bir sıfır bulursa, aynı sıfır daha önce kaydedilmiş olmadıkça onu kaydedin. $B'$ içinde sıfır bulmazsa $B$'yi atın.
4. Adım 3 hiçbir şeye karar vermezse $B$'yi dört kutuya bölün ve bunları listeye koyun. $B$, $w$'den küçükse durun ve “karar verilemedi” diye bildirin.

Çıktı: kesişme noktalarının listesi ya da “karar verilemedi”.
:::

::: algorithm alg:trnv-certificate (Bir kutuda tek bir transversal sıfır)
Girdi: merkezi $c$ olan bir $B$ kutusu ile $F(c)$'nin ve $DF(B)$'nin kuşatmaları.

1. $DF(B)$'nin kuşatmasının orta noktalarından oluşan matrisi alın ve onun yaklaşık bir tersi olan $Y$'yi kayan noktalı sayılarla hesaplayın. Tersinir her $Y$ kabul edilir.
2. Şu kümeyi içeren bir kutu hesaplayın:
$$ K(B) = c - Y F(c) + \bigl( I - Y \, DF(B) \bigr) (B - c) . $$ {#eq:trnv-krawczyk}

Çıktı: $K(B)$, $B$'nin içinde (iç noktalarının kümesinde) kalıyorsa “tek bir sıfır var ve bu sıfır transversal”. $K(B)$ ile $B$'nin ortak noktası yoksa “sıfır yok”. Diğer durumlarda “karar yok”.
:::

*Bu neden bir ispattır.* $T(z) = z - Y F(z)$ olsun. Her bileşende ortalama değer teoremi gereğince $T(B) \subseteq K(B)$ olur. $F$'nin $B$ içindeki bir sıfırı $T$'nin bir sabit noktasıdır, dolayısıyla $K(B)$ içindedir. Bu, “sıfır yok” cevabını verir. Şimdi $K(B)$, $B$'nin içinde (iç noktalarının kümesinde) kalsın ve $r = (r_1, r_2)$, $B$'nin yarı genişlikleri olsun. $K(B)$'nin yarı genişlikleri $r$'den küçüktür. Bu yüzden $DF(B)$'nin kuşatmasındaki her $A$ matrisi için elemanlar $\sum_j |(I - YA)_{ij}| \, r_j < r_i$ eşitsizliğini sağlar. O hâlde $I - YA$'nın normu, $\max_i |v_i|/r_i$ normuna göre $1$'den küçüktür. Dolayısıyla $YA$ tersinirdir ve $A$ da tersinirdir. $T$ dönüşümü $B$'yi kendisine gönderir ve bir büzülme dönüşümüdür, bu yüzden $B$ içinde tek bir sabit noktası vardır. $Y$ tersinir olduğundan bu nokta, $F$'nin $B$ içindeki biricik sıfırıdır ve $DF$ orada tersinirdir.

Şu fonksiyon $K(B)$ kutusunu hesaplar.

```go file=examples/G9/transversality/curves.go region=krawczyk
// krawczyk encloses c - Y F(c) + (I - Y DF(b)) (b - c), where c is the centre
// of b and Y is an approximate inverse of the middle points of DF(b).
func (p Pair) krawczyk(b Box) (k Box, ok bool) {
    c := Box{Point(b[0].Mid()), Point(b[1].Mid())}
    f, _ := p.at(c)
    _, d := p.at(b)
    y, ok := inverse(d)
    if !ok {
        return b, false
    }
    for i := range k {
        k[i] = c[i]
        for j := range b {
            // e is the entry (i, j) of I - Y DF(b).
            e := Point(0)
            if i == j {
                e = Point(1)
            }
            for l := range f {
                e = e.Sub(Point(y[i][l]).Mul(d[l][j]))
            }
            k[i] = k[i].Sub(Point(y[i][j]).Mul(f[j]))
            k[i] = k[i].Add(e.Mul(b[j].Sub(c[j])))
        }
    }
    return k, true
}
```

Kaydedilen iki sıfırın $K$ kutularının ortak noktası yoksa bu sıfırlar farklıdır. Bir $K$ kutusu diğerinin $B'$ kutusu içinde kalıyorsa sıfırlar eşittir. İkisi de geçerli değilse cevap “karar verilemedi” olur. Burada $s$ ile $s + 1$ aynı parametre sayılır, $t$ ile $t + 1$ de öyle.

## Sayım neyi ispatlar

Algoritma bir listeyle biterse eğriler transversaldir ve liste eksiksizdir. $\mu > 0$ ile bu, dönüşümü $F$'den her bileşende ve her birinci kısmi türevde en çok $\mu$ kadar farklı olan her eğri çifti için geçerlidir. Bütün bu çiftlerin kesişme noktalarının sayısı aynıdır. Kuşatmalar, $\mu$ kadar yakındaki her çiftin değerlerini içerir, bu yüzden aynı kutularla yapılan aynı çalıştırma bunların her biri için bir ispattır. @cor:trnv-constant-count sonucundan sonraki metin bu türden bir sınırın var olduğunu gösterir, burada ise $\mu$ bilinen bir sayıdır. Eğriler birbirine teğetse cevap her zaman “karar verilemedi” olur.

::: example ex:trnv-ellipse (Elle ve programla bir sayım)
$P$ birim çember, $Q$ da $(x/1.5)^2 + (y/0.7)^2 = 1$ elipsi olsun. *Elle:* denklemler $x^2$ ve $y^2$ cinsinden doğrusaldır ve $x^2 = 459/704$ ile $y^2 = 245/704$ değerlerini verir. Demek ki dört kesişme noktası vardır: $(\pm 0.8075, \pm 0.5899)$. *Programla:* test dört sertifikalı kutu bulur ve her biri bu noktalardan birini içerir. $\mu = 2^{-7}$ ile de dört kesişme noktasını sertifikalar.
:::

`examples/G9/transversality` paketinin testleri ayrıca, terimleri $k = 3$'e kadar giden 200 rastgele eğri çiftini ele alır. Her çift için sertifikalanan sayı çifttir; Bölüm 3 bunu düzlemdeki bütün transversal kapalı eğriler için ispatlayacak. $\mu$'nün altındaki rastgele bir itme sayıyı korur. Program ve bilgisayarın aritmetiği doğruysa, bu çalıştırmalar ele aldıkları çiftler için sayımı ispatlar.

::: check chk:trnv-computing
1. Yarıçapı $1$ olan iki çember birbirine dıştan teğettir. Program ne cevap verir, çemberlerden biri merkezler doğrusu boyunca $0.01$ kadar itildikten sonra ne cevap verir?
2. @alg:trnv-crossings algoritmasının 3. adımı neden $B$'den büyük bir $B'$ kutusu kullanır?
3. Algoritma $\mu = 10^{-3}$ için 6 kesişme noktasıyla bitiyor. Değerleri ve türevleri $P$ ve $Q$'nunkilerden en çok $10^{-4}$ kadar farklı olan bir eğri çifti hakkında ne biliyorsunuz?
:::
