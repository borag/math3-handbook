---
title: Alıştırmalar
source: content/A5-galois-theory/09-quintic/exercises.md
source_hash: "bc12955a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:quin-x5-6x-3-roots {level=1}
$x^5 - 6x + 3$ polinomunun tam üç gerçek kökü olduğunu gösterin ve her birinin çevresinde uzunluğu 1 olan, uçları tam sayı olan bir aralık bulun.
:::

::: exercise exr:quin-x5-5x-12-irreducible {level=1}
$f = x^5 - 5x + 12$ polinomu $\mathbb{Q}$ üzerinde indirgenemez mi? Eisenstein ölçütü $f$ için hiçbir asalda uygulanamaz. $f(x - 2)$ polinomunu hesaplayın ve ölçütü onun üzerinde uygulayın.
:::

::: exercise exr:quin-which-transpositions {level=1}
1. $S_5$ içindeki on transpozisyondan hangi $\tau$ için $(1\ 2\ 3\ 4\ 5)$ ve $\tau$, $S_5$'i üretir?
2. $(1\ 2\ 3\ 4\ 5\ 6)$ ve $(1\ 4)$ elemanlarının $S_6$'yı üretmediğini gösterin. (Üç nokta ikilisinden oluşan ve grubun her elemanının bu ikilileri yine bu kümedeki ikililere gönderdiği bir küme bulun.)
:::

::: exercise exr:quin-conjugation-type {level=1}
$f \in \mathbb{Q}[x]$, derecesi 5 olan ayrılabilir bir polinom olsun ve $r$ tane gerçek kökü bulunsun. $r$ sayısının 1, 3 ya da 5 olduğunu gösterin ve her durumda karmaşık eşlenik almanın kökler üzerindeki devir tipini yazın.
:::

::: exercise exr:quin-x5-6x-3-group {level=2}
$x^5 - 6x + 3$ polinomunun $\mathbb{Q}$ üzerindeki Galois grubunun $S_5$ olduğunu ispatlayın. Parçalanma cisminin derecesi kaçtır?
:::

::: exercise exr:quin-s4-not-generated {level=2}
1. $(1\ 2\ 3\ 4)$ ve $(1\ 3)$ elemanlarının $S_4$ içinde mertebesi 8 olan bir grup ürettiğini gösterin. Bu grup, köşeleri sırayla $1, 2, 3, 4$ olan bir karenin simetrileridir.
2. $(1\ 2\ 3\ 4)$ ve $(1\ 2)$ elemanlarının $S_4$'ü ürettiğini gösterin.
3. 1\. maddede @prop:quin-cycle-transposition için verilen ispatın hangi adımı bozulur?
:::

::: exercise exr:quin-x5-x-1 {level=2}
$f = x^5 - x - 1$ olsun.

1. $f$ polinomunun tek bir gerçek kökü olduğunu gösterin.
2. @thm:quin-example için verilen ispatın $f$ için neden bir transpozisyon vermediğini açıklayın.
3. 2 modülünde $f = (x^2 + x + 1)(x^3 + x^2 + 1)$ olduğunu kontrol edin. $f$, 2 modülünde karesiz olduğu için Dedekind teoremi (@thm:cgal-dedekind) bu durumda grupta devir tipi $(2, 3)$ olan bir eleman verir. Bunu ve $f$ polinomunun indirgenemez olduğunu varsayarak $f$ polinomunun grubunun $S_5$ olduğunu gösterin.
:::

::: exercise exr:quin-x5-2-two-roots {level=2}
$\alpha = \sqrt[5]{2}$ ve $\zeta = e^{2\pi i/5}$ olsun. $\mathbb{Q}(\alpha, \alpha\zeta)$ cisminin $x^5 - 2$ polinomunun parçalanma cismi olduğunu ve derecesinin 20 olduğunu gösterin. $\alpha$ ve $\alpha\zeta$ elemanlarını sabit bırakan bir otomorfizma hangi kökleri sabit bırakır? @thm:quin-galois-prime ile karşılaştırın.
:::

