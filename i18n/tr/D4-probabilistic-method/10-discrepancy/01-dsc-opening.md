---
title: "Kümeleri dengelemek"
source: content/D4-probabilistic-method/10-discrepancy/01-dsc-opening.md
source_hash: "ca363ecd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir $X$ kümesi üzerinde bir küme sistemi, $X$'in alt kümelerinden oluşan bir $\mathcal{S} = (S_1, \dots, S_m)$ listesidir. Bu, ayrıtları tekrar edebilen ya da boş olabilen bir [[hypergraph|hiperçizgedir]] (@def:fmm-hypergraph). $X$'in elemanlarına nokta deriz. Çoğunlukla $X = [n] = \{1, \dots, n\}$'dir; o zaman sistem, @fig:dsc-opening içindeki gibi, sıfırlardan ve birlerden oluşan bir $m \times n$ matristir.

::: definition def:dsc-discrepancy (Diskrepans)
$\mathcal{S} = (S_1, \dots, S_m)$, $m \ge 1$ olmak üzere, sonlu ve boş olmayan bir $X$ kümesi üzerinde bir küme sistemi olsun. Bir boyama, bir $\chi \colon X \to \{-1, 1\}$ fonksiyonudur. Bir $S \subseteq X$ kümesi için
$$ \chi(S) = \sum_{j \in S} \chi(j) , $$ {#eq:dsc-set-sum}
ve $\chi(\emptyset) = 0$ olsun. $\chi$'nin $\mathcal{S}$ üzerindeki **diskrepans**ı (discrepancy) $\operatorname{disc}(\mathcal{S}, \chi) = \max_i \lvert \chi(S_i) \rvert$, $\mathcal{S}$'nin diskrepansı ise
$$ \operatorname{disc}(\mathcal{S}) = \min_{\chi} \operatorname{disc}(\mathcal{S}, \chi) , $$
yani $2^{\lvert X \rvert}$ boyamanın hepsi üzerinden alınan minimumdur.
:::

::: lean def:dsc-discrepancy
:::

$\chi(S)$ toplamı, $S$'nin rengi $+1$ olan noktalarının sayısından rengi $-1$ olanların sayısının çıkarılmasıyla elde edilir. Dolayısıyla $\chi(S) \equiv \lvert S \rvert \pmod 2$'dir ve büyüklüğü tek sayı olan bir küme için her boyamada $\lvert \chi(S) \rvert \ge 1$'dir. D1'de $\chi(G)$ simgesi bir çizgenin kromatik sayısıdır. Bu bölümde $\chi$ her zaman işaretlerle bir boyamadır ve $\chi(S)$, @eq:dsc-set-sum toplamıdır.

::: example ex:dsc-intervals (Aralıklar)
$n \ge 1$ ve $\mathcal{S}$, $1 \le a \le b \le n$ olan bütün $\{a, a + 1, \dots, b\}$ aralıklarının sistemi olsun. Dönüşümlü $\chi(j) = (-1)^{j+1}$ boyaması her aralığa 0 ya da $\pm 1$ toplamını verir, çünkü işaretler ikişer ikişer sadeleşir. Bir noktalı her aralığın toplamı $\pm 1$'dir. Dolayısıyla sistemin $n(n + 1)/2$ kümesi olduğu hâlde $\operatorname{disc}(\mathcal{S}) = 1$'dir.
:::

Bütün noktaları aynı renkte olan bir $S$ kümesi için $\lvert \chi(S) \rvert = \lvert S \rvert$'dir. Bu, diskrepansı Bölüm 1'in [[property-b|B özelliğine]] bağlar (@def:fmm-property-b).

::: remark rem:dsc-property-b (Küçük diskrepans B özelliğini verir)
Her $i$ için $\operatorname{disc}(\mathcal{S}) < \lvert S_i \rvert$ ise bir en iyi boyama hiçbir kümeyi tek renkli bırakmaz, dolayısıyla hiperçizge B özelliğine sahiptir. B özelliği çok daha azını ister. $n \ge 2$ ile $S_1 = [n]$ ve $S_2 = \{1, 2\}$ için, $\chi(1) = 1$ ve $j \ge 2$ için $\chi(j) = -1$ olan boyama hiçbir kümeyi tek renkli bırakmaz, ama $\chi(S_1) = 2 - n$'dir.
:::

## Rastgele bir boyama

Her $\chi(j)$'yi, birbirinden bağımsız olarak, $1/2$ olasılıkla $+1$, $1/2$ olasılıkla $-1$ seçin. Bir $S$ kümesi için $\chi(S)$ toplamının beklenen değeri 0, varyansı $\lvert S \rvert$'dir. Hoeffding eşitsizliği büyük bir toplamın olasılığını sınırlar, birleşim sınırı da bütün kümeleri birlikte ele alır.

::: theorem thm:dsc-random (Rastgele bir boyama) {lean="none: Chernoff bounds for `±1` sums in counting form are not in Mathlib"}
$n, m \ge 1$ olmak üzere $\mathcal{S} = (S_1, \dots, S_m)$, $[n]$ üzerinde bir küme sistemi olsun ve
$$ t = \sqrt{2 n \ln(2m)} . $$ {#eq:dsc-random-bound}
Düzgün dağılımlı rastgele bir $\chi$ boyaması, pozitif olasılıkla, her $i$ için $\lvert \chi(S_i) \rvert \le t$ eşitsizliğini sağlar. Dolayısıyla $\operatorname{disc}(\mathcal{S}) \le \sqrt{2 n \ln(2m)}$'dir. Özel olarak, $n$ nokta üzerindeki $n$ kümenin diskrepansı en çok $\sqrt{2 n \ln(2n)}$'dir.
:::

::: proof
Bir $S = S_i$ kümesi sabitleyin. $S = \emptyset$ ise $\chi(S) = 0$'dır. Öteki durumda $\chi(S)$, değerleri $[-1, 1]$'de ve beklenen değerleri 0 olan $\lvert S \rvert$ bağımsız terimin toplamıdır. $s > 0$ olsun. $b_j - a_j = 2$ ile Hoeffding eşitsizliği (@thm:hoeffding)
$$ \mathbb{P}(\chi(S) \ge s) \le \exp \left( - \frac{2 s^2}{4 \lvert S \rvert} \right) \le \exp \left( - \frac{s^2}{2n} \right) , $$
ve $\mathbb{P}(\chi(S) \le -s)$ için aynı sınırı verir. $\chi(S)$ toplamı bir tam sayıdır. Dolayısıyla $\chi(S) > t$ olması, $s = \lfloor t \rfloor + 1 > t$ ile $\chi(S) \ge s$ olması demektir. Burada $2m \ge 2$ olduğundan $t > 0$'dır. Böylece
$$ \mathbb{P} \bigl( \lvert \chi(S) \rvert > t \bigr) \le 2 \exp \left( - \frac{s^2}{2n} \right) < 2 \exp \left( - \frac{t^2}{2n} \right) = 2 e^{-\ln(2m)} = \frac{1}{m} . $$
Birleşim sınırı (@thm:union-bound) gereğince, $\lvert \chi(S_i) \rvert > t$ olan bir kümenin bulunması olasılığı $m \cdot (1/m) = 1$'den küçüktür. Dolayısıyla pozitif olasılıkla böyle hiçbir küme yoktur. $m = n$ için sınır $\sqrt{2 n \ln(2n)}$'dir.
:::

::: pitfall pit:dsc-strict (Birleşim sınırı kesin bir eşitsizlik gerektirir)
Tam sayı adımı olmadan ispat $\mathbb{P}(\lvert \chi(S) \rvert > t) \le 1/m$ verir ve birleşim sınırı, yalnızca, kötü bir küme bulunması olasılığının en çok 1 olduğunu verir. Bu hiçbir şey ispatlamaz. $s = \lfloor t \rfloor + 1$ adımı eşitsizliği kesin yapar.
:::

@fig:dsc-random, sınırı rastgele sistemlerin rastgele boyamalarıyla karşılaştırıyor. Sınır, ortalamanın yaklaşık iki katıdır. Rastgele bir sistemin rastgele bir kümesinin yaklaşık $n/2$ noktası vardır, dolayısıyla toplamının standart sapması yaklaşık $\sqrt{n/2}$'dir; ispat ise $\sqrt{n}$ kullanır.

::: figure fig:dsc-random {fig=d4-dsc-random width=1}
$n = 10, 20, \dots, 200$ için, $n$ nokta üzerinde $n$ kümeden oluşan rastgele sistemler; bir küme ile bir noktadan oluşan her ikili $1/2$ olasılıkla bir geliştir (tohum 1). Her sisteme düzgün dağılımlı 20 rastgele boyama yapılır. Noktalar, $\operatorname{disc}(\mathcal{S}, \chi)$'nin 20 değerinin ortalamasını ve en küçüğünü gösterir; eğri, @thm:dsc-random teoreminin $\sqrt{2 n \ln(2n)}$ sınırıdır. $n = 200$'de ortalama $24.85$, en küçük değer 17, sınır ise $48.95$'tir. 400 değerin hepsi eğrinin altındadır.
:::

## Program olarak rastgele boyama

İspat bir algoritma verir: biri sınırı sağlayana kadar boyamalar çekin.

::: algorithm alg:dsc-random (Rastgele boyama)
1. $t = \sqrt{2 n \ln(2m)}$ olsun
2. düzgün dağılımlı rastgele bir $\chi$ boyaması çekin ve her $i$ için $\chi(S_i)$'yi hesaplayın
3. her $i$ için $\lvert \chi(S_i) \rvert \le t$ ise $\chi$'yi döndürün; değilse adım 2'ye gidin
:::

Döngü 1 olasılıkla sona erer. $t$ yerine $\sqrt{2 n \ln(4m)}$ alınırsa her çekiliş $1/2$'den küçük olasılıkla başarısız olur, dolayısıyla çekilişlerin beklenen sayısı 2'den küçüktür. `examples/D4/discrepancy` içindeki `ColorRandom` fonksiyonu, verilen sayıda çekilişten sonra durur.

```go file=examples/D4/discrepancy/discrepancy.go region=random
for k := 0; k < tries; k++ {
    x = RandomColoring(s.N, rng)
    if float64(s.Disc(x)) <= bound {
        return x, true
    }
}
```

Test, `ColorRandom` fonksiyonunun, 100 nokta üzerinde 100 kümeden oluşan 20 rastgele sistemde $32.55$ sınırını 100 çekiliş içinde sağladığını kontrol eder.

::: check chk:dsc-opening
1. $n = 5$ ve $S_1 = \{1, 2, 3\}$, $S_2 = \{3, 4, 5\}$, $S_3 = \{1, 5\}$ olsun. $\operatorname{disc}(\mathcal{S})$'yi bulun.
2. $n = m = 100$ için @thm:dsc-random teoreminin sınırını hesaplayın. Onu, olanaklı en büyük toplam olan $n$ ile karşılaştırın.
3. @thm:dsc-random teoreminin ispatı neden $\lvert S \rvert \le n$ eşitsizliğini kullanır ve $\lvert S \rvert$ üzerine daha iyi bir sınır nerede işe yarar?
:::
