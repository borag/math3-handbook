---
title: 3/2'nin altı ve hesaplama
source: content/C7-combinatorial-optimization/12-travelling-salesman/09-trsp-computing.md
source_hash: "2cbd8b51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çok küçük bir adım

1976'dan 2020'ye kadar kimsenin, oranı $\frac32$'nin altında olan ve bütün metrik örneklere uygulanan bir algoritması yoktu. Sonra Karlin, Klein ve Oveis Gharan şu cümleyi yazdı: “Bir $\varepsilon > 10^{-36}$ için metrik TSP'ye rastgele bir $3/2 - \varepsilon$ yaklaşıklık algoritması veriyoruz” [@karlinkleinoveisgharan2021]. TSP, problemimizin İngilizce kısa adıdır. Adım, herhangi bir turda görülemeyecek kadar küçüktür. Ama $\frac32$'nin sınır olmadığını ispatlar. @fig:trsp-history büyüklüğünü gösterir.

Yeni yöntem, @alg:trsp-christofides içinde yalnızca bir şeyi değiştirir: ağacı. Kısım 12.5'te $\frac{n-1}{n} x$'in kapsayan ağaçların bir karışımı olduğunu gördük. Bu yüzden karışımı bir şans kuralı olarak alın ve bu ağırlıklarla rastgele bir ağaç seçin. Beklenen maliyeti en çok $\operatorname{sub}$'dur, yani yaklaşık olarak önceki kadar iyidir. Şimdi ispattaki cömert adımı hatırlayın. $\frac12 x$ noktasının $x(\delta(U)) = 2$ olan her kesimdeki değeri 1'dir, ama bir birleşim buna yalnızca, kesimin her tarafında derecesi tek sayı olan köşelerden tek sayıda varsa ihtiyaç duyar. Rastgele bir ağaç için bu kesimlerin birçoğunda, belli bir olasılıkla, bu sayı çift sayıdır. O zaman $\frac12 x$ orada biraz düşürülebilir. Zor olan, bunu aynı anda bütün kesimler için yapmaktır ve karışım özenle seçilmelidir. Sınır, turun beklenen maliyeti içindir.

Daha sonraki makaleler üç adım daha attı. Aynı yazarlar, beklenen maliyetin en çok $\operatorname{sub}$'un $\frac32 - \varepsilon$ katı olduğunu gösterdi, dolayısıyla tam sayılılık aralığı da $\frac32$'nin altındadır [@karlinkleinoveisgharan2022]. Algoritmadaki şansı kaldırdılar [@karlinkleinoveisgharan2023]. Gurvits, Klein ve Leake, daha büyük olan $\varepsilon = 2.18 \cdot 10^{-34}$ sayısıyla daha kısa bir çözümleme verdi [@gurvitskleinleake2024]. Bütün bu sonuçları ispatsız ifade ediyoruz. 28 Eylül 2026 tarihli bir ön baskı, rastgele bir algoritma ve tam sayılılık aralığı için $2.78 \cdot 10^{-18}$'in üstünde bir kazanç iddia eder [@song2026]. 27 Aralık 2026'da hakem incelemesinden geçmemişti ve bu bölümde hiçbir şey onu kullanmaz.

::: figure fig:trsp-history {fig=c7-trsp-history width=0.95}
Bütün metrik örnekler için bilinen en iyi $\frac32 - \varepsilon$ oranındaki $\varepsilon$ sayısı, logaritmik ölçekte. 2020'den önce yalnızca, alttaki kesikli çizgi olarak çizilen $\frac32$ oranının kendisi vardır. Dolu kareler hakemli sonuçlardır. İçi boş daire, bir algoritma ve gevşetme için, 2026 tarihli ve hakem incelemesinden geçmemiş iddiadır. Üstteki çizgi, $\frac43$ sanısına karşılık gelen $\frac16$ kazancıdır.
:::

Öbür yandan da bir sınır vardır. P $\neq$ NP ise metrik problem için hiçbir polinom zamanlı algoritmanın oranı $\frac{123}{122}$'nin altında değildir; yönlü maliyetler için de hiçbirinin oranı $\frac{75}{74}$'ün altında değildir [@karpinskilampisschmied2015]. Demek ki $1.008$ ile neredeyse $1.5$ arasında, olanaklı en iyi oranı kimse bilmiyor.

## Bir harita, bir ispatla

