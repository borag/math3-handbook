---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/11-derandomization/exercises.md
source_hash: "ed26d57d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:drnd-cycle-hand {level=1}
@alg:drnd-max-cut algoritmasını, köşeler döngü boyunca sıralanmış olarak $C_5$ döngüsü üzerinde çalıştırın. Tarafları, her adımdan sonraki koşullu beklenen değeri ve kesimin büyüklüğünü verin. Bu kesim bir en büyük kesim midir?
:::

::: exercise exr:drnd-sat-hand {level=1}
@alg:drnd-max-sat algoritmasını $x_1 \lor x_2$, $\neg x_1 \lor x_2$, $x_1 \lor \neg x_2$ ve $\neg x_1 \lor \neg x_2$ dört tümcesi üzerinde çalıştırın. Dördünün hepsini sağlayan bir atama olmadığını, dolayısıyla $(1 - 2^{-k}) m$ sınırının $k = 2$ için iyileştirilemeyeceğini gösterin.
:::

::: exercise exr:drnd-tic-tac-toe {level=1}
Kazanma kümeleri 8 doğru olan, 3'e 3'lük tahta üzerindeki Yapan-Bozan oyununda $\Phi_0$'ı ve Yapan ortadaki hücreyi aldıktan sonraki potansiyeli hesaplayın. @thm:drnd-erdos-selfridge neden uygulanmaz? Yapan'ın kazandığını gösterin.
:::

::: exercise exr:drnd-ramsey-small {level=1}
@prop:drnd-ramsey-coloring önermesinin sınırını $k = 3$ ve $n = 5$ için hesaplayın ve $K_5$'in tek renkli üçgen içermeyen bir boyamasını bulun. $n = 6$ için sınır nedir?
:::

::: exercise exr:drnd-poly-size {level=1}
$p = 7$ ve $k = 3$ için @thm:drnd-polynomial-space teoreminin uzayının kaç noktası vardır? Bunu, 7 değişken için @thm:drnd-sample-lower teoreminin sınırıyla karşılaştırın.
:::

::: exercise exr:drnd-greedy-bad {level=2}
$t \ge 2$ bir çift sayı olsun ve $G$, parçaları $x_1, \dots, x_t$ ve $y_1, \dots, y_t$ olan $K_{t,t}$'den $x_i y_i$ ayrıtları çıkarılarak elde edilen çizge olsun. @alg:drnd-max-cut algoritmasını $x_1, y_1, x_2, y_2, \dots$ sırasıyla çalıştırın. Bütün ayrıtları içeren bir kesim varken algoritmanın $t(t-1)$ ayrıttan $t^2/2$ tanesini kestiğini gösterin.
:::

::: exercise exr:drnd-weighted-cut {level=2}
Bir çizgenin her $e$ ayrıtının bir $c_e \ge 0$ ağırlığı, bu ağırlıkların toplamı da $C$ olsun. @alg:drnd-max-cut algoritmasını, ağırlığı en az $C/2$ olan bir kesim bulacak biçimde değiştirin ve bunu ispatlayın.
:::

::: exercise exr:drnd-breaker-first {level=2}
İlk hamleyi Bozan yapsın. $\sum_{A} 2^{-\lvert A \rvert} < 1$ ise Bozan'ın kazandığını ispatlayın. Toplamı 1 olan ve üzerinde Yapan'ın kazandığı bir aile bulun.
:::

::: exercise exr:drnd-property-b {level=2}
$H$, $k \ge 2$ olmak üzere $2^{k-1}$'den az ayrıtı olan $k$-düzgün bir hiperçizge olsun. Koşullu beklenen değerler yöntemiyle, köşelerinin tek renkli ayrıtı olmayan bir 2-boyamasını bulun (@def:fmm-property-b). Çalışma süresi nedir?
:::

::: exercise exr:drnd-small-sets {level=2}
$S_1, \dots, S_m \subseteq [n]$ kümelerinin her birinin en çok $s \ge 1$ noktası olsun. @thm:drnd-set-balancing teoreminin ispatını, $\lvert \chi(S_i) \rvert < \sqrt{2 s \ln(2m)}$ eşitsizliğini her $i$ için sağlayan bir boyama bulacak biçimde değiştirin.
:::

