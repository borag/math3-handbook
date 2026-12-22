---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/07-exposure-martingales/exercises.md
source_hash: "52d21a29"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:expo-triangles {level=1}
$n \ge 3$ ile $T$, $G(n, p)$'nin üçgenlerinin sayısı olsun. Bir ikilinin değişmesi $T$'yi en çok $c$ değiştirecek biçimde en küçük $c$'yi bulun. Bir köşedeki ikililerin değişmesi $T$'yi en çok $c'$ değiştirecek biçimde en küçük $c'$'yü bulun. @thm:expo-bounded-differences teoreminin $T$ için verdiği iki pencereden hangisi daha küçüktür?
:::

::: exercise exr:expo-independence-lipschitz {level=1}
Bağımsızlık sayısı $\alpha$'nın ayrıt Lipschitz olduğunu gösterin. Bir çizge ve değişmesi $\alpha$'yı tam olarak 1 değiştiren bir ikili bulun. Aynısını kromatik sayı için yapın.
:::

::: exercise exr:expo-azuma-hundred {level=1}
Bir $(X_i)_{0 \le i \le 100}$ martingalinde her $i$ için $|X_i - X_{i-1}| \le 1$'dir. P3, @prop:mart-azuma önermesinin 1. maddesini kullanarak, bu maddenin $\mathbb{P}(X_{100} - X_0 \ge s) \le 0.01$ verdiği en küçük $s$'yi bulun. $X_{100} - X_0$, değerleri $\{0, 1\}$'de olan 100 bağımsız değişkenin merkezlenmiş toplamı olduğunda aynısını @thm:expo-bounded-differences ile yapın.
:::

::: exercise exr:expo-clique-three {level=1}
$X_0, X_1, X_2, X_3$, $G(3, 1/2)$'nin klik sayısının ayrıt açığa çıkarma martingali olsun. $X_0$'ı ve $X_1$'in iki değerini bulun ve bunların ortalamasının $X_0$ olduğunu kontrol edin.
:::

::: exercise exr:expo-which-lipschitz {level=1}
$[n]$ üzerindeki bir çizgenin dört fonksiyonunu alın: ayrıtların sayısı, yalıtılmış köşelerin sayısı, en büyük derece ve bileşenlerin sayısı. Her biri için, bir ikilinin değişmesi onu en çok $c$ değiştirecek biçimde en küçük $c$'yi bulun.
:::

::: exercise exr:expo-vertex-edges {level=2}
$e(H)$, $H$'nin ayrıtlarının sayısı olsun. $e(G(n, p))$'nin $(Y_i)$ köşe açığa çıkarma martingalini kapalı biçimde bulun ve $|Y_i - Y_{i-1}| \le i - 1$ olduğunu gösterin. @thm:expo-bounded-differences bu adımlarla ne verir?
:::

::: exercise exr:expo-from-azuma {level=2}
$f$ ve $c_k$, @thm:expo-bounded-differences teoremindeki gibi olsun. $\mathbb{P}(Z - \mathbb{E}Z \ge t)$ için bir sınır elde etmek üzere, P3, @prop:mart-azuma önermesinin 1. maddesini ispattaki $(M_k)$ martingaliyle kullanın. Bunu $t = \lambda \sqrt{C}$'de @eq:expo-bounded-differences ile karşılaştırın.
:::

::: exercise exr:expo-clique-windows {level=2}
@thm:expo-bounded-differences ile $G(n, 1/2)$'nin klik sayısı için pencereler bulun: bir kez ayrıtları, bir kez de köşeleri açığa çıkararak. İkisini de @thm:smm-clique-two-point ile karşılaştırın.
:::

::: exercise exr:expo-distinct-values {level=2}
$\xi_1, \dots, \xi_N$ bağımsız ve $[K]$ üzerinde düzgün dağılımlı, $X$ de bunların arasındaki birbirinden farklı değerlerin sayısı olsun. $X$'in sertifikalanabilir olduğunu ve bir $\xi_i$'nin değişmesinin $X$'i en çok 1 değiştirdiğini gösterin. @cor:expo-median $X$ için ne verir?
:::

::: exercise exr:expo-lis-compute {level=2 compute=true}
$n = 10^3$, $10^4$ ve $10^5$ için, @alg:expo-patience algoritmasının verdiği uzunlukla $L_n$'den 400'er örnek alın. Ortalamayı, ortancayı ve örneklem standart sapmasını yazdırın ve standart sapmayı $n^{1/4}$'e ve $n^{1/6}$'ya bölün. Örneklere hangi ölçek uyar?
:::

