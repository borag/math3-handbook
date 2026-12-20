---
title: König teoremi
source: content/F3-set-theory/08-cofinality-konig/03-cof-konig.md
source_hash: "9c14bbb2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, bir kardinal ailesinin toplamını ve çarpımını tanımladı (@def:crd-family-sum). $|K_i| = \kappa_i$ olan bir $(\kappa_i)_{i \in I}$ ailesi için $\sum_i \kappa_i$ toplamı, $\bigcup_i \{i\} \times K_i$ ayrık birleşiminin büyüklüğüdür. $\prod_i \kappa_i$ çarpımı ise $\prod_i K_i$ çarpımının büyüklüğüdür. König teoremi bir toplamı bir çarpımla karşılaştırır.

::: theorem thm:cof-konig (König teoremi)
$(\kappa_i)_{i \in I}$ ve $(\lambda_i)_{i \in I}$, her $i \in I$ için $\kappa_i < \lambda_i$ olan kardinal aileleri olsun. O zaman
$$\sum_{i \in I} \kappa_i < \prod_{i \in I} \lambda_i.$$
:::

::: proof
$|K_i| = \kappa_i$ ve $|L_i| = \lambda_i$ olan $K_i$ ve $L_i$ kümelerini alın. $S = \bigcup_i \{i\} \times K_i$ ve $P = \prod_i L_i$ olsun.

Önce, örten olan hiçbir $F : S \to P$ fonksiyonu yoktur. $F : S \to P$ bir fonksiyon olsun. Her $i$ için $D_i = \{F(i, k)(i) : k \in K_i\} \subseteq L_i$ kümesi $K_i$'nin bir görüntüsüdür. Dolayısıyla $|D_i| \le \kappa_i < \lambda_i$ olur ve $L_i \setminus D_i$ boş değildir. Seçimle, her $i$ için $d(i) \in L_i \setminus D_i$ seçin. O zaman $d \in P$ olur. Her $(i, k) \in S$ için $d(i) \ne F(i, k)(i)$ olduğundan $d \ne F(i, k)$ olur. Demek ki $d$, $F$'nin görüntü kümesinde değildir.

İkinci olarak, $g : P \to S$ bir bire bir fonksiyon olsun. Her $L_i$ boş olmadığından, seçimle $P$ boş değildir. O zaman $g$'nin bir sol tersi vardır (@def:left-inverse): $S$'den $P$'ye örten bir fonksiyon. İspatın birinci kısmı gereğince bu yanlıştır. Yani $|P| \le |S|$ yanlıştır. Seçimle, herhangi iki kardinal karşılaştırılabilir (@thm:cho-equivalence), dolayısıyla $|S| < |P|$ olur.
:::

::: lean thm:cof-konig
:::

