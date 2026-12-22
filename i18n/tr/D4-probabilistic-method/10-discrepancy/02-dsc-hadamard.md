---
title: "Alt sınırlar"
source: content/D4-probabilistic-method/10-discrepancy/02-dsc-hadamard.md
source_hash: "ef15afee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:dsc-random, $n$ nokta üzerinde $n$ kümeden oluşan her sisteme, diskrepansı en çok $\sqrt{2 n \ln(2n)}$ olan bir boyama verir. Bu sınırı değerlendirmek için diskrepansı büyük olan sistemlere ihtiyacımız vardır. Bu kısım iki tür verir: bir Hadamard matrisinin kümeleri ve rastgele kümeler. Her ikisinin de diskrepansı $\sqrt{n}$ mertebesindedir.

## Hadamard matrisleri

::: definition def:dsc-hadamard (Hadamard matrisi)
$n \ge 1$ olsun. Elemanları $\{-1, 1\}$'de olan ve $H^{\mathsf T} H = n I$ eşitliğini sağlayan bir $n \times n$ $H$ matrisine $n$ mertebeli bir **Hadamard matrisi** (Hadamard matrix) denir.
:::

::: lean def:dsc-hadamard
:::

Koşul, $H$'nin farklı iki sütununun, elemanlarının tam olarak yarısında aynı olduğunu söyler. $Q = H/\sqrt{n}$ matrisi $Q^{\mathsf T} Q = I$ eşitliğini sağlar, dolayısıyla bir [[orthogonal-matrix|ortogonal matristir]] (@def:orthogonal-matrix). @prop:orthogonal-matrix gereğince $H H^{\mathsf T} = n I$ de geçerlidir ve
$$ \lVert H x \rVert^2 = n \lVert x \rVert^2 \quad \text{şu değerlerin her biri için: } x \in \mathbb{R}^n . $$ {#eq:dsc-hadamard-norm}
A1'in diliyle, $H^{\mathsf T} H = n I$ [[symmetric-matrix|simetrik matrisinin]] tek [[eigenvalue|özdeğeri]] $n$'dir ve [[rayleigh-quotient|Rayleigh bölümü]] (@def:rayleigh-quotient) her $x \ne 0$'da $n$'dir. $H$'nin bir satırını $-1$ ile çarparsak $H^{\mathsf T} H$ çarpımı değişmez. Dolayısıyla her Hadamard matrisinden, ilk sütunu yalnızca birlerden oluşan bir Hadamard matrisi elde ederiz.

Sylvester matrisleri $H_1 = (1)$ ve 2'nin kuvveti olan her $k$ mertebesi için
$$ H_{2k} = \begin{pmatrix} H_k & H_k \\ H_k & -H_k \end{pmatrix} . $$
$H_{2k}^{\mathsf T} H_{2k}$ çarpımının köşegendeki blokları $2 H_k^{\mathsf T} H_k = 2k I$, köşegen dışındaki blokları $H_k^{\mathsf T} H_k - H_k^{\mathsf T} H_k = 0$'dır. Dolayısıyla $H_{2k}$ bir Hadamard matrisidir ve ilk sütunu yalnızca birlerden oluşur. $n \ge 2$ için bir Hadamard matrisinin ilk iki sütunu tam olarak $n/2$ yerde aynıdır, dolayısıyla $n$ çift sayıdır. $n \ge 3$ için, ilk üç sütunun aynı olduğu satırların sayımı, 4'ün $n$'yi böldüğünü gösterir. Hadamard sanısı, 4'ün her katı için bir Hadamard matrisi bulunduğunu söyler ve henüz çözülmemiştir.

::: theorem thm:dsc-hadamard-lower (Hadamard kümeleri) {lean="none: a linear algebra argument with the Hadamard matrix; the proof is long"}
$H$, ilk sütunu yalnızca birlerden oluşan, $n$ mertebeli bir Hadamard matrisi olsun ve $i = 1, \dots, n$ için $S_i = \{j : H_{ij} = 1\}$ olsun. O zaman $[n]$ üzerindeki $\mathcal{S} = (S_1, \dots, S_n)$ sistemi için $\operatorname{disc}(\mathcal{S}) \ge \sqrt{n}/2$'dir.
:::

::: proof
$n = 1$ için sistem yalnızca $\{1\}$ kümesinden oluşur ve diskrepansı $1 \ge 1/2$'dir. $n \ge 2$ olsun; böylece $n$ çift sayıdır. $A$, sıfırlardan ve birlerden oluşan ve $A_{ij} = 1$ olması ancak ve ancak $j \in S_i$ ise doğru olan $n \times n$ matris olsun. O zaman $A = (H + J)/2$'dir; burada $J$, bütün elemanları bir olan matristir. $x \in \{-1, 1\}^n$ bir boyama, $\mathbf{1}$ bütün elemanları bir olan vektör ve $s = \sum_j x_j$ olsun. O zaman $(A x)_i = \chi(S_i)$ ve $J x = s \mathbf{1}$'dir, dolayısıyla
$$ 2 A x = H x + s \mathbf{1} . $$
$H$'nin sütun toplamları $H^{\mathsf T} \mathbf{1}$ vektörünü oluşturur. $H$'nin ilk sütunu $\mathbf{1}$'dir, dolayısıyla toplamı $n$'dir ve öteki her sütun ona ortogonaldir. Bu yüzden $H^{\mathsf T} \mathbf{1} = n e_1$ ve $(H x) \cdot \mathbf{1} = x \cdot H^{\mathsf T} \mathbf{1} = n x_1$ olur. @eq:dsc-hadamard-norm ve $\lVert x \rVert^2 = n$ ile
$$ \lVert 2 A x \rVert^2 = \lVert H x \rVert^2 + 2 s \, (H x) \cdot \mathbf{1} + s^2 n = n^2 + n \bigl( (s + x_1)^2 - 1 \bigr) . $$ {#eq:dsc-hadamard-sum}
$s$ sayısı, her biri tek sayı olan $n$ sayının toplamıdır ve $n$ çift sayıdır; dolayısıyla $s$ çift sayı, $s + x_1$ tek sayıdır. Böylece $(s + x_1)^2 \ge 1$ ve $\lVert 2 A x \rVert^2 \ge n^2$ olur. $n$ tane $(2 (A x)_i)^2$ karesinin en büyüğü en az ortalamaları kadardır, o da en az $n$'dir. Dolayısıyla $\lvert \chi(S_i) \rvert \ge \sqrt{n}/2$ olan bir küme vardır.
:::

$\sqrt{n}/2$'yi parite adımı verir. O olmadan @eq:dsc-hadamard-sum en az $n^2 - n$ verir; bundan da en az $(\sqrt{n} - 1)/2$ olan $\sqrt{n - 1}/2$ sınırı çıkar (@exr:dsc-hadamard-weak).

::: example ex:dsc-sylvester-16 (16 mertebeli Sylvester matrisi)
$H_{16}$ için teorem $\operatorname{disc}(\mathcal{S}) \ge 2$ verir. $2^{16}$ boyamanın hepsi üzerinde yapılan bir arama, @fig:dsc-hadamard içinde görüldüğü gibi, her toplamı $-2$ ya da $2$ olan bir boyama bulur. Dolayısıyla diskrepans tam olarak 2'dir ve sınır burada keskindir.
:::

::: figure fig:dsc-hadamard {fig=d4-dsc-hadamard width=1}
$H_{16}$ Sylvester matrisi; $H_{ij} = 1$ olan hücreler gölgelidir. İlk kümenin 16, öteki 15 kümenin her birinin 8 noktası vardır. Sütunların üstündeki işaretler, $2^{16}$ boyamanın hepsi üzerinde yapılan bir aramada bulunan ilk en iyi boyamadır; sağdaki sayılar onun küme toplamlarıdır. Her toplam $-2$ ya da $2$'dir.
:::

## Rastgele kümeler

$n$ kümeden oluşan sistemlerin çoğunun da diskrepansı $\sqrt{n}$ mertebesindedir. İspat, bir binom dağılımının en büyük olasılığı üzerine bir sınır gerektirir.

::: lemma lem:dsc-central (En büyük binom olasılığı) {lean="none: Mathlib has no upper bound of the central binomial coefficient by `2^n/√n`; the proof is long"}
$n \ge 1$ olsun. O zaman her $k$ için $\binom{n}{k} 2^{-n} < 1/\sqrt{n}$'dir.
:::

::: proof
$n = 1$ için en büyük değer $1/2 < 1$'dir. $m \ge 1$ ve $P_m = \binom{2m}{m} 4^{-m}$ olsun. O zaman $P_m = \prod_{k=1}^{m} (2k - 1)/(2k)$'dir. $(2k - 1)(2k + 1) < (2k)^2$ olduğundan her çarpan için $(2k - 1)^2/(2k)^2 < (2k - 1)/(2k + 1)$ olur. Bu sınırların çarpımı teleskopik olarak sadeleşir, dolayısıyla
$$ P_m^2 < \prod_{k=1}^{m} \frac{2k - 1}{2k + 1} = \frac{1}{2m + 1} . $$
$n = 2m$ için $\binom{n}{k} 2^{-n}$ sayılarının en büyüğü $P_m < 1/\sqrt{n + 1}$'dir. $n = 2m + 1$ için en büyüğü $\binom{2m+1}{m} 2^{-2m-1} = P_m (2m + 1)/(2m + 2)$'dir. Bu, $\sqrt{2m + 1}/(2m + 2) < 1/\sqrt{2m + 1}$'den küçüktür.
:::

::: proposition prop:dsc-random-lower (Rastgele kümeler) {lean="none: rests on lem:dsc-central and a union bound over colorings"}
$n \ge 64$ olsun ve $S_1, \dots, S_n$, $[n]$'nin bağımsız ve düzgün dağılımlı rastgele alt kümeleri olsun. O zaman
$$ \mathbb{P} \left( \operatorname{disc}(\mathcal{S}) \le \frac{\sqrt{n}}{8} \right) \le \left( \frac{3}{4} \right)^n . $$
:::

::: proof
Bir $\chi$ boyaması sabitleyin; $P$ ve $N$, renkleri sırasıyla $+1$ ve $-1$ olan noktaların kümeleri olsun. $S$, $[n]$'nin düzgün dağılımlı rastgele bir alt kümesi olsun; böylece her nokta, birbirinden bağımsız olarak, $1/2$ olasılıkla $S$'dedir. O zaman
$$ \chi(S) = \lvert S \cap P \rvert + \bigl( \lvert N \rvert - \lvert S \cap N \rvert \bigr) - \lvert N \rvert . $$
İlk iki terim, $P$'nin $S$'deki noktalarını ve $N$'nin $S$ dışındaki noktalarını sayar. $n$ noktanın her biri, birbirinden bağımsız olarak, $1/2$ olasılıkla sayılır. Dolayısıyla $\chi(S) + \lvert N \rvert$, $n$ ve $1/2$ parametreli binom dağılımına sahiptir. @lem:dsc-central gereğince $\chi(S)$'nin her değerinin olasılığı $1/\sqrt{n}$'den küçüktür. $t = \sqrt{n}/8$ olsun. $[-t, t]$ aralığı en çok $2t + 1$ tam sayı içerir, dolayısıyla
$$ \mathbb{P}(\lvert \chi(S) \rvert \le t) < \frac{2t + 1}{\sqrt{n}} = \frac{1}{4} + \frac{1}{\sqrt{n}} \le \frac{3}{8} , $$
burada son adım $\sqrt{n} \ge 8$ kullanır. Kümeler bağımsızdır, dolayısıyla $n$ kümenin hepsi için $\lvert \chi(S_i) \rvert \le t$ olması olasılığı $(3/8)^n$'den küçüktür. $\operatorname{disc}(\mathcal{S}) \le t$ olayı, bu özelliği olan bir boyamanın bulunduğunu söyler. $2^n$ boyama üzerinden birleşim sınırı gereğince, bunun olasılığı $2^n (3/8)^n = (3/4)^n$'den küçüktür.
:::

@thm:dsc-random teoreminin $\sqrt{2 n \ln(2n)}$ üst sınırı ile bu alt sınırlar arasında $\sqrt{\ln n}$ mertebesinde bir çarpan vardır. @sec:dsc-spencer kısmı bu çarpanı kaldırır.

::: check chk:dsc-hadamard
1. $H_4$ Sylvester matrisinin dört kümesini yazın ve ilk kümenin 4, ötekilerin her birinin 2 noktası olduğunu kontrol edin.
2. @thm:dsc-hadamard-lower teoreminin ispatı, $H$'nin ilk sütununun yalnızca birlerden oluştuğunu nerede kullanır?
3. $n = 100$ için @prop:dsc-random-lower önermesinin $(3/4)^n$ sınırını hesaplayın. Bu, rastgele bir sistem hakkında ne söyler?
:::