::: exercise exr:drnd-lean-step {level=2 lean=true}
Lean 4'te Mathlib ile, gerçek sayılar için $a \le (x + y)/2$ olmasının $a \le x$ ya da $a \le y$ olmasını verdiğini ispatlayın. Sonra adımı, boş olmayan sonlu bir seçenekler kümesi için `Finset.exists_le_of_le_expect` ile ispatlayın: $a$ en çok $f$'nin $s$ üzerindeki ortalamasıysa bir $i \in s$ için $a \le f(i)$ olur.
:::

::: exercise exr:drnd-compute-cut {level=2 compute=true}
`examples/D4/derandom` içindeki programlarla, 20 köşe üzerinde ayrıt olasılığı $1/2$ olan 50 rastgele çizge çekin. `MaxCut` ve `EnumerationCut` fonksiyonlarının kesimlerini, 20 rastgele kesimin en iyisini ve bir en büyük kesimi karşılaştırın. Her yöntem en büyük kesimden ne kadar uzaktır?
:::

::: exercise exr:drnd-three-wise {level=3}
$b \ge 2$ olsun ve $B_1, \dots, B_{b+1}$ bağımsız, düzgün dağılımlı bitler olsun. $1 \in S$ olan $S \subseteq [b+1]$ kümeleri için @eq:drnd-parity ile tanımlanan $2^b$ tane $Y_S$ bitinin 3'lü bağımsız olduğunu ispatlayın. Uzaylarının büyüklüğünü @thm:drnd-sample-lower teoreminin sınırıyla karşılaştırın.
:::

::: exercise exr:drnd-biased {level=3}
Yanlı bir oyunda sırayla, Yapan bir nokta, sonra Bozan $q \ge 1$ nokta alır. $\sum_A (1 + q)^{-\lvert A \rvert} < 1/(1 + q)$ ise Bozan'ın kazandığını ispatlayın. Terimleri $(1 + q)^{-f(A)}$ olan potansiyeli kullanın.
:::

::: exercise exr:drnd-kwise-sat {level=3}
$\varphi$, $n$ değişkenli ve $m$ tümceli bir 3-SAT formülü olsun. Değişkenlerin değerleri 3'lü bağımsız, düzgün dağılımlı bitlerse sağlanan tümcelerin beklenen sayısının $7m/8$ olduğunu gösterin. @exr:drnd-three-wise ile, $O(n)$ nokta üzerinde bir aramayla, en az $7m/8$ tümceyi sağlayan bir atama bulun.
:::

::: exercise exr:drnd-full-independence {level=3}
$X_1, \dots, X_n$ sonlu bir uzay üzerinde bağımsız rastgele değişkenler olsun ve $X_j$, $s_j \ge 2$ değeri pozitif olasılıkla alsın. Uzayın, olasılığı pozitif olan en az $s_1 s_2 \cdots s_n$ noktası olduğunu ispatlayın. $k = n$ için @thm:drnd-sample-lower ile karşılaştırın.
:::

::: exercise exr:drnd-lattice {level=4 source=raghavan1988}
$A$, elemanları $[0, 1]$ içinde olan $m \times n$ bir matris ve $p \in [0, 1]^n$ olsun. Bir kötümser kestiriciyle, $\lvert \sum_j a_{ij} (q_j - p_j) \rvert < \sqrt{n \ln(4m)/2}$ eşitsizliğini her $i$ için sağlayan bir $q \in \{0, 1\}^n$ bulun. Hoeffding lemmasını kullanın: beklenen değeri 0 ve değerleri $[a, b]$ içinde olan $Z$ için $\mathbb{E} e^{\lambda Z} \le e^{\lambda^2 (b - a)^2/8}$ (@lem:lln-hoeffding-lemma).
:::

::: exercise exr:drnd-cube-lines {level=4 source=erdosselfridge1973}
$k \ge 2$ ve $d \ge 1$ olsun. $[k]^d$ tahtasındaki “bir sırada $k$ nokta” oyununda kazanma kümeleri, $k$ noktalı doğrulardır. $((k+2)^d - k^d)/2$ doğru olduğunu gösterin. Buradan, $(k+2)^d - k^d < 2^k$ ise Bozan'ın kazandığını çıkarın ve bunun $d = 2$ ve $d = 3$ için verdiği en küçük $k$'yi bulun.
:::