Bu, **König teoremi**dir (König's theorem). İspat bir köşegen yöntemidir: $d$ noktası, Cantor'un kümesinin $x$ noktasında $f(x)$'ten ayrıldığı gibi, $i$ konumunda $F(i, k)$'den ayrılır. @fig:cof-konig-diagonal bu yöntemi sonlu bir aile için gösteriyor.

::: figure fig:cof-konig-diagonal {fig=f3-cof-konig-diagonal width=0.6}
$\kappa = (1, 2, 2)$ ve $\lambda = (2, 3, 3)$ için König köşegeni. Her satır, toplamın bir elemanının görüntüsüdür, yani çarpımın bir demetidir. $i$ parçasının satırları $i$ sütununda en çok $\kappa_i$ değer kullanır, bunlar gölgelidir. Yeni $d$ demeti $i$ sütununda, $i$ parçasının orada kullanmadığı bir değer alır. Böylece $d$ her satırdan farklıdır.
:::

Cantor teoremi bunun özel bir durumudur.

::: proposition prop:cof-cantor-special (König teoreminden Cantor teoremi)
Her $\kappa$ kardinali için $\kappa < 2^\kappa$.
:::

::: proof
$I$, büyüklüğü $\kappa$ olan bir küme olsun ve her $i \in I$ için $\kappa_i = 1$, $\lambda_i = 2$ alın. $\sum_{i \in I} 1$ toplamı $I \times \{0\}$ kümesinin büyüklüğüdür, yani $\kappa$'dır. $\prod_{i \in I} 2$ çarpımı, $I$'dan $2$'ye giden fonksiyonların kümesinin büyüklüğüdür, yani $2^\kappa$'dır (@def:crd-power). König teoremi $\kappa < 2^\kappa$ verir.
:::

::: lean prop:cof-cantor-special
:::

Bu ispat seçimi kullanır, F1'deki Cantor ispatı ise kullanmaz (@cor:card-power-larger). $\kappa_i < \lambda_i$ hipotezi $\kappa_i \le \lambda_i$ olarak zayıflatılamaz. $\kappa = \lambda = (2, 2)$ için toplam ve çarpım ikisi de $4$'tür. $n < \omega$ olmak üzere $\kappa_n = \lambda_n = 1$ için toplam $\aleph_0$, çarpım $1$'dir.

## Sonlu aileler

Doğal sayılardan oluşan sonlu bir aile için König teoreminin ispatı bir hesaptır. Seçime gerek yoktur, çünkü her $L_i$ en küçük elemanı olan bir sayı kümesidir.

::: algorithm alg:cof-konig-finite (Sonlu bir ailenin köşegen noktası)
Girdi: $i < n$ için $\kappa_i < \lambda_i$ doğal sayıları ve toplamdan çarpıma bir $F$ dönüşümü: $j < \kappa_i$ için $F(i, j)$, $k$ numaralı bileşeni $\lambda_k$'nın altında olan bir demettir. Çıktı: çarpımın, $F$'nin görüntü kümesi dışında kalan bir $d$ demeti.

Her $i < n$ için $j < \kappa_i$ olmak üzere $F(i, j)(i)$ değerlerini işaretleyin ve $d(i)$'yi, $\lambda_i$'nın altında olup işaretlenmemiş en küçük değer yapın.
:::

En çok $\kappa_i$ değer işaretlenir, bu yüzden $d(i) \le \kappa_i < \lambda_i$ olur.

```go file=examples/F3/cof/cof.go region=konig
// Diagonal takes sizes kappa[i] < lambda[i] and a map f from the disjoint sum of the kappa[i] to the product of
// the lambda[i]: for j < kappa[i], f(i, j) is a tuple whose entry k is below lambda[k]. It returns a tuple of the
// product that f misses: entry i avoids entry i of each of the kappa[i] tuples f(i, j).
func Diagonal(kappa, lambda []int, f func(i, j int) []int) []int {
    d := make([]int, len(kappa))
    for i := range kappa {
        used := make([]bool, lambda[i])
        for j := 0; j < kappa[i]; j++ {
            used[f(i, j)[i]] = true
        }
        v := 0
        for used[v] { // stops below lambda[i], since at most kappa[i] values are used
            v++
        }
        d[i] = v
    }
    return d
}
```

Testler algoritmayı dört küçük aile için her dönüşüm üzerinde çalıştırır. $\kappa = (1, 2)$ ve $\lambda = (2, 3)$ için toplamın $3$, çarpımın $6$ elemanı vardır, dolayısıyla $6^3 = 216$ dönüşüm vardır. Her durumda $d$ demeti dönüşümün görüntü kümesinin dışındadır. Testler ayrıca 2000 rastgele aileyi ve dönüşümü de kontrol eder.

::: check chk:cof-konig
1. $\kappa = (1, 1)$ ve $\lambda = (2, 2)$ olsun; $F(0, 0) = (0, 1)$ ve $F(1, 0) = (0, 0)$ alın. @alg:cof-konig-finite algoritmasının $d$ demetini bulun.
2. $\kappa = (1, 2, 3)$ ve $\lambda = (2, 3, 4)$ için toplamı ve çarpımı bulun.
3. @thm:cof-konig teoreminin ispatında seçimin kullanıldığı üç yeri söyleyin.
:::
