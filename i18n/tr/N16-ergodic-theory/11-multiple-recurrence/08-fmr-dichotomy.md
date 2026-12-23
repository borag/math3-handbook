---
title: İkisinden biri her zaman olur
source: content/N16-ergodic-theory/11-multiple-recurrence/08-fmr-dichotomy.md
source_hash: "161d455f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir SZ σ-cebirinden zayıf karıştırıcı bir genişlemeyle ya da kompakt bir genişlemeyle yukarı tırmanabiliriz. Geriye bu iki yoldan birinin her zaman açık olduğunu göstermek kalıyor.

::: theorem thm:fmr-dichotomy (Zayıf karıştırıcı, ya da arada kompakt bir genişleme)
$(X, \mathcal{B}, \mu, T)$ standart, tersinir ve ergodik olsun ve $\mathcal{Y}$ değişmez bir σ-cebir olsun. $X$, $\mathcal{Y}$'nin zayıf karıştırıcı bir genişlemesi değilse, $\mathcal{Y} \subseteq \mathcal{Z}$ ve $\mathcal{Y} \ne \mathcal{Z}$ olan, $\mathcal{Y}$'nin kompakt bir genişlemesi olan değişmez bir $\mathcal{Z} \subseteq \mathcal{B}$ σ-cebiri vardır.
:::

::: proof
*Yeni bir fonksiyon.* $\lambda = \mu \times_{\mathcal{Y}} \mu$ olsun. $T \times T$, $\lambda$ için ergodik olmadığından, $0 < \lambda(W) < 1$ olan ve $T \times T$ altında değişmez olan bir $W$ kümesi vardır. $H = 1_W$ fonksiyonu değişmezdir ve sabit değildir. @lem:edc-kernel-detects gereğince sınırlı bir $g$ ve $T \times T$ altında değişmez, sınırlı bir $H'$ vardır ve bunlar için
$$ F = H' * g = H * g - \mathbb{E}[H * g \mid \mathcal{Y}] \ne 0 . $$
Demek ki $F$ sınırlıdır ve $\mathbb{E}[F \mid \mathcal{Y}] = 0$'dır. Böylece $F$, $\mathcal{Y}$-ölçülebilir değildir: öyle olsaydı $F = \mathbb{E}[F \mid \mathcal{Y}] = 0$ olurdu. $H'$ ve $g$ için @lem:edc-kernel-compact içindeki madde 2 gereğince $F$ fonksiyonu $\mathcal{Y}$ üzerinde koşullu hemen hemen periyodiktir. Bu madde $T$'nin ergodik olduğunu kullanır.