::: exercise exr:expo-lean-azuma {level=2 lean=true}
Azuma ve Hoeffding eşitsizliğini, her adımda aynı $c$ parametresiyle, Lean'de Mathlib ile ispatlayın. $Y_0$'ın ve geçmiş verildiğinde sonraki her adımın, parametresi $c$ olan alt Gauss moment üreten fonksiyonu varsa $s \ge 0$ için $\mathbb{P}(\sum_{i < n} Y_i \ge s) \le \exp(-s^2/(2nc))$ olduğunu gösterin. `ProbabilityTheory.measure_sum_ge_le_of_hasCondSubgaussianMGF` kullanın.
:::

::: exercise exr:expo-cube-half {level=2}
$n$ çift sayı olsun ve $A \subseteq \{0, 1\}^n$, en çok $n/2$ tane 1 içeren noktaların kümesi olsun. $A$'nın en az $2^{n-1}$ noktası olduğunu ve $|x|$, $x$'teki birlerin sayısı olmak üzere $d_H(x, A) = \max(0, |x| - n/2)$ olduğunu gösterin. Hoeffding eşitsizliğini (P1, @thm:hoeffding) kullanarak $\mathbb{P}(d_H(\xi, A) \ge r) \le \varepsilon$ olan bir $r$ yarıçapı bulun ve onu @thm:expo-cube teoreminin yarıçapıyla karşılaştırın.
:::

::: exercise exr:expo-five-values {level=3}
$k \ge 3$ ve $\alpha > 1/2 + 1/k$, $c > 0$ ve $p = n^{-\alpha}$ olsun. Yüksek olasılıkla, $G(n, p)$'nin en çok $c\sqrt{n}$ köşeli her kümesinin ürettiği çizgenin $k$-boyanabilir olduğunu ispatlayın. $\alpha > 3/4$ için $G(n, p)$'nin kromatik sayısının yüksek olasılıkla ardışık beş değerden birini aldığı sonucunu çıkarın.
:::

::: exercise exr:expo-talagrand-hamming {level=3}
$d_T(x, A) \ge d_H(x, A)/\sqrt{N}$ olduğunu gösterin. @thm:expo-talagrand teoreminden, @thm:expo-cube teoremindeki biçimde bir sınır çıkarın ve iki yarıçapı karşılaştırın.
:::

::: exercise exr:expo-lcs-talagrand {level=3}
$r \ge 1$ olsun ve @def:expo-certifiable tanımını, $I$ kümesi için $|I| \le rs$ olacak biçimde değiştirin. O zaman @thm:expo-certifiable teoreminin, $t\sqrt{b}$ yerine $t\sqrt{rb}$ ile geçerli olduğunu ispatlayın. Bunu $r = 2$ ile, sonlu bir alfabe üzerinde uzunluğu $n$ olan, bağımsız ve düzgün dağılımlı iki kelimenin bir en uzun ortak alt dizisinin uzunluğuna uygulayın ve P3, @exr:mart-azuma-lcs ile karşılaştırın.
:::

::: exercise exr:expo-matching {level=3}
$\nu$, $G(n, p)$'deki ayrık ayrıtların en büyük sayısı olsun. $\nu$'nün, ikili göstergelerinin bir fonksiyonu olarak, sertifikalanabilir ve ayrıt Lipschitz olduğunu gösterin. $p = n^{-3/2}$ için @cor:expo-median sonucunun penceresini @cor:expo-graph-lipschitz sonucunun penceresiyle karşılaştırın.
:::

::: exercise exr:expo-bounded-values {level=4 source=shamirspencer1987}
Shamir ve Spencer'ın makalesini okuyun. $1/2 < \alpha \le 5/6$ için $\chi(G(n, n^{-\alpha}))$'nın değerlerinin sayısı üzerindeki sınırı bulun ve @thm:expo-shamir-spencer teoreminin ispatının hangi adımının değiştiğini açıklayın.
:::

::: exercise exr:expo-talagrand-general {level=4 source=talagrand1995}
Talagrand'ın makalesini okuyun. @thm:expo-talagrand teoreminin orada, olasılık uzaylarının genel bir çarpımı için olan biçimini bulun ve ispatını bu bölümün ispatıyla karşılaştırın.
:::