Bir oran bütün haritalar için bir vaattir. Belirli bir haritanız varsa en iyi turu ve bir ispat istersiniz. Alt tur eleme gevşetmesi, sık sık $\%1$ yakınlığında olan bir alt sınır verir. Kalanı dal ve kesme yöntemi kapatır (@alg:tuni-branch-and-cut).

::: algorithm alg:trsp-branch-and-cut (Turlar için dal ve kesme yöntemi) {lean="none: checked by the Go tests"}
Girdi: maliyetleri tam sayı olan metrik bir örnek ve herhangi bir $C$ turu. Bir *düğüm*, kullanılması gereken çiftlerin bir kümesi, kullanılmaması gereken çiftlerin bir kümesi ve şimdiye kadar bulunan kesim eşitsizlikleridir.

1. Sabitlenmiş çifti ve kesimi olmayan bir düğüm içeren bir listeyle başlayın.
2. Liste boşsa $C$'yi döndürün. Aksi hâlde listeden bir düğüm alın.
3. Programı derece denklemleriyle, düğümün sabitlenmiş çiftleriyle ve kesimleriyle çözün. Değeri $c(C) - 1$'den büyükse dual çözümü saklayın ve 2'ye gidin. Çözümü yoksa, $c \ge 0$ olduğundan dual programı sınırsızdır. Değeri $c(C) - 1$'in üstünde olan bir dual çözüm saklayın ve 2'ye gidin.
4. $x$ çözüm olsun. $x$ kapasiteleri için bir en küçük kesim bulun. Değeri 2'nin altındaysa eşitsizliğini düğüme ekleyin ve 3'e gidin.
5. $x$ tam sayılıysa daha kısa bir turdur. Onu $C$'nin yerine koyun ve 3'e gidin.
6. $x_e$'si kesirli olan bir $e$ çifti seçin. Düğümün iki kopyasını listeye koyun: biri $e$'yi kullanmak zorundadır, öbürü onu kullanmamalıdır. 2'ye gidin.
:::

Bu, alt tur eleme gevşetmesinin kesimleriyle Kısım 7.9'un yöntemidir ve @prop:tuni-branch-correct gereğince doğrudur. Bütün maliyetler tam sayıdır, dolayısıyla $c(C) - 1$'in üstündeki bir değer, düğümün hiçbir turunun $C$'den kısa olmadığı anlamına gelir. 5 numaralı adımın her uygulanışı $C$'yi en az 1 kısaltır.

Ama programa inanmak zorunda mıyız? Onda bir simpleks yöntemi, bir en küçük kesim ve kopyaları olan bir liste vardır. Bunların birindeki bir yanlış, bir düğümü çok erken kapatabilir. Bu yüzden program bir ispat yazar ve ikinci bir küçük program onu okur. İspat, düğümlerden oluşan bir ikili ağaçtır. Çocuğu olmayan her düğüm için, @eq:trsp-dual içindeki gibi, $p_v$ fiyatları ve $y_U \ge 0$ genişlikleri vardır.

