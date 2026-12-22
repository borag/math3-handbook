---
title: Peano aritmetiğinde doğru ama ispatlanamayan önermeler
source: content/F2-logic/10-peano-arithmetic/07-pa-independent.md
source_hash: "9c1411e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathsf{PA}$'nın her aksiyomu $\mathfrak{N}$ içinde doğrudur, bu yüzden $\mathsf{PA}$'nın her teoremi de $\mathfrak{N}$ içinde doğrudur. Karşıtı doğru değildir. Bu kısım, $\mathsf{PA}$ ve modelleri hakkında bunu farklı yönlerden gösteren üç teoremi ifade eder. İspatları bu kitabın kapsamı dışındadır. İlki, $0$'a ulaşmadan önce uzun süre büyüyen sayı dizileri hakkındadır.

## Goodstein dizileri

$b \geq 2$ olsun. Her $n \geq 1$ sayısı, $e_k > \dots > e_1$ ve $1 \leq d_i < b$ olmak üzere $d_k b^{e_k} + \dots + d_1 b^{e_1}$ toplamıdır. Her $e_i$ üssünü aynı biçimde, onların üslerini de aynı biçimde yazarsak, $n$ için $b$'den büyük hiçbir sayının görünmediği bir gösterim elde ederiz.

::: definition def:pa-goodstein (Goodstein dizisi)
$n$'nin *kalıtsal $b$ tabanlı gösterimi*, $n$'yi $1 \leq d < b$ olan $d \cdot b^{e}$ terimlerinin toplamı olarak yazar ve her $e$ üssünü de sırayla kalıtsal $b$ tabanlı gösterimle yazar. Bu gösterimdeki her $b$ yerine $b + 1$ konunca elde edilen sayıya $\beta_b(n)$ diyelim. $m$'den başlayan **Goodstein dizisi** (Goodstein sequence), $g_0 = m$ ve $g_k > 0$ iken $g_{k + 1} = \beta_{k + 2}(g_k) - 1$ ile tanımlanır. Dizi $0$'a ulaşınca durur.
:::

::: example ex:pa-hereditary (Kalıtsal gösterim)
2 tabanında $266 = 2^8 + 2^3 + 2$, ayrıca $8 = 2^3$ ve $3 = 2 + 1$ olur. Böylece
$$ 266 = 2^{2^{2 + 1}} + 2^{2 + 1} + 2 , \qquad \beta_2(266) = 3^{3^{3 + 1}} + 3^{3 + 1} + 3 = 3^{81} + 84 . $$
$266$'dan başlayan Goodstein dizisinin sonraki terimi $3^{81} + 83$'tür ve $39$ basamaklı bir sayıdır. 3 tabanında bu sayı $3^{3^{3 + 1}} + 3^{3 + 1} + 2$ olarak yazılır.
:::

::: example ex:pa-goodstein-3 (Kısa Goodstein dizileri)
$3 = 2 + 1$ sayısından başlayalım: yükseltme $3 + 1$ verir, yani $g_1 = 3$ olur ve bu sayı 3 tabanında $3$, yani tabanın kendisidir. Yükseltme $4$ verir, yani $g_2 = 3$ olur ve bu da 4 tabanında tek basamaklıdır. Bundan sonra taban artık önemli değildir ve $g_3 = 2$, $g_4 = 1$, $g_5 = 0$ olur. $2$'den başlayan dizi $2, 2, 1, 0$, $1$'den başlayan dizi $1, 0$'dır.

$4 = 2^2$ sayısından başlayan dizi $4, 26, 41, 60, 83, 109, 139, 173, 211$ ile başlar. Örneğin $26 = 2 \cdot 3^2 + 2 \cdot 3 + 2$ sayısı $2 \cdot 4^2 + 2 \cdot 4 + 2 = 42$ olur ve $42 - 1 = 41$ bulunur.
:::

@fig:pa-goodstein, $3$'ten $6$'ya kadar olan sayılardan başlayan dizilerin ilk terimlerini logaritmik ölçekte gösteriyor.

::: figure fig:pa-goodstein {fig=f2-pa-goodstein width=0.95}
$3$, $4$, $5$ ve $6$'dan başlayan Goodstein dizilerinin ilk $12$ terimi; değer logaritmik ölçekte gösterilmiştir. $3$'ten başlayan dizi $5$ adımda $0$'a ulaşır. Diğerleri $11$. adımda hâlâ büyüyor; $6$'dan başlayan dizi iki milyonu geçmiştir.
:::

::: algorithm alg:pa-goodstein (Bir Goodstein dizisinin bir adımı)
Girdi: $n \geq 0$ ve $b \geq 2$ sayıları. Çıktı: $\beta_b(n)$.

1. $s = 0$ ve $e = 0$ olsun
2. $n > 0$ iken: $d$, $n$'nin $b$'ye bölümünden kalan olsun ve $n$ yerine bölümü koyun; $d > 0$ ise $s$'ye $d \cdot (b + 1)^{\beta_b(e)}$ ekleyin ve $\beta_b(e)$'yi bu algoritmayla hesaplayın; $e$'yi $1$ artırın
3. $s$ değerini döndürün
:::

examples/F2/arith içindeki `Bump` fonksiyonu algoritmayı istenen büyüklükte tam sayılarla uygular:

```go file=examples/F2/arith/goodstein.go region=bump
B, B1 := big.NewInt(b), big.NewInt(b+1)
m := new(big.Int).Set(n)
d := new(big.Int)
sum := new(big.Int)
for e := int64(0); m.Sign() > 0; e++ {
    m.QuoRem(m, B, d) // d is the digit of b^e
    if d.Sign() > 0 {
        exp := Bump(big.NewInt(e), b)
        term := new(big.Int).Exp(B1, exp, nil)
        sum.Add(sum, term.Mul(term, d))
    }
}
return sum
```

Testler, $1$, $2$ ve $3$'ten başlayan dizilerin sırasıyla $1$, $3$ ve $5$ adımda $0$'a ulaştığını kontrol eder ve $4$'ten başlayan dizinin ilk terimlerini @ex:pa-goodstein-3 ile karşılaştırır.

::: theorem thm:pa-goodstein (Goodstein teoremi, ispatsız)
1. Her Goodstein dizisi $0$'a ulaşır [@goodstein1944].
2. Madde 1'i ifade eden $\mathcal{L}_A$ cümlesi $\mathsf{PA}$'nın bir teoremi değildir [@kirby1982].
:::

R. Goodstein madde 1'i ordinallerle ispatladı. Kalıtsal gösterimde $b$ tabanı yerine $\omega$ ordinalini koyun. Yükseltme ordinali değiştirmez, $1$ çıkarmak ise onu küçültür. Ordinaller iyi sıralıdır, bu yüzden ordinal dizisi sonsuza kadar azalamaz ve sayılar $0$'a ulaşır. $4$'ten başlayan dizi gerçekten $0$'a ulaşır, ama bunu ancak $2^{400\,000\,000}$'dan fazla adımdan sonra yapar.

Madde 2 için, madde 1'i ifade eden bir cümle gerekir. $m$ ve $k$'yi $g_k$'ye gönderen fonksiyon bir programla hesaplanır ve Bölüm 11, böyle her fonksiyonun $\mathcal{L}_A$ içinde bir formülle tanımlandığını gösterir. Bu formülle madde 1, $\forall m \, \exists k \, \gamma(m, k)$ cümlesi olur. L. Kirby ve J. Paris, $\mathsf{PA}$'nın bunu ispatlamadığını gösterdi.

## Paris-Harrington teoremi

Sonlu Ramsey teoremi şunu söyler: her $n$, $k$ ve $m$ için şu özelliği taşıyan bir $N$ vardır. $\{1, \dots, N\}$ kümesinin $n$ elemanlı alt kümelerini $k$ renkle boyamanın her yolu için, $m$ elemanlı öyle bir $H$ kümesi vardır ki $H$'nin $n$ elemanlı bütün alt kümeleri aynı renktedir. $\mathsf{PA}$ bu teoremi ispatlar. J. Paris ve L. Harrington bir koşul ekledi: $H$ kümesinin en az $\min H$ elemanı olmalıdır. Güçlendirilmiş önerme, sonsuz Ramsey teoremi ve kompaktlıkla hâlâ doğrudur. Ama $\mathsf{PA}$ onu ispatlamaz [@paris1977].

## Tennenbaum teoremi

$\mathsf{PA}$'nın sayılabilir bir modeline $\mathbb{N}$ evreni verilebilir. O zaman $+^{\mathfrak{M}}$ ve $\cdot^{\mathfrak{M}}$, $\mathbb{N}$ üzerinde fonksiyonlardır ve bir programın bunları hesaplayıp hesaplamadığını sorabiliriz. $\mathfrak{N}$ için hesaplar. S. Tennenbaum, standart olmayan modeller için hiçbir programın hesaplayamadığını ispatladı.

::: theorem thm:pa-tennenbaum (Tennenbaum teoremi, ispatsız)
$\mathfrak{M}$, evreni $\mathbb{N}$ olan ve $\mathsf{PA}$'nın standart olmayan bir modeli olsun. O zaman ne $+^{\mathfrak{M}}$ ne de $\cdot^{\mathfrak{M}}$ hesaplanabilirdir [@kaye1991].
:::

Yani standart olmayan modellerin var olduğunu ispatlayabiliriz ama onlardan birini bir program olarak yazamayız. İspat, hiçbir programın karar veremediği bir kümeyi standart olmayan tek bir elemana kodlamak için taşmayı kullanır. F5 hesaplanabilir fonksiyonları tanımlar.

Bu sonuçlar $\mathsf{PA}$'yı orta bir konumda bırakır. Pratikte karşılaşılan aritmetik yasalarını ispatlar ve her sınırlı cümleye karar verir. Ama her cümleye karar vermez. Goodstein teoremi ve Paris-Harrington teoremi doğrudur ve $\mathsf{PA}$ içinde ispatlanamaz. Bölüm 11, bunun bu aksiyomlara özgü bir kusur olmadığını gösterir. Doğru aksiyomlardan oluşan ve bir programın listeleyebildiği her küme, doğru bir cümleyi ispatsız bırakır.

::: check chk:pa-independent
1. $35$'i kalıtsal 2 tabanlı gösterimle yazın ve $\beta_2(35)$'i hesaplayın.
2. $2$'den başlayan Goodstein dizisini hesaplayın ve terimlerinin @ex:pa-goodstein-3 içindekilerle aynı olduğunu kontrol edin.
3. Goodstein teoremi $\mathfrak{N}$ içinde doğrudur ve $\mathsf{PA}$ onu ispatlamaz. O hâlde tamlık teoremi $\mathsf{PA}$'nın modelleri hakkında ne söyler?
:::
