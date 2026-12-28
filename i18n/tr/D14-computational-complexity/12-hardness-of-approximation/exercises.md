---
title: Alıştırmalar
source: content/D14-computational-complexity/12-hardness-of-approximation/exercises.md
source_hash: "977f50ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:inap-half-cut {level=1}
İlmeksiz bir çizgenin köşelerini bir sırayla alın. Her köşeyi, önceki köşelere giden ayrıtlarının en az yarısını kestiği tarafa koyun. (a) Kesimin bütün ayrıtların en az yarısını içerdiğini gösterin. (b) En büyük kesiminin $4$ ayrıtı olan bir çizge, bir sıra ve her beraberlikte bir seçim bulun ki kural yalnızca $2$ ayrıt kessin.
:::

::: exercise exr:inap-vertex-cover-two {level=1}
Önceki bir ayrıtla ortak ucu olmayan bir ayrıt kaldığı sürece, bir çizgenin ayrıtlarını birer birer alın. Seçilen bütün ayrıtların iki ucunu da çıktı olarak verin. Bunun, köşe sayısı en küçük köşe sayısının en çok iki katı olan bir köşe örtüsü olduğunu gösterin ve çarpanın tam olarak $2$ olduğu çizgeler bulun.
:::

::: exercise exr:inap-random-assignment {level=1}
$m$ tümcenin her birinin, farklı değişkenler üzerinde tam olarak üç literali vardır. (a) Rastgele bir atamanın ortalama $\frac78 m$ tümceyi sağladığını gösterin. (b) En az $\frac78 m$ tümceyi polinom zamanda sağlayan, rastgele bitleri olmayan bir algoritma verin. (c) $m \leq 7$ olan böyle bir formülün sağlanabilir olduğu sonucunu çıkarın.
:::

::: exercise exr:inap-subset-sum {level=1}
$a_1, \dots, a_n$ ve $B$ pozitif tam sayılar olsun. Toplamı olabildiğince büyük, ama en çok $B$ olan bir indis kümesi bulun. (a) Bunun, girdinin uzunluğuna ve $1/\varepsilon$'a göre polinom zamanlı bir şeması olduğunu gösterin. (b) Hangi $\varepsilon$ için cevap kesindir? Bu neden $\mathrm{P} = \mathrm{NP}$ olduğunu göstermez?
:::

::: exercise exr:inap-metric-tsp {level=2}
$n \geq 3$ şehir için uzaklıklar simetrik ve en az $0$ olsun ve üçgen eşitsizliğini sağlasın. (a) Bir [[minimum-spanning-tree|en küçük kapsayan ağaçtan]], uzunluğu en küçük uzunluğun en çok iki katı olan bir tur bulun. (b) Oranı $\frac32$'ye iyileştirin. (İpucu: $D$, ağaçtaki derecesi tek sayı olan şehirlerin kümesi olsun. $D$ üzerinde en küçük uzunluklu bir mükemmel eşleme ekleyin; bu, polinom zamanda bulunur [@edmonds1965a].)
:::

::: exercise exr:inap-small-values {level=2}
$P$, değerleri tam sayı olan ve bir $p$ polinomu için $\mathrm{opt}(x) \leq p(|x|)$ olan bir en büyükleme problemi olsun. $|x|$ ve $1/\varepsilon$'a göre polinom zamanlı bir algoritmanın $P$ için bir şema olduğunu varsayın. En iyi değerin polinom zamanda kesin olarak bulunduğunu gösterin. Bundan en büyük bağımsız küme için ne çıkar? Akıl yürütme sırt çantası için neden başarısız olur?
:::

::: exercise exr:inap-compose {level=2}
$P$, $\alpha_1$, $\beta_1$ sabitleriyle $Q$'ya, $Q$ da $\alpha_2$, $\beta_2$ ile $R$'ye L-indirgensin. $P$'nin $\alpha_1 \alpha_2$ ve $\beta_1 \beta_2$ sabitleriyle $R$'ye L-indirgendiğini gösterin.
:::

::: exercise exr:inap-clique-product {level=2}
$G^{(k)}$ çizgesinin köşeleri, $G$'nin $k$ köşelik listeleridir. İki farklı liste, her yerde elemanları eşitse ya da $G$ içinde birleştirilmişse birleştirilir. $\omega$ en büyük bir kliğin büyüklüğü olsun. (a) $\omega(G^{(k)}) = \omega(G)^k$ olduğunu gösterin. (b) En büyük klik için bir yaklaşım algoritmasının $0 < \rho < 1$ olan sabit bir $\rho$ oranı var. O zaman problemin bir şeması olduğunu gösterin.
:::

::: exercise exr:inap-sqrt-colours {level=2}
$n$ köşeli bir çizgenin üç renkle uygun bir boyaması var, ama onu bilmiyoruz. Polinom zamanda, en çok $3 \lceil \sqrt n \, \rceil$ renkle uygun bir boyama bulun. (İpucu: bir köşenin komşuları iki renkle boyanabilir.)
:::