*Bir σ-cebir.* $\mathcal{A}$, $\mathcal{Y}$ üzerinde koşullu hemen hemen periyodik olan bütün fonksiyonların kümesi, $V$ de onun $L^2(\mu)$'deki kapanışı olsun. Şöyle tanımlayalım:
$$ \mathcal{Z} = \{ A \in \mathcal{B} : 1_A \in V \} . $$ {#eq:fmr-new-algebra}
$u, v \in V$ sınırlı olsun. $u_i, v_j \in \mathcal{A}$ olmak üzere $L^2(\mu)$'de $u_i \to u$ ve $v_j \to v$ seçelim. @lem:fmr-ap-algebra gereğince $u_i v_j \in \mathcal{A}$'dır. Sabit tutulan $j$ için $v_j$ fonksiyonu sınırlıdır, dolayısıyla $u_i v_j \to u v_j$ ve $u v_j \in V$'dir. $u$ fonksiyonu sınırlıdır, dolayısıyla $u v_j \to uv$ ve $uv \in V$'dir. Demek ki $\mathcal{Z}$, herhangi iki kümesinin kesişimini içerir. $1 \in \mathcal{A}$ olduğundan $X$'i ve tümleyenleri içerir. $\mathcal{Z}$'nin kümelerinin artan bir birleşimi $L^2(\mu)$'de bir limittir, dolayısıyla $\mathcal{Z}$'dedir. Böylece $\mathcal{Z}$ bir σ-cebirdir. $\mathcal{Y}$'yi içerir, çünkü sınırlı $\mathcal{Y}$-ölçülebilir fonksiyonlar $\mathcal{A}$'dadır.

*Fonksiyonları.* Her $f \in \mathcal{A}$'nın, sıfır ölçülü bir küme farkıyla $\mathcal{Z}$-ölçülebilir olduğunu gösteriyoruz. $\overline{f} \in \mathcal{A}$ olduğundan $f$'nin, $\lvert f \rvert \le c$ olmak üzere, gerçek olduğunu varsayabiliriz. $f$'nin polinomları $\mathcal{A}$'dadır. Weierstrass teoremi (@thm:sw-weierstrass) gereğince, $[-c, c]$ üzerindeki her sürekli $\varphi$ için $\varphi(f) \in V$'dir. Her gerçek $s$ için $1_{\{f > s\}}$ fonksiyonu, $0 \le \varphi_i \le 1$ olan böyle $\varphi_i(f)$ fonksiyonlarının bir limitidir. Demek ki $V$'dedir ve $\{ f > s \} \in \mathcal{Z}$'dir.

*Sonuç.* $U$ operatörü ve tersi, $\mathcal{A}$'yı $\mathcal{A}$'ya gönderen izometrilerdir, dolayısıyla $V$'yi $V$'ye gönderirler. Böylece $A \in \mathcal{Z}$ için $T^{-1}A$ ve $TA$, $\mathcal{Z}$'dedir ve $\mathcal{Z}$ değişmezdir. $\mathcal{Z}$'nin basit fonksiyonları $V$'dedir, dolayısıyla $L^2(X, \mathcal{Z}, \mu) \subseteq V$'dir. $\mathcal{A}$ kümesi $L^2(X, \mathcal{Z}, \mu)$'de yatar ve $V$'de yoğundur. Demek ki $\mathcal{Z}$, $\mathcal{Y}$'nin kompakt bir genişlemesidir. $F$ fonksiyonu $\mathcal{Z}$'ye göre ölçülebilir, $\mathcal{Y}$'ye göre ise ölçülebilir değildir, dolayısıyla $\mathcal{Z} \ne \mathcal{Y}$'dir.
:::

Aşikâr $\mathcal{Y}$ için bu, zayıf karıştırıcı olmayan bir sistemin aşikâr olmayan bir Kronecker çarpanı olduğunu söyler (@thm:kpm-kronecker).

## Furstenberg teoremi

::: theorem thm:fmr-multiple-recurrence (Furstenberg'in çoklu tekrarlama teoremi)
$(X, \mathcal{B}, \mu, T)$ bir sistem olsun, yani ölçüyü koruyan ölçülebilir bir dönüşümü olan bir olasılık uzayı olsun. $\mu(A) > 0$ olan bir $A \in \mathcal{B}$ alalım ve $k \ge 1$ olsun. O zaman
$$ \liminf_{N \to \infty} \frac1N \sum_{n=0}^{N-1} \mu\big( A \cap T^{-n}A \cap T^{-2n}A \cap \dots \cap T^{-(k-1)n}A \big) > 0 . $$ {#eq:fmr-furstenberg}
Özel olarak bu ölçünün pozitif olduğu bir $n \ge 1$ vardır.
:::

::: proof
@prop:fmr-ergodic-reduction gereğince sistemin standart, tersinir ve ergodik olduğunu varsayabiliriz. $\mathfrak{S}$, bütün SZ σ-cebirlerinin (@def:fmr-sz) kapsamayla sıralanmış kümesi olsun. Ölçüsü $0$ ya da $1$ olan kümelerin σ-cebiri $\mathfrak{S}$'dedir. @lem:fmr-chain gereğince $\mathfrak{S}$'deki boş olmayan her zincirin $\mathfrak{S}$'de bir üst sınırı vardır. Zorn lemması (@thm:fld-zorn) gereğince $\mathfrak{S}$'nin maksimal bir $\mathcal{Y}$ elemanı vardır.

$X$'in, $\mathcal{Y}$'nin zayıf karıştırıcı bir genişlemesi olmadığını varsayalım. @thm:fmr-dichotomy gereğince $\mathcal{Y}$'nin, $\mathcal{Y}$'den büyük olan kompakt bir $\mathcal{Z}$ genişlemesi vardır. @thm:fmr-compact-extension gereğince bu genişleme SZ'dir. Ama $\mathcal{Y}$ maksimaldir ve bu bir çelişkidir. Demek ki $X$, $\mathcal{Y}$'nin zayıf karıştırıcı bir genişlemesidir. @thm:fmr-weak-mixing-extension gereğince $\mathcal{B}$ SZ'dir ve bu, iddianın kendisidir.
:::

@fig:fmr-proof içindeki her adımın bu ciltte ya da bundan önceki bir ciltte bir ispatı vardır.

::: figure fig:fmr-proof {fig=n16-fmr-proof width=0.95}
@thm:fmr-multiple-recurrence ve @thm:fmr-szemeredi teoremlerinin ispatı. Numaralı kutular, @sec:fmr-extremes kısmındaki planın adımlarıdır. Gri satırlar bu cildin kullanılan bölümlerini belirtir.
:::

## Szemerédi teoremi

::: theorem thm:fmr-szemeredi (Szemerédi teoremi)
$d^*(E) > 0$ olan bir $E \subseteq \mathbb{Z}$ alalım ve $k \ge 1$ olsun. Öyle bir $n \ge 1$ vardır ki $a, a + n, \dots, a + (k-1)n \in E$ olan bütün $a$'ların kümesinin üst Banach yoğunluğu pozitiftir. Özel olarak $E$ her uzunlukta aritmetik dizi içerir.
:::

::: proof
@thm:fmr-correspondence içindeki sistemi ve $A$ kümesini alalım. O zaman $\mu(A) = d^*(E) > 0$'dır. @thm:fmr-multiple-recurrence gereğince $\mu(A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A) > 0$ olan bir $n \ge 1$ vardır. İddiadaki küme $E \cap (E - n) \cap \dots \cap (E - (k-1)n)$'dir. @eq:fmr-correspondence gereğince bunun üst Banach yoğunluğu en az bu ölçü kadardır.
:::

Buna **Szemerédi teoremi** (Szemerédi's theorem) denir. Varsayım özel olarak $\overline{d}(E) > 0$ ise sağlanır. Demek ki Erdős ve Turán'ın sanısı doğrudur.

::: corollary cor:fmr-finite (Sonlu biçim)
$k \ge 1$ ve $\delta > 0$ olsun. Öyle bir $N_0$ vardır ki bütün $N \ge N_0$ için $\{1, \dots, N\}$'nin en az $\delta N$ elemanlı her alt kümesi $k$ terimli bir aritmetik dizi içerir. Başka bir deyişle
$$ \frac{r_k(N)}{N} \to 0 \qquad (N \to \infty) . $$ {#eq:fmr-finite}
:::

::: proof
$k \le 2$ için $\delta N \ge 2$ olması yeterlidir. $k \ge 3$ olsun ve iddianın bir $\delta$ için yanlış olduğunu varsayalım. O zaman öyle $N_1 < N_2 < \cdots$ sayıları ve öyle $A_i \subseteq \{1, \dots, N_i\}$ kümeleri vardır ki $A_i$, $k$ terimli bir aritmetik dizi içermez ve $\lvert A_i \rvert \ge \delta N_i$'dir. Bu kümeleri uzun boşluklarla art arda koyarız. $M_1 = 0$ ve $M_{i+1} = 2(M_i + N_i) + N_{i+1}$ olsun. $E$, $E_i = M_i + A_i \subseteq (M_i, M_i + N_i]$ bloklarının birleşimi olsun. O zaman $d^*(E) \ge \delta$'dır. @thm:fmr-szemeredi gereğince $E$, $k$ terimli bir aritmetik dizi içerir.

$a < b < c$ bu dizinin art arda gelen üç terimi olsun ve $c$, $E_{i+1}$ bloğunda olsun. $b$'nin daha önceki bir blokta olduğunu varsayalım. O zaman $c = 2b - a < 2b \le 2(M_i + N_i) < M_{i+1}$ olur, bu da çelişkidir. Demek ki $b \in E_{i+1}$ ve $c - b < N_{i+1}$'dir. $a$'nın daha önceki bir blokta olduğunu varsayalım. O zaman $b - a > M_{i+1} - (M_i + N_i) \ge N_{i+1}$'dir. Bu, $b - a = c - b$ ile çelişir. Demek ki $a$, $b$ ve $c$ aynı bloktadır. $c \in E_1$ ise $a$ ve $b$ de $E_1$'dedir, çünkü ilk blok en alttakidir.

Böylece bütün terimler aynı $E_i$ bloğundadır ve $A_i$, $k$ terimli bir aritmetik dizi içerir. Bu bir çelişkidir.
:::

Demek ki @fig:fmr-opening içindeki $r_3(N)/N$ oranları $0$'a yakınsar ve aynısı her $k$ için doğrudur. Ne kadar hızlı? İspat buna yanıt vermez. @thm:fmr-correspondence içinde bir limit alır ve Zorn lemmasını kullanır.

::: check chk:fmr-dichotomy
1. @thm:fmr-dichotomy ispatı $T$'nin ergodik olduğunu nerede kullanır?
2. @thm:fmr-multiple-recurrence ispatının hangi adımları uzayın standart olduğunu kullanır?
3. @cor:fmr-finite ispatında $k = 3$ alın ve bloklar arasında uzunluğu $1$ olan boşluklar bırakın. Hiçbir blok aritmetik dizi içermediği hâlde $E$'nin bir aritmetik dizi içerebileceğini, tek elemanlı bloklarla bir örnekle gösterin.
:::
