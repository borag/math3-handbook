---
title: "Alıştırmalar"
source: content/T5-local-fields/02-completions/exercises.md
source_hash: "260aade9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lcmp-digits {level=1}
0, 1, 2, 3, 4 basamaklarıyla $\frac17$'nin ve $-1$'in $\mathbb{Q}_5$'teki ilk altı basamağını bulun.
:::

::: exercise exr:lcmp-series-coefficients {level=1}
$\mathbb{F}_2[[t]]$'de $\frac{1}{1 + t + t^3}$'ün ilk altı katsayısını bulun. Bütün katsayıların dizisinin periyodu nedir?
:::

::: exercise exr:lcmp-residue-field {level=1}
$K$, $\mathbb{F}_2(t)$'nin $P = t^2 + t + 1$'in yerindeki tamlaması olsun. $K$'nin kalan sınıfı cismini betimleyin, bir temsilciler kümesi verin ve $t^3$'ün basamaklarını bulun. $\lvert P \rvert_K$ nedir?
:::

::: exercise exr:lcmp-which-converge {level=1}
Bu serilerden hangileri $\mathbb{Q}_3$'te yakınsar?
$$ \text{(a)} \;\; \sum_{n \geq 1} \frac{3^n}{n^2} \qquad \text{(b)} \;\; \sum_{n \geq 0} \bigl( 2^{3^n} + 1 \bigr) \qquad \text{(c)} \;\; \sum_{n \geq 1} \frac{1}{n(n + 1)} $$
:::

::: exercise exr:lcmp-exponential {level=2}
$\sum_{n \geq 0} \frac{p^n}{n!}$ serisinin, tek sayı olan her $p$ asalı için $\mathbb{Q}_p$'de yakınsadığını ve $p = 2$ için ıraksadığını gösterin.
:::

::: exercise exr:lcmp-product {level=2}
$K$, Arşimetçi olmayan bir mutlak değerle tam olsun ve $a_n \in K$, bütün $n \geq 0$ için $1 + a_n \neq 0$ olsun. $P_n = (1 + a_0)(1 + a_1) \cdots (1 + a_n)$ çarpımlarının ancak ve ancak $a_n \to 0$ ise 0'dan farklı bir limite yakınsadığını gösterin.
:::

::: exercise exr:lcmp-density {level=2}
$x \in \mathbb{R}$, $y \in \mathbb{Q}_2$, $\varepsilon > 0$ ve $N \geq 1$ olsun. $\mathbb{R}$'de $\lvert r - x \rvert < \varepsilon$ ve $\lvert r - y \rvert_2 \leq 2^{-N}$ olan bir $r$ rasyonel sayısı bulun. Demek ki $r \mapsto (r, r)$ ile gömülen $\mathbb{Q}$, $\mathbb{R} \times \mathbb{Q}_2$'de yoğundur. İpucu: $r$'yi $\frac{2^Nj}{3^M}$ sayılarıyla değiştirin. Sonra $x = 1$, $y = 0$, $\varepsilon = \frac{1}{10}$ ve $N = 3$ için böyle bir $r$ verin.
:::

::: exercise exr:lcmp-compact-subgroup {level=2}
$K$, Arşimetçi olmayan bir mutlak değeri olan bir cisim ve $H$, $K^\times$'in kompakt bir alt grubu olsun. $H \subseteq U_K$ olduğunu gösterin. Demek ki bir yerel cisim için $U_K$, $K^\times$'in en büyük kompakt alt grubudur.
:::

::: exercise exr:lcmp-index {level=2}
$K$'nin, yerel üreteci $\pi$ olan bir ayrık değerlemesi olsun ve kalan sınıfı cisminin $q$ elemanı olsun. $\mathcal{O}_K/\pi^n\mathcal{O}_K$'nin $q^n$ elemanı olduğunu gösterin. Bir $K$ yerel cismi için, $x \neq 0$ olan bütün $x \in \mathcal{O}_K$'ler için, $\lvert x \rvert_K^{-1}$'in $x\mathcal{O}_K$'nin $\mathcal{O}_K$'deki indeksi olduğu sonucunu çıkarın.
:::