::: exercise exr:quin-cos11 {level=2}
$\zeta = e^{2\pi i/11}$ ve $c = \zeta + \zeta^{-1}$ olsun. $1 + \zeta + \dots + \zeta^{10} = 0$ eşitliğini kullanarak $c^5 + c^4 - 4c^3 - 3c^2 + 3c + 1 = 0$ olduğunu gösterin. $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 10$ olduğunu bilerek bu beşinci dereceden polinomun $\mathbb{Q}$ üzerinde indirgenemez olduğu sonucunu çıkarın.
:::

::: exercise exr:quin-septic {level=2}
$f = x^7 - 18x^5 + 24x^3 + 128x - 2$ ve $g = f + 2$ olsun. $g(\pm 1) = \pm 135$, $g(\pm 3) = \mp 1155$ ve $g(\pm 5) = \pm 25515$ olduğunu kontrol edin. $f$ polinomunun en az beş gerçek kökü olduğunu ve $f$ polinomunun indirgenemez olduğunu çıkarın. $f$ polinomunun tam beş gerçek kökü olduğu bilindiğine göre Galois grubu nedir?
:::

::: exercise exr:quin-compute-search {level=2 compute=true}
`examples/A5/quintic` paketindeki `RealRoots`, `Eisenstein` ve `Search` fonksiyonlarını kullanın.

1. $x^5 - 4x + 2$, $x^5 - x - 1$ ve @exr:quin-septic içindeki yedinci dereceden polinomun gerçek köklerini Sturm dizileriyle sayın.
2. `Search(20)` komutunu çalıştırın. Bu komut, $\lvert a\rvert, \lvert b\rvert \le 20$ olan ve bir asala göre Eisenstein olup tam üç gerçek kökü bulunan $x^5 + ax + b$ polinomlarını listeler. Kaç tane var? Her birinin grubu neden $S_5$'tir?
3. Eisenstein koşulu olmadan bu üç terimlilerden kaç tanesinin üç gerçek kökü vardır? Bunların her biri indirgenemez midir?
:::

::: exercise exr:quin-lean-s5 {level=2 lean=true}
Mathlib, $n \ge 5$ için $S_n$ grubunun çözülebilir olmadığını `Equiv.Perm.not_isSolvable` lemmasında ispatlar. Bu lemma bir $X$ tipini ve kardinal olarak $5 \le \#X$ ispatını alır. Onu kullanarak aşağıdakini ispatlayın.

```lean
example (n : ℕ) (hn : 5 ≤ n) : ¬ Group.IsSolvable (Equiv.Perm (Fin n)) := by
  sorry
```
:::

::: lean exr:quin-lean-s5
:::

::: exercise exr:quin-transitive-transposition {level=3}
$p$ bir asal ve $G \subseteq S_p$ bir transpozisyon içeren geçişli bir alt grup olsun. $G = S_p$ olduğunu gösterin. ($i = j$ ya da $(i\ j) \in G$ olduğunda $i \sim j$ yazın. $\sim$ ilişkisinin bir denklik bağıntısı olduğunu, $G$ grubunun sınıfları permüte ettiğini ve sınıfların eşit büyüklükte olduğunu gösterin.)
:::

::: exercise exr:quin-cycle-gcd {level=3}
$n \ge 2$, $\sigma = (1\ 2\ \dots\ n)$ ve $1 \le a < b \le n$ olsun. $\sigma$ ve $(a\ b)$ elemanlarının, ancak ve ancak $\gcd(b - a, n) = 1$ ise $S_n$'yi ürettiğini gösterin.
:::

::: exercise exr:quin-solvable-prime {level=3}
$p$ bir asal ve $G \subseteq S_p$ çözülebilir geçişli bir alt grup olsun.

