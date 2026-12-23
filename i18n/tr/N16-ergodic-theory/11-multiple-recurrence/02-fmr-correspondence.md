---
title: Kümelerden sistemlere
source: content/N16-ergodic-theory/11-multiple-recurrence/02-fmr-correspondence.md
source_hash: "f2d180db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $E$ tam sayılar kümesi, sıfırlardan ve birlerden oluşan bir dizidir. Kaydırma bu diziyi hareket ettirir ve birlerin uzun bir aralıktaki oranı, bir yörünge boyunca alınan bir ortalamadır. Limitte ortalamalar bir ölçüye dönüşür.

::: theorem thm:fmr-correspondence (Furstenberg eşleme ilkesi)
$E \subseteq \mathbb{Z}$ olsun. Öyle bir $(X, \mathcal{B}, \mu, T)$ standart tersinir sistemi ve $\mu(A) = d^*(E)$ olan öyle bir $A \in \mathcal{B}$ kümesi vardır ki bütün $k \ge 1$ ve bütün $n_1, \dots, n_k \in \mathbb{Z}$ için
$$ d^*\big( E \cap (E - n_1) \cap \dots \cap (E - n_k) \big) \ge \mu\big( A \cap T^{-n_1}A \cap \dots \cap T^{-n_k}A \big) . $$ {#eq:fmr-correspondence}
:::

Buna **Furstenberg eşleme ilkesi** (Furstenberg correspondence principle) denir. Soldaki küme $a$'yı ancak ve ancak $a, a + n_1, \dots, a + n_k$ sayılarının hepsi $E$'de ise içerir. Demek ki $A$'nın çok sayıda ortak dönüşünün olduğu bir sistem, $E$'de çok sayıda örüntü verir.

::: proof
*Nokta.* $X = \{0, 1\}^{\mathbb{Z}}$ olsun. Bu kompakt bir metrik uzaydır ve $(Tx)_n = x_{n+1}$ kaydırması bir homeomorfizmadır. $A = \{ x : x_0 = 1 \}$ olsun. $A$ kümesi hem açık hem kapalıdır. $\omega \in X$, $m \in E$ için $\omega_m = 1$ ve $m \notin E$ için $\omega_m = 0$ olan dizi olsun. Bütün $m$ ve $n$ tam sayıları için
$$ T^m \omega \in T^{-n}A \iff \omega_{m + n} = 1 \iff m + n \in E \iff m \in E - n . $$ {#eq:fmr-dictionary}

*Ölçü.* @eq:fmr-banach-density gereğince, $N_i \to \infty$ ve $\frac{1}{N_i} \lvert E \cap I_i \rvert \to d^*(E)$ olan $I_i = [M_i, M_i + N_i)$ aralıkları vardır. Şöyle tanımlayalım:
$$ \mu_i = \frac{1}{N_i} \sum_{m \in I_i} \delta_{T^m \omega} . $$
Her $\mu_i$, $X$ üzerinde bir olasılık ölçüsüdür. $C(X)$ uzayı ayrılabilirdir (@cor:sw-separable). Dolayısıyla @prop:wtop-sequential gereğince, $f \mapsto \int f \, d\mu_i$ fonksiyonellerinin bir alt dizisi her $f \in C(X)$'te yakınsar. Alt dizi için de $\mu_i$ gösterimini kullanırız. Limit, $1$ fonksiyonunda $1$ değerini alan pozitif bir fonksiyoneldir. @thm:rmk-riesz gereğince bu, $X$ üzerindeki bir $\mu$ Borel olasılık ölçüsü için $f \mapsto \int f \, d\mu$'dür.

*Değişmezlik.* $f \in C(X)$ için, $f(T^{m+1}\omega)$ ve $f(T^m \omega)$ değerlerinin $m \in I_i$ üzerinden toplamları iki terimde farklıdır. Demek ki $\int f \circ T \, d\mu_i - \int f \, d\mu_i$ mutlak değerce en çok $\frac{2}{N_i} \max \lvert f \rvert$'dir. Böylece her $f \in C(X)$ için $\int f \circ T \, d\mu = \int f \, d\mu$ olur ve @thm:rmk-riesz içindeki teklik gereğince $T$, $\mu$'yü korur. Demek ki $(X, \mathcal{B}, \mu, T)$ standart tersinir bir sistemdir.

*Küme.* $A$ hem açık hem kapalı olduğundan $W = A \cap T^{-n_1}A \cap \dots \cap T^{-n_k}A$ kümesinin gösterge fonksiyonu süreklidir. @eq:fmr-dictionary gereğince
$$ \mu_i(W) = \frac{1}{N_i} \Big\lvert I_i \cap E \cap (E - n_1) \cap \dots \cap (E - n_k) \Big\rvert . $$
Sol taraf $\mu(W)$'ye yakınsar. Sağ taraf en çok $\frac{s_{N_i}}{N_i}$'dir; burada $s_N$, $E \cap (E - n_1) \cap \dots \cap (E - n_k)$ kümesinin uzunluğu $N$ olan bir aralıktaki en büyük eleman sayısıdır. Bu oran, üst Banach yoğunluğuna yakınsar. Demek ki @eq:fmr-correspondence sağlanır. Aynı formül, $E - n_j$ kümeleri olmadan, $\mu(A) = \lim \frac{1}{N_i} \lvert I_i \cap E \rvert = d^*(E)$ verir.
:::

@fig:fmr-correspondence içinde aralığın $24$ yeri vardır. Teorem gitgide uzayan aralıklar alır.

::: figure fig:fmr-correspondence {fig=n16-fmr-correspondence width=0.95}
Kaydırmanın bir noktası olarak bir $E$ kümesi. $I$ aralığındaki, $m \in E$ ve $m + 2 \in E$ olan her $m$ başlangıcı, $A \cap T^{-2}A$ içinde bir $T^m \omega$ noktasıdır. Bu başlangıçların oranı, ortalaması alınmış ölçü için $A \cap T^{-2}A$ kümesinin ölçüsüdür.
:::

::: example ex:fmr-odd-even (Tek sayılar ve rastgele kümeler)
Tek sayılar için sistemin, ölçüleri $\frac12$ olan ve $T$'nin yerlerini değiştirdiği iki noktası vardır; $A$ bunlardan biridir. $\mu(A \cap T^{-n}A)$ sayısı, $n$ çift sayıysa $\frac12$, tek sayıysa $0$'dır. Şimdi her tam sayıyı, birbirinden bağımsız olarak, $\frac12$ olasılıkla $E$'ye koyun. Hemen hemen kesin olarak $E$ her uzunlukta blok içerir, dolayısıyla $d^*(E) = 1$'dir ve $\mu$, birlerden oluşan dizideki nokta kütlesi olabilir. $[1, N]$ aralıkları ise $\mu(A) = \frac12$ ile Bernoulli kaydırmasını verir.
:::

## İspatlamamız gereken

$k \ge 1$ olsun ve $A$, bir sistemde ölçüsü pozitif olan bir küme olsun. Şu koşul sağlanıyorsa $A$ *uzunluğu $k$ olan aritmetik diziler boyunca döner* deriz:
$$ \liminf_{N \to \infty} \frac1N \sum_{n=0}^{N-1} \mu\big( A \cap T^{-n}A \cap T^{-2n}A \cap \dots \cap T^{-(k-1)n}A \big) > 0 . $$ {#eq:fmr-positive}
Furstenberg teoremi bunun her sistem, $\mu(A) > 0$ olan her $A$ ve her $k$ için doğru olduğunu söyler (@thm:fmr-multiple-recurrence).

Bunun yeterli olduğunu görelim. $d^*(E) > 0$ olsun ve @thm:fmr-correspondence içindeki sistemi ve $A$ kümesini alalım. @eq:fmr-positive sağlanıyorsa toplamın sonsuz sayıda terimi pozitiftir, dolayısıyla $n \ge 1$ olan pozitif bir terim vardır. $n_j = jn$ ile @eq:fmr-correspondence gereğince, $a, a + n, \dots, a + (k-1)n \in E$ olan bütün $a$'ların kümesinin üst Banach yoğunluğu pozitiftir. Özel olarak bu küme boş değildir ve $E$, $k$ terimli bir aritmetik dizi içerir.

$k = 1$ için @eq:fmr-positive içindeki ortalama $\mu(A)$'dır. $k = 2$ için ortalama ergodik teorem $\int \lvert P 1_A \rvert^2 \, d\mu \ge \mu(A)^2$ limitini verir; burada $P$, değişmez fonksiyonlar üzerine izdüşümdür. $k = 3$'ten itibaren, $T$'nin tek bir kuvveti üzerine hiçbir teorem yetmez.

Neden yalnızca bir iyi $n$ değil de pozitif bir ortalama istiyoruz? İspat, sistemi küçük parçalardan kurar ve her adımda bir önceki parçanın çok sayıda iyi anına ihtiyaç duyar.

::: check chk:fmr-correspondence
1. $E$, $5$'in katlarının kümesi olsun. Sistemi ve $A$'yı betimleyin; $k = 1$ ile $n_1 = 1$ ve $n_1 = 5$ için @eq:fmr-correspondence eşitsizliğinin iki tarafını hesaplayın.
2. İspat, $A$'nın hem açık hem kapalı olduğunu nerede kullanır?
3. $E$, pozitif çift tam sayılardan ve $m \equiv 0$ ya da $1 \pmod 5$ olan negatif $m$ tam sayılarından oluşsun. $d^*(E)$'yi ve, ispattaki sistemle, $n_1 = 1$ için @eq:fmr-correspondence eşitsizliğinin iki tarafını hesaplayın.
:::
