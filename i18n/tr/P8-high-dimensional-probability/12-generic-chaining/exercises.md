---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/12-generic-chaining/exercises.md
source_hash: "48f5b89c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gnc-two-points {level=1}
$T = \{s, t\}$ ve $d(s, t) = a$ olsun. $\gamma_2(T, d)$ değerini bulun. Bunu, kanonik metriği $d$ olan merkezlenmiş bir Gauss süreci için $\mathbb{E} \max(X_s, X_t)$ ile karşılaştırın.
:::

::: exercise exr:gnc-sizes {level=1}
1. $2^{2^n}$, $\sqrt{\log 2^{2^n}}$ ve $2^{n/2}$ değerlerini $n \le 4$ için hesaplayın.
2. Artan kümelerden oluşan başka bir dizi için $\lvert V_n \rvert \le 2^n$ olsun ve $d(t, V_0) + \sum_{n \ge 1} \sqrt n \, d(t, V_n)$ toplamı alınsın. Bütün uzaklıkları $1$'e eşit olan $2^k$ nokta alın. Bu toplamın en küçük supremumu hangi mertebedendir? Bunu $\gamma_2(T, d)$ ile karşılaştırın.
:::

::: exercise exr:gnc-lipschitz {level=1}
$f : T \to T'$ fonksiyonu $d'(f(s), f(t)) \le L \, d(s, t)$ eşitsizliğini bütün $s, t \in T$ için sağlasın. $\gamma_2(f(T), d') \le L \, \gamma_2(T, d)$ olduğunu gösterin. Bir $T \subset \mathbb{R}^n$ kümesinin bir alt uzaya izdüşümü için bundan ne çıkar?
:::

::: exercise exr:gnc-cardinality {level=1}
$T$'nin $N \ge 2$ noktası olsun. $\gamma_2(T, d) \le 4.2 \, \Delta(T) \sqrt{\log N}$ olduğunu gösterin.
:::

::: exercise exr:gnc-dudley {level=2}
@prop:gnc-dudley önermesini ispatlayın. $I < \infty$ entropi integrali olsun ve $\varepsilon_n$, $N(T, d, \varepsilon) \le 2^{2^n}$ koşulunu sağlayan bütün $\varepsilon > 0$ sayılarının infimumu olsun.

1. $\Delta(T)$ ve $\sum_{n \ge 0} 2^{n/2} \varepsilon_n$ için, bir sabit çarpı $I$ biçiminde üst sınırlar bulun.
2. Yarıçapları $\varepsilon_0, \varepsilon_1, \ldots$ sayılarından biraz daha büyük olan ağlardan kabul edilebilir bir dizi kurun.
:::

::: exercise exr:gnc-partitions {level=2}
@prop:gnc-partitions içindeki sağ eşitsizliği ispatlayın. $S = \sup_t \sum_n 2^{n/2} d(t, T_n) < \infty$ olan kabul edilebilir bir $(T_n)$ dizisi alın.

1. $T$'yi, $T_n$'nin en yakın noktasına ve $d(t, T_n)$ değerinin $2$ çarpanı farkıyla büyüklüğüne göre hücrelere ayırın. $2^{-n} \Delta(T)$ değerinin altındaki bütün uzaklıklar aynı sınıftadır. $t$'nin hücresinin çapının en çok $4 d(t, T_n) + 2 \cdot 2^{-n} \Delta(T)$ olduğunu gösterin.
2. Bu hücrelerden kabul edilebilir bir bölüntü dizisi kurun ve $C$'yi bulun.
:::

::: exercise exr:gnc-equal {level=2}
$T$'nin $N \ge 2$ noktası olsun ve $s \ne t$ için $d(s, t) = a$ olsun. $\gamma_2(T, d) = a \sum_n 2^{n/2}$ olduğunu gösterin; burada toplam $n = 0$ ve $2^{2^n} < N$ koşulunu sağlayan bütün $n \ge 1$ üzerindendir. Buradan $0.7 \, a \sqrt{\log N} \le \gamma_2(T, d) \le 4.2 \, a \sqrt{\log N}$ sonucunu çıkarın.
:::

::: exercise exr:gnc-union {level=2}
$d$, $T \cup S$ üzerinde bir uzaklık olsun ve $T \cap S \ne \emptyset$ olsun. $\gamma_2(T \cup S, d) \le (2 + \sqrt2) \max( \gamma_2(T, d), \gamma_2(S, d) )$ olduğunu gösterin. Ortak bir nokta neden gereklidir?
:::

::: exercise exr:gnc-tail {level=2}
@cor:gnc-tail sonucunu ispatlayın. $u \ge 0$ için $m \ge 0$, $2^m \ge u^2$ koşulunu sağlayan en küçük tam sayı olsun.

1. $n \le m$ düzeylerinin halkalarının yerine $t_0$'dan $T_m$'nin her noktasına giden bir halka koyun ve @eq:gnc-tail eşitsizliğini ispatlayın.
2. $\mathbb{E} Y^2$ için sınırı elde etmek üzere kuyruğun integralini alın.
:::

::: exercise exr:gnc-chevet {level=2}
@cor:gnc-chevet sonucunu ispatlayın. $T \times S$ üzerinde $X_{x,y} = \langle Ax, y \rangle$ olsun.

1. $\lVert X_{x,y} - X_{x',y'} \rVert_{\psi_2} \le C K \big( r(S) \lvert x - x' \rvert + r(T) \lvert y - y' \rvert \big)$ olduğunu gösterin.
2. Sonucun ardından gelen Gauss süreciyle karşılaştırın.
:::

::: exercise exr:gnc-subset {level=2}
$T$'nin kabul edilebilir bir dizisinin, bir $S$ alt kümesinin dışında noktaları olabilir.

1. $S \subseteq T$ sonlu ve boş olmayan bir küme olsun. $\gamma_2(S, d) \le 2 \gamma_2(T, d)$ olduğunu gösterin.
2. Bir doğru üzerindeki üç noktayla $2$ çarpanının en iyi çarpan olduğunu gösterin.
:::

::: exercise exr:gnc-hull {level=3}
@prop:gnc-hull önermesini, $2$ çarpanı farkıyla en iyi olan kabul edilebilir bir diziyle ispatlayın.

1. $t$'nin zincirinin halkalarının, bir $\theta \le CM$ sayısı ile $\sum_{n \ge 1} 2^{n/2} d(\pi_n(t), \pi_{n-1}(t)) \le \theta$ eşitsizliğini sağladığını gösterin.
2. $n$ düzeyinin halkalarını $L^2$ normu $\theta \, 2^{-n/2}$ olacak şekilde ölçekleyin, onları aynı diziye yerleştirin ve @eq:gnc-hull bağıntısını ispatlayın.
3. $X_t$'yi dışbükey bileşimlerin limiti olarak yazın.
:::

::: exercise exr:gnc-measure {level=3}
@prop:gnc-measure önermesini ispatlayın.

1. Sağ eşitsizlik için $T_n$ kümeleri üzerindeki düzgün ölçüleri $2^{-n-1}$ ağırlıklarıyla karıştırın.
2. Sol eşitsizlik için $r_n(t)$, $\mu(B(t, \varepsilon)) \ge 2^{-2^n}$ koşulunu sağlayan bütün $\varepsilon > 0$ sayılarının infimumu olsun. $\sum_n 2^{n/2} r_n(t)$ toplamını @eq:gnc-measure içindeki supremumla sınırlayın.
3. $r_n(t) \le 2^{-j} \Delta(T)$ koşulunu sağlayan ve karşılıklı uzaklıkları en az $4 \cdot 2^{-j} \Delta(T)$ olan $t$ noktalarından oluşan maksimal kümeler alın ve ispatı bitirin.
:::

::: exercise exr:gnc-ellipsoid {level=3}
@prop:gnc-ellipsoid içindeki sağ eşitsizliği Gauss değişkenleri kullanmadan ispatlayın. Koordinatları $2^k \le i < 2^{k+1}$ bloklarına yerleştirin ve $x^{(k)}$, $x$'in $k$ bloğundaki parçası olsun.

1. $\alpha_k = a_{2^k}$ olsun. $\sum_k 2^k \alpha_k^2$ toplamını ve $\lvert x^{(k)} \rvert$ uzunluklarını $x \in \mathcal{E}$ için sınırlayın.
2. Her $l$ için $k < l$ bloklarındaki ağlardan bir $V_l$ kümesi kurun. Ağın yarıçapı $\lvert x^{(k)} \rvert$ değerinin büyüklüğüne bağlı olabilir.
3. $\sum_l 2^{l/2} d(x, V_l)$ toplamını sınırlayın ve ispatı @exr:gnc-subset yardımıyla bitirin.
:::

::: exercise exr:gnc-escape {level=3}
$A$, @lem:gnc-increments içindeki gibi bir matris olsun ve $T \subseteq S^{n-1}$ kapalı ve boş olmayan bir küme olsun.

1. Evrensel $c, C > 0$ sabitleriyle şunu gösterin: $m \ge C K^4 (w(T) + 1)^2$ ise $\mathbb{P}(\ker A \cap T \ne \emptyset) \le 2 \exp(-cm/K^4)$ olur.
2. Bunu bir Gauss matrisi için @thm:gcp-escape ile karşılaştırın.
3. $A$'nın elemanları bağımsız rastgele işaretler olsun ve $n \ge 2$ olsun. Madde 1'deki olasılığın $2^{1-m}$ olduğu iki noktalı bir $T$ kümesi bulun.
:::

::: exercise exr:gnc-bernoulli {level=4 source=bednorzlatala2014}
$T \subseteq \ell^2$ boş olmayan bir küme olsun.

1. @eq:gnc-bernoulli-easy bağıntısını ispatlayın ve $b(T) \le \sup_{t \in T_1} \sum_i \lvert t_i \rvert + \sqrt{\pi/2} \, w(T_2)$ eşitsizliğinin $T \subseteq T_1 + T_2$ ise geçerli olduğunu gösterin.
2. @thm:gnc-bernoulli teoreminin, sonlu dizilerden oluşan bütün sonlu kümeler için bir $C$ sabitiyle geçerli olduğunu varsayın. Teoremi, $b(T) < \infty$ olan sayılabilir bir $T = \{t^1, t^2, \ldots\}$ kümesi için aynı $C$ ile ispatlayın. $t^1, \ldots, t^k$ dizilerini $k$ koordinatından sonra kesin ve ayrışımların bir limitini bulun.
3. Sonucu bütün $T$ kümelerine genişletin.
:::

::: exercise exr:gnc-computing {level=2 compute=true}
$1 \le n \le 30$ olmak üzere $\mathbb{R}^n$ içinde, $10$ ile $200$ arasında standart Gauss noktasından oluşan $50$ rastgele küme çekin ve her noktayı, $U \in [0, 1]$ düzgün dağılımlı olmak üzere $10^{-2U}$ ile çarpın. @alg:gnc-partition ile $Q$'yu ve $2000$ örnekten $w(T)$ için bir kestirim hesaplayın. $Q/w(T)$ oranının uç değerleri nelerdir? @eq:gnc-computing gereğince hangi değerler olanaksızdır?
:::

::: exercise exr:gnc-lean-sums {level=2 lean=true}
Bu bölümün iki sayma olgusunu Lean'de ispatlayın.

```lean
open Finset

example (m : ℕ) :
    ∑ n ∈ range (m + 1), (√2 : ℝ) ^ n ≤ 4 * √2 ^ m := by
  sorry

example {α : Type*} (T : Finset α) (n : ℕ) (h : #T ≤ 2 ^ 2 ^ n) :
    #(T ×ˢ T) ≤ 2 ^ 2 ^ (n + 1) := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Sütun maksimumlarının toplamının en büyük satır toplamından neden çok daha büyük olabildiğini @fig:gnc-two-sums yardımıyla açıklayın.
- **Tartışın.** Ana teoremin sabiti büyüktür. Böyle bir teorem hangi sorular için yararlıdır?
- **Proje.** @alg:gnc-partition algoritmasını, bir parça @lem:gnc-cut içindeki kuralla kesilecek ve $F(H)$ için örneklerden elde edilen kestirimler kullanılacak şekilde değiştirin. Sonuçları karşılaştırın.