1. $N$, $G$ grubunun minimal bir normal alt grubu olsun. $N$ grubunun değişmeli olduğunu ve $e$ dışındaki her elemanının aynı asal $q$ mertebesine sahip olduğunu gösterin. ($N$ grubunun türetilmiş serisinin aşikâr olmayan son terimi $G$ içinde normaldir.)
2. $N$ grubunun yörüngelerinin eşit büyüklükte olduğunu, dolayısıyla $N$ grubunun geçişli olduğunu gösterin. $q = p$ ve $\lvert N\rvert = p$ olduğunu çıkarın.
3. $G$ grubunun, mertebesi $p$ olan bir alt grubun normalleyeninde, yani $\mathbb{Z}/p$ üzerindeki $k \mapsto ak + b$ dönüşümleri grubunda yer aldığını ve $G$ grubunun yalnızca birim elemanının iki noktayı sabit bıraktığını çıkarın.
:::

::: exercise exr:quin-general-discriminant {level=3}
$t_1, \dots, t_n$, karakteristiği 0 olan $K$ üzerinde değişkenler olsun ve $\delta = \prod_{i < j}(t_i - t_j)$ olsun. $\sigma \in S_n$ için $\sigma(\delta) = \operatorname{sgn}(\sigma)\delta$ olduğunu gösterin. $K(t_1, \dots, t_n)$ içinde $A_n$ grubunun sabit cisminin, $E = K(e_1, \dots, e_n)$ olmak üzere $E(\delta)$ olduğunu ve $\delta^2 \in E$ olduğunu çıkarın.
:::

::: exercise exr:quin-abel1826b {level=4 source=abel1826b}
Abel [@abel1826b], genel beşinci dereceden denklemin köklerle çözülebilir olmadığını ispatladı. Onun lemmasını kabul edin: bir kök için verilen formüldeki her köklü ifade, $t_1, \dots, t_5$ köklerinin rasyonel bir fonksiyonudur. $K$ cisminin birim kökleri içerdiğini de varsayın ve $E = K(e_1, \dots, e_5)$ yazın.

1. $r \in K(t_1, \dots, t_5)$ için bir $p$ asalıyla $r^p = u \in E$ olsun ve $r \notin E$ olsun. Her $\sigma \in S_5$ elemanının $r$ elemanını bir $p$. dereceden $\zeta$ birim kökü için $\zeta^{k(\sigma)}r$ elemanına gönderdiğini ve $\sigma \mapsto k(\sigma)$ dönüşümünün $\mathbb{Z}/p$ üzerine örten bir homomorfizma olduğunu gösterin.
2. $p = 2$ olduğunu ve $r$ elemanının, $\delta$ @exr:quin-general-discriminant içindeki gibi olmak üzere, $\delta$ ile $E$ içindeki bir elemanın çarpımı olduğunu çıkarın.
3. Aynı akıl yürütmeyi $E(\delta)$ üzerinde $S_5$ yerine $A_5$ ile tekrarlayın. Kule neden $t_1$ elemanını içermeyen $E(\delta)$ cisminde durur? @fig:quin-tower-fails ile karşılaştırın.
:::

::: exercise exr:quin-ruffini1799 {level=4 source=ruffini1799}
Ruffini [@ruffini1799], genel beşinci dereceden denklemin köklerle çözülebilir olmadığının ilk ispatını verdi. Bir çözümdeki her köklü ifadenin köklerin rasyonel bir fonksiyonu olduğunu ispatsız varsaydı. Abel bu adımı 1826'da ispatladı.

1. Bu adımın ikinci dereceden denklemin formülü için geçerli olduğunu gösterin: $x^2 + bx + c$ polinomunun $t_1, t_2$ kökleri için $\sqrt{b^2 - 4c}$ ifadesi $\pm(t_1 - t_2)$ değerine eşittir.
2. $x^3 - 2$ için $\sqrt[3]{2}$ köklü ifadesi parçalanma cisminin içindedir. $\mathbb{Q}$ üzerinde $\sqrt[3]{2}$ için, tepesi $x^3 - 2$ polinomunun parçalanma cisminin içinde olmayan bir kök kulesi verin.
3. @prop:kumm-radical-galois-closure ve Galois ölçütünün Ruffini'nin ispatındaki boşluğu nasıl önlediğini açıklayın.
:::
