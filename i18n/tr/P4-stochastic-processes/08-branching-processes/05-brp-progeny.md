---
title: "Toplam soy"
source: content/P4-stochastic-processes/08-branching-processes/05-brp-progeny.md
source_hash: "fe0ee930"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tükenen bir soyun toplam üye sayısı sonludur. Bu sayının, her yavru dağılımı için, bir formülü vardır.

::: definition def:brp-progeny (Toplam soy)
Bir dallanma sürecinin **toplam soy**u (total progeny) şudur:
$$ N = Z_0 + Z_1 + Z_2 + \cdots \in \{1, 2, \ldots\} \cup \{\infty\} . $$
:::

::: lean def:brp-progeny
:::

$Z_n$'ler tam sayı olduğundan $N < \infty$ ancak ve ancak soy tükenirse geçerlidir, dolayısıyla $\mathbb{P}(N < \infty) = q$'dur. $m < 1$ için ortalama $\mathbb{E}[N] = \sum_n m^n = \frac{1}{1 - m}$'dir.

## Açık vakaları sayan bir yürüyüş

Soya kuşak kuşak bakmak zorunda değiliz. Kurucuyu bir listeye koyun. Her adımda listeden bir birey alın, çocuklarını sayın ve onları listeye ekleyin. $\xi_j$, $j$ adımındaki çocuk sayısı olsun. Her birey bir kez alındığından ve çocuklarına daha önce bakılmadığından $\xi_j$'ler bağımsız ve aynı dağılımlıdır, dağılımları yavru dağılımıdır. $j$ adımdan sonra listenin uzunluğu şudur:
$$ L_j = 1 + \sum_{i=1}^{j} (\xi_i - 1) = 1 + S_j - j , \qquad S_j = \xi_1 + \cdots + \xi_j . $$
Soy, liste boşaldığında biter. O zamana kadar her üye bir kez alınmıştır, dolayısıyla
$$ N = \min \{ j \ge 1 : S_j - j = -1 \} , $$ {#eq:brp-hitting}
ve böyle bir $j$ yoksa $N = \infty$'dur. $S_j - j$ yürüyüşü her adımda en çok 1 iner, dolayısıyla $-1$'in üzerinden atlayamaz (@fig:brp-progeny).

::: figure fig:brp-progeny {fig=p4-brp-progeny width=1.0 panels=2}
(a) 9 üyeli bir soy ağacı; üyeler, listenin onları aldığı sırayla numaralanmıştır. (b) Aynı ailenin $S_j - j$ yürüyüşü. Her adım çocuk sayısı eksi 1'i ekler. Yürüyüş $-1$'e ilk kez $j = 9$'da, yani toplam soyda ulaşır.
:::

::: lemma lem:brp-cycle (Döngü lemması)
$x_1, \ldots, x_n$, $x_i \ge -1$ ve $x_1 + \cdots + x_n = -1$ olan tam sayılar olsun. $0 \le r < n$ olmak üzere $n$ döngüsel kaydırmadan, $(x_{r+1}, \ldots, x_n, x_1, \ldots, x_r)$, yalnız biri, kısmi toplamlarının $-1$'e ilk kez $n$'de ulaşması özelliğine sahiptir.
:::

::: proof
$0 \le i \le n$ için $h_i = x_1 + \cdots + x_i$ ve $h_{n + i} = h_i - 1$ olsun; böylece $h_i$'ler yürüyüşü ikinci bir turla sürdürür. $r$ kadar kaydırmanın kısmi toplamları, $1 \le i \le n$ için $h_{r + i} - h_r$'dir. Bu kaydırma ancak ve ancak $1 \le i < n$ için $h_{r+i} \ge h_r$ ise bu özelliğe sahiptir. $r < r + i < n$ için bu, $h_r$'nin birinci turun sonraki her değerinden büyük olmadığını söyler. $0 \le l < r$ olmak üzere $r + i = n + l$ için $h_l - 1 \ge h_r$ olduğunu, yani $h_r$'nin önceki her değerden küçük olduğunu söyler. İkisi birlikte ancak ve ancak $r$, $h_0, \ldots, h_{n-1}$'in minimumunu aldığı ilk yer ise geçerlidir.
:::

::: lean lem:brp-cycle
:::

::: pitfall pit:brp-cycle-steps (Birden çok inen adımlar)
$x_i \ge -1$ koşulu gereklidir. $(-2, 1)$ sayılarının toplamı $-1$'dir. İki kaydırma da, $(-2, 1)$ ve $(1, -2)$, $-1$'e ilk kez $n = 2$'de ulaşır. İspatta $-2$'lik bir adım $-1$'in üzerinden atlayabilir, dolayısıyla “$n$'den önce hiç $-1$'de değil”, “$n$'den önce hiç $0$'ın altında değil” ile aynı değildir.
:::

::: proposition prop:brp-dwass (Dwass formülü) {lean="none: the proof needs the coding of the tree by a walk, which is not in Lean yet"}
Her yavru dağılımı ve her $n \ge 1$ için
$$ \mathbb{P}(N = n) = \frac1n \, \mathbb{P}(S_n = n - 1) . $$
:::

::: proof
$x_i = \xi_i - 1$ olsun. @eq:brp-hitting gereğince $N = n$ olayı, $(x_1, \ldots, x_n)$'nin kısmi toplamlarının $-1$'e ilk kez $n$'de ulaştığını söyler. $E_r$, $r$ kadar kaydırma için aynı olay olsun. $\xi_i$'ler bağımsız ve aynı dağılımlıdır, dolayısıyla bütün $E_r$'lerin olasılığı $\mathbb{P}(E_0) = \mathbb{P}(N = n)$'dir. Her $E_r$, $S_n - n = -1$ olayının içindedir. @lem:brp-cycle gereğince bu olay üzerinde $E_0, \ldots, E_{n-1}$'den yalnız biri gerçekleşir. Dolayısıyla $\mathbb{P}(S_n = n - 1) = n \, \mathbb{P}(N = n)$'dir.
:::

Formül, rastgele bir zaman hakkındaki bir soruyu $n$ bağımsız değişkenin toplamı hakkındaki bir soruya çevirir. Lotka dağılımı için $\mathbb{P}(N = 1) = 0.498$, $\mathbb{P}(N = 2) = 0.105$ ve $\mathbb{P}(N = 3) = 0.054$ verir. Bir adın toplam en çok 100 taşıyıcısı olma olasılığı $0.868$'dir ve $q = 0.880$'dir.

::: example ex:brp-binary-progeny (Hiç çocuk ya da iki çocuk)
$0 < p < 1$ olmak üzere $p_2 = p$ ve $p_0 = 1 - p$ olsun. $k$ üyenin iki çocuğu varsa soyun toplam $1 + 2k$ üyesi vardır, dolayısıyla $N$ tek sayıdır. $n = 2k + 1$ için $S_n$ toplamı ancak ve ancak $n$ bireyden $k$'sinin iki çocuğu varsa $2k$'dir. Dolayısıyla
$$ \mathbb{P}(N = 2k + 1) = \frac{1}{2k + 1} \binom{2k + 1}{k} p^k (1 - p)^{k + 1} , \qquad k = 0, 1, 2, \ldots $$
$\frac{1}{2k + 1} \binom{2k + 1}{k} = 1, 1, 2, 5, 14, \ldots$ çarpanı, büyük ve küçük çocuğun ayırt edildiği, $k$ çocuk çifti olan soy ağaçlarını sayar: böyle her ağacın olasılığı $p^k (1 - p)^{k+1}$'dir. $p = \frac34$ için ilk dört olasılık $0.2500$, $0.0469$, $0.0176$ ve $0.0082$'dir. $0.3227$ olan toplamları $q = \frac13$'e şimdiden yakındır: tükenen bir soy erken tükenir.
:::

::: corollary cor:brp-borel (Borel dağılımı) {lean="none: the proof rests on the Dwass formula, which is not in Lean yet"}
Ortalaması $m > 0$ olan Poisson yavrular için
$$ \mathbb{P}(N = n) = e^{-mn} \, \frac{(mn)^{n-1}}{n!} , \qquad n = 1, 2, \ldots $$
Bu sayıların toplamı $q$'dur ve $m \le 1$ için 1'dir. $m < 1$ için $N$'nin ortalaması $\frac{1}{1 - m}$'dir.
:::

::: proof
$S_n$'nin dağılımı, ortalaması $mn$ olan Poisson dağılımıdır (@thm:jd-poisson-sum), dolayısıyla $\frac1n \mathbb{P}(S_n = n - 1) = \frac1n e^{-mn} \frac{(mn)^{n-1}}{(n-1)!}$'dir. Öteki iddialar genel olarak toplam soy için geçerlidir.
:::

@fig:brp-borel dağılımı simüle edilmiş ailelerle karşılaştırır. $m = 1$'de kuyruk ağırdır. Stirling formülü (@thm:stirling) büyük $n$ için $\mathbb{P}(N = n) \approx \frac{1}{\sqrt{2\pi}} n^{-3/2}$ verir. Dolayısıyla $N$ hemen hemen kesin olarak sonludur, ama ortalaması sonsuzdur ve $\mathbb{P}(N > 1000) = 0.0252$'dir.

::: figure fig:brp-borel {fig=p4-brp-borel width=1.0 panels=2}
Borel dağılımı. (a) $m = 0.5$ için: $N = 1, \ldots, 8$'in olasılıkları (çubuklar) ve simüle edilmiş 10 000 ailedeki oranlar (noktalar). (b) Logaritmik ölçeklerde $\mathbb{P}(N > n)$ kuyrukları. $m = 0.5$ ve $0.9$ için eğriler aşağı bükülür. $m = 1$ için eğri neredeyse eğimi $-\frac12$ olan bir doğrudur. $m = 1.2$ için $1 - q = 0.314$'te düzleşir.
:::

::: check chk:brp-progeny
1. $p_0 = p_1 = p_2 = \frac13$ için $\mathbb{P}(N = 3)$'ü formülle ve üç üyeli ağaçların bir listesiyle hesaplayın.
2. $(-1, 2, -1, -1, 0)$'ın hangi kaydırması döngü lemmasının özelliğine sahiptir?
3. Formül, $N$'nin sonsuz olabildiği $m > 1$ için de neden geçerlidir?
:::