::: exercise exr:lcmp-not-isomorphic {level=2}
$p$ ve $l$ farklı asallar olsun.

1. $p$ tek sayı olsun. $\mathbb{Q}_p$'deki her birim kökün mertebesinin $p - 1$'i böldüğünü gösterin.
2. $\mathbb{Q}_p$ ve $\mathbb{Q}_l$ cisimlerinin izomorf olmadığını gösterin. Her iki asal da tek sayıysa @prop:padl-roots-of-unity önermesini, biri 2 ise @prop:padl-squares önermesini kullanın.
:::

::: exercise exr:lcmp-infinite-algebraic {level=3}
$K$ bir yerel cisim ve $L$, $K$'yi içeren, $K$'ninkini genişleten bir mutlak değeri olan bir cisim olsun. $L$'nin yerel kompakt olduğunu varsayın. $L$'nin $K$'nin sonlu bir genişlemesi olduğunu gösterin. Demek ki $K$'nin hiçbir sonsuz cebirsel genişlemesi yerel kompakt değildir.
:::

::: exercise exr:lcmp-transcendental {level=3}
$k$ bir cisim olsun. $k((t))$'deki $x = \sum_{i \geq 1} t^{i!}$ serisinin $k(t)$ üzerinde cebirsel olmadığını gösterin. Sonlu ya da sayılabilir $k$ için, $k((t))$'nin $k(t)$ üzerinde cebirsel olmayan sayılamaz sayıda elemanı olduğunu sayarak gösterin.
:::

::: exercise exr:lcmp-no-subsequence {level=3}
$K$, aşikâr olmayan ve Arşimetçi olmayan bir mutlak değeri olan bir cisim olsun. Aşağıdaki iki durumun her birinde $\mathcal{O}_K$'nin kompakt olmadığını doğrudan gösterin.

1. Kalan sınıfı cismi sonsuzdur. $\mathcal{O}_K$'de yakınsak alt dizisi olmayan bir dizi ve sınırlı olmayan bir sürekli $\mathcal{O}_K \to \mathbb{R}$ fonksiyonu bulun.
2. Değerleme ayrık değildir. $\mathfrak{m}_K$'de yakınsak alt dizisi olmayan bir dizi ve sınırlı olan ama en büyük değeri olmayan bir sürekli $\mathcal{O}_K \to \mathbb{R}$ fonksiyonu bulun.
:::

::: exercise exr:lcmp-finite-index {level=3}
1. $K$, karakteristiği 0 olan bir yerel cisim olsun. $K$'nin toplamsal grubunun, $K$'den başka sonlu indeksli bir alt grubu olmadığını gösterin.
2. $\mathbb{F}_q((t))$'nin toplamsal grubunun, indeksi $q$ olan sonsuz sayıda açık alt grubu olduğunu gösterin.
:::

::: exercise exr:lcmp-closed-subgroups {level=3}
$\mathbb{Z}_p$ toplamsal grubunun her kapalı alt grubunun $\mathbb{Z}_p$'nin bir ideali olduğunu gösterin ve bunların hepsini sıralayın. $\mathbb{F}_p[[t]]$'nin, ideal olmayan kapalı bir alt grubunu bulun.
:::

::: exercise exr:lcmp-rational-exponents {level=4 source=hahn1907}
$k$ bir cisim olsun. $a_r \in k$ olan $x = \sum_{r \in \mathbb{Q}} a_rt^r$ formal toplamlarını alırız. $x$'in *desteği*, $a_r \neq 0$ olan $r$'lerin kümesidir. $x \neq 0$ için $v(x)$, varsa, desteğin en küçük elemanı olsun ve $c > 1$ ile $\lvert x \rvert = c^{-v(x)}$ olsun.