::: proposition prop:trsp-certificate (İspatın gösterdiği) {lean="none: checked by the Go tests"}
$F$, bir düğümde kullanılması gereken çiftler, $D$ de kullanılmaması gereken çiftler olsun. $p_v$ herhangi sayılar olsun ve bazı $\emptyset \neq U \subsetneq V$ kümeleri için $y_U \ge 0$ olsun. Şunu koyun:
$$ r_{uv} = c(uv) - p_u - p_v - \sum_{U \,:\, uv \in \delta(U)} y_U . $$ {#eq:trsp-rest}
O zaman bu düğümün her turu en az şuna mal olur:
$$ 2 \sum_v p_v + 2 \sum_U y_U + \sum_{e \in F} r_e + \sum_{e \notin F \cup D} \min(0, r_e) . $$
:::

::: proof
$C$, $F$'yi içeren ve $D$'nin hiçbir çiftini içermeyen bir tur olsun. @eq:trsp-rest eşitliğini $C$'nin $n$ ayrıtı üzerinden toplayın. Her köşenin $C$'de iki ayrıtı vardır, dolayısıyla
$$ c(C) = 2 \sum_v p_v + \sum_U y_U \lvert C \cap \delta(U) \rvert + \sum_{e \in C} r_e . $$
Tur her kesimi en az iki kez geçer ve $y_U \ge 0$'dır. $F$'nin çiftlerinin hepsi $C$'dedir. $C$'nin öbür çiftleri $D$'de değildir ve her biri en az $\min(0, r_e)$ ekler.
:::

İkinci program yalnızca bu formülü gerektirir. Sayıların nasıl bulunduğunu bilmez. Sayılar kesirdir, dolayısıyla yuvarlama hatası yoktur.

```go file=examples/C7/tour/proof.go region=proof
var visit func(k int) error
visit = func(k int) error {
    node := nodes[k]
    if node.In > 0 { // each tour uses the pair or does not use it
        if _, twice := fixed[node.Branch]; twice || node.In <= k || node.Out <= k || node.In == node.Out {
            return fmt.Errorf("node %d does not split its tours", k)
        }
        for child, in := range map[int]bool{node.In: true, node.Out: false} {
            fixed[node.Branch] = in
            if err := visit(child); err != nil {
                return err
            }
        }
        delete(fixed, node.Branch)
        return nil
    }
    bound := new(big.Rat)
    for _, p := range node.Prices {
        bound.Add(bound, p).Add(bound, p)
    }
    for i, y := range node.Widths {
        if y.Sign() < 0 || !splits(node.Sets[i]) {
            return fmt.Errorf("the set %d of the leaf %d is not allowed", i, k)
        }
        bound.Add(bound, y).Add(bound, y)
    }
    for _, e := range AllPairs(len(d)) { // all pairs, also those that no program has seen
        r := node.rest(d, e)
        if in, chosen := fixed[e]; chosen && in || !chosen && r.Sign() < 0 {
            bound.Add(bound, r)
        }
    }
    if smallest == nil || bound.Cmp(smallest) < 0 {
        smallest = bound
    }
    if !enough(bound, length) {
        return fmt.Errorf("the leaf %d gives only %s", k, bound.RatString())
    }
    return nil
}
```

## Kırk kasaba

Kenarı 1000 olan bir karede 40 rastgele nokta alıyoruz. Uzaklıklar tam sayılara yukarı yuvarlanır ve bu, üçgen eşitsizliğini korur. Tablo bir çalıştırmayı gösterir.

| Adım | Sayı |
| --- | --- |
| en ucuz kapsayan ağaç | 4259 |
| @alg:trsp-christofides turu | 5469 |
| ikişer çift değiştirildikten sonra | 5339 |
| tırmanışın sınırı, 150 yineleme | 5075.14 |
| alt tur eleme gevşetmesinin değeri | 5075.5 |
| en iyi tur | 5127 |

Arama 5339'luk turla başlar ve 9 düğüm ile 73 kesim gerektirir. 780 çiftten yalnızca 154'üne, her noktanın en yakınlarıyla çiftlerine, bakar. Sonra ispat 780 çiftin hepsini hesaba katar ve $r_e$'si negatif olan çiftler yeni bir başlangıç için programa girer. Bu bir kez oldu. Çocuğu olmayan bir düğümün en küçük sınırı 5126.5'tir. Demek ki hiçbir tur 5127'den azına mal olmaz ve ikinci program bunu doğrular. Ondan 5128'i doğrulamasını istersek hayır der.

Burada $\operatorname{opt} / \operatorname{sub} \approx 1.010$'dur. İlk tur $\%6.7$ fazla uzundu ve bu, en kötü durumun $\%50$'sinden uzaktır. @thm:dyp-held-karp tablosu aynı görev için $2^{39}$ küme gerektirirdi.

En iyi programlar aynı şeyi daha iyi parçalarla yapar [@applegate2006]. Biri @exr:trsp-comb içinde olan çok daha fazla eşitsizlik ailesi ve iyi turlar bulmanın daha hızlı yollarını kullanırlar. Böylece 85 900 yere ulaşırlar. İspatın biçimi her zaman aynıdır: toplayabileceğiniz sayıların bir listesi.

::: check chk:trsp-computing
1. Kazanç $10^{-36}$'dır ve bir en iyi turun uzunluğu bir ışık yılı, yaklaşık $10^{16}$ m'dir. $\frac32$ ile $\frac32 - 10^{-36}$ arasındaki farkın bu uzunlukla çarpımı ne kadardır?
2. Bir düğümün değeri 5126.5 iken ve en iyi tur 5127 iken program düğümü neden kapatabilir?
3. @prop:trsp-certificate önermesinde $F = D = \emptyset$, $y = 0$ ve $p = 0$ olsun. Hangi sınırı elde edersiniz?
4. Şans eseri bulunan bir turun maliyeti 5127. 5127 için ispat, bunun bir en iyi tur olduğunu yine de gösterir mi?
:::