::: exercise exr:inap-greedy-cover {level=2}
$k \geq 2$ olmak üzere, her biri $2^k - 1$ noktalı $2$ satır alın. Sütunları $2^{k-1}, \dots, 2, 1$ sütunlu bloklara ayırın. Kümeler, iki satır ve $k$ bloktur. $2$ küme yettiği hâlde açgözlü kuralın $k$ küme aldığını gösterin. Oranı, noktaların $n$ sayısı için $\ln n$ ile karşılaştırın.
:::

::: exercise exr:inap-label-trivial {level=2}
Her etiket örtüsü örneği için, ayrıtların en az $1/|\Sigma_V|$ oranını sağlayan bir etiketlemeyi polinom zamanda bulun. Bu, @cor:inap-label-cover içindeki alfabeler hakkında ne söyler?
:::

::: exercise exr:inap-full-program {level=2}
Bütün ağırlıklar pozitif olsun. (a) $\mathrm{sdp}(G) = w(E)$ eşitliğinin ancak ve ancak çizge iki parçalı ise, yani bir kesim bütün ayrıtları içeriyor ise geçerli olduğunu gösterin. (b) Birim vektörler programa en az $(1 - \varepsilon) w(E)$ değerini veriyor. Rastgele düzlemin ortalama en az $(1 - \sqrt\varepsilon) w(E)$ kestiğini gösterin. (İpucu: $0 \leq t \leq \frac\pi2$ için $\sin t \geq \frac{2t}{\pi}$.)
:::

::: exercise exr:inap-unique-perfect {level=2}
$\Gamma$, $k$ etiketli bir tek çözümlü oyun olsun. $\mathrm{val}(\Gamma) = 1$ olup olmadığına polinom zamanda karar verin ve varsa bütün ayrıtları sağlayan bir etiketleme bulun. Çizge bağlantılı olmayabilir.
:::

::: exercise exr:inap-max-two-sat {level=3}
MAX-2SAT'ta her tümcenin, farklı değişkenler üzerinde bir ya da iki literali vardır. MAX-2SAT'ın APX-zor olduğunu gösterin. (İpucu: $a \vee b \vee c$ yerine, yeni bir $w$ değişkeniyle, on tane $a$, $b$, $c$, $w$, $\bar a \vee \bar b$, $\bar b \vee \bar c$, $\bar c \vee \bar a$, $a \vee \bar w$, $b \vee \bar w$, $c \vee \bar w$ tümcesini koyun.)
:::

::: exercise exr:inap-steiner {level=3}
Ayrıt uzunlukları olan bir çizge ve *terminal* denen köşelerden oluşan bir küme veriliyor. Bir Steiner ağacı, çizgede bütün terminalleri içeren bir ağaçtır ve en küçük uzunluklu bir Steiner ağacı istiyoruz. Bütün uzunluklar $1$ olsa bile bu problemin APX-zor olduğunu gösterin. (İpucu: derecesi sınırlı bir köşe örtüsü probleminden başlayın. Terminaller eski ayrıtlardır. Her birini iki ucuyla ve bütün eski köşeleri birbiriyle birleştirin.)
:::

::: exercise exr:inap-two-sat-vectors {level=4}
MAX-2SAT için, ortalama değeri en az $0.878\,\mathrm{opt}$ olan, rastgele bitli bir yaklaşım algoritması bulun. Her değişken için bir $v_i$ birim vektörü ve “doğru” değeri için bir $v_0$ vektörü daha kullanın. Programınızın, $w(E)$ yerine tümcelerin $m$ sayısıyla, @eq:inap-accuracy içindeki gibi çözülebildiğini varsayın. (İpucu: bir tümcenin değerini, pozitif çarpanlarla $\frac{1 \pm \langle v_i, v_j \rangle}{2}$ terimlerinin toplamı olarak yazın.)
:::

::: exercise exr:inap-descent {level=2 compute=true}
`Vectors` ve `Round` fonksiyonlarını $3$, $5$, $7$ ve $9$ köşeli döngüler, $4$, $5$ ve $6$ köşeli tam çizgeler ve Petersen çizgesi için kullanın. (a) Vektörlerin değerini @eq:inap-eigenvalue-bound sınırıyla karşılaştırın. (b) En büyük kesimi tam bir aramayla bulun ve oranı hesaplayın. (c) $10\,000$ rastgele düzlem hangi ortalamayı verir?
:::

::: exercise exr:inap-lean-cut {level=2 lean=true}
İlmeksiz her çizgenin, ayrıtlarının en az yarısını içeren bir kesimi olduğunu Lean'de ispatlayın. $E$ kümesinin elemanları köşe ikilileridir ve $s$ her köşeye bir taraf verir.

```lean
import Mathlib.Algebra.BigOperators.Fin
import Mathlib.Data.Fintype.Pi
import Mathlib.Tactic

open Finset

theorem exists_large_cut {n : ℕ} (E : Finset (Fin n × Fin n)) (h : ∀ e ∈ E, e.1 ≠ e.2) :
    ∃ s : Fin n → Bool, E.card ≤ 2 * (E.filter fun e => s e.1 ≠ s e.2).card := by
  sorry
```
:::