1. $K$, destekleri her sınırın altında yalnızca sonlu sayıda eleman içeren toplamların kümesi olsun. $K$'nin bir cisim olduğunu, tam olduğunu, değer grubunun pozitif gerçek sayılarda yoğun olduğunu ve kalan sınıfı cisminin $k$ olduğunu gösterin.
2. $K$'nin, $k((t^{1/n}))$ cisimlerinin hiçbirinde olmayan bir elemanını bulun.
3. Rasyonel sayıların bir kümesinin, boş olmayan her alt kümesinin bir en küçük elemanı varsa kümeye *iyi sıralı* denir. Hahn iyi sıralı kümeler üzerindeki toplamları inceledi [@hahn1907]. Destekleri iyi sıralı olan iki toplamın çarpımının tanımlı olduğunu ve desteğinin iyi sıralı olduğunu gösterin.
4. $k$'nin karakteristiği $p > 0$ olsun ve $y = \sum_{n \geq 1} t^{-1/p^n}$ olsun. $y^p - y = \frac1t$ olduğunu ve $y \notin K$ olduğunu gösterin.
:::

::: exercise exr:lcmp-thousand-digits {level=2 compute=true}
$x \in \mathbb{Z}_7$'nin, kareler olan $0, 1, 4, 9, 16, \ldots$ konumlarındaki basamağı 1, öteki bütün konumlardaki basamağı 0 olsun. $y \in \mathbb{F}_7[[t]]$'nin basamakları da aynı olsun. $\frac1x$'in ve $\frac1y$'nin ilk 1000 basamağını @alg:lcmp-inverse ile hesaplayın ve onları bir çarpmayla kontrol edin. İlk on basamağı ve son beşini verin. Basamakların kaçı 0'dır?
:::

::: exercise exr:lcmp-lean {level=2 lean=true}
@prop:lcmp-series önermesinin birinci maddesini Lean'de ispatlayın: Arşimetçi olmayan bir mutlak değeri olan bir tam cisimde terimler 0'a giderse kısmi toplamlar yakınsar. Mathlib'de mutlak değer üzerindeki varsayım `IsUltrametricDist`'tir.

```lean
import Mathlib

open Filter Topology

example {K : Type*} [NormedField K] [IsUltrametricDist K] [CompleteSpace K]
    (a : ℕ → K) (h : Tendsto a atTop (𝓝 0)) :
    ∃ s, Tendsto (fun n => ∑ i ∈ Finset.range n, a i) atTop (𝓝 s) := by
  sorry
```
:::

::: lean exr:lcmp-lean
:::

## Konuşalım

1. $\mathbb{Q}_p$'de bir seri, terimleri 0'a gider gitmez yakınsar. Gerçek seriler üzerine bir dersin hangi olguları kolaylaşır ve hangileri yanlış olur?
2. $\mathbb{Z}_2$ ve $\mathbb{F}_2[[t]]$ halkaları aynı metrik uzaydır. Bir halka hakkındaki hangi sorular yalnızca metrikle yanıtlanabilir ve hangileri için eldeler gerekir?
3. Bir yerel cismin sonsuz sayıda yerel üreteci vardır ve hiçbiri ötekilerden daha iyi değildir. Bunu bir uzunluk birimi seçimiyle ya da bir vektör uzayında bir taban seçimiyle karşılaştırın. Bu bölümün hangi formülleri seçime bağlıdır?
4. Bir yerel cismin tanımı sonlu bir kalan sınıfı cismi ister. $\mathbb{C}((t))$'ye izin verseydik neyi kaybederdik?
5. *Öğretin.* Bir arkadaşınıza, bir kalemle ve limit için bir formül olmadan, $1 + 2 + 4 + 8 + \cdots$ toplamının $\mathbb{Q}_2$'de neden $-1$ olduğunu açıklayın. Disklerin resmini kullanın ve $\mathbb{Q}_3$'teki $1 + 3 + 9 + \cdots$ toplamını arkadaşınızın bulmasını sağlayın.

Küçük bir proje: $\mathbb{Q}$'nun $\sqrt{-1}$, $\sqrt2$, $\sqrt{-2}$, $\sqrt3$, $\sqrt{-3}$, $\sqrt5$ ve $\sqrt7$ ile elde edilen kuadratik genişlemelerini alın. Her $p \leq 13$ asalı için cismin $p$'nin üstündeki yerlerdeki tamlamalarını bulun. Hangi $p$'ler için iki yer olduğunu gösteren bir tablo yapın ve $p$'nin kalanlarında bir kural arayın.
