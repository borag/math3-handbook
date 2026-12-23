---
title: "Ergodik sistemler"
source: content/N16-ergodic-theory/01-measure-preserving/08-mps-ergodic.md
source_hash: "d2c4da98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\frac13$ kadar dönme, $E = [0, \frac16) \cup [\frac13, \frac12) \cup [\frac23, \frac56)$ kümesini kendi üzerine taşır (@fig:mps-ergodic). Demek ki $E$'nin bir noktası sonsuza kadar $E$'de kalır ve $E$'nin tümleyeni de aynı şeyi yapar. Sistem iki küçük sistemden oluşur. Bu kısım, bu biçimde ayrılamayan sistemleri inceler.

$T^{-1}A = A$ ise $A \in \mathcal{B}$ kümesine [[invariant-set|değişmez]] denir: bir nokta, ancak ve ancak görüntüsü $A$'daysa $A$'dadır.

::: definition def:mps-ergodic (Ergodik sistem)
Bir $(X, \mathcal{B}, \mu, T)$ sistemi, her değişmez $A \in \mathcal{B}$ kümesi için $\mu(A) = 0$ ya da $\mu(A) = 1$ ise bir **ergodik sistem**dir (ergodic system). $T$'nin ya da $\mu$'nün ergodik olduğunu da söyleriz.
:::

::: theorem thm:mps-ergodic-forms (Ergodikliğin beş biçimi)
Tersinir olsun ya da olmasın, standart olsun ya da olmasın, her sistem için aşağıdakiler denktir.

1. Sistem ergodiktir.
2. $\mu(A \mathbin{\triangle} T^{-1}A) = 0$ ise $\mu(A)$, $0$ ya da $1$'dir.
3. $\mu(A) > 0$ ise $\mu \big( \bigcup_{n \ge 1} T^{-n}A \big) = 1$'dir: hemen hemen her yörünge $A$'ya bir $n \ge 1$ anında uğrar.
4. $f : X \to \mathbb{C}$ ölçülebilirse ve hemen her yerde $f \circ T = f$ ise $f$ hemen her yerde sabittir.
5. $\mu(A) > 0$ ve $\mu(B) > 0$ ise bir $n \ge 1$ için $\mu(T^{-n}A \cap B) > 0$'dır.
:::

::: proof
*1'den 2'ye.* $T^{-j}A \mathbin{\triangle} T^{-j-1}A = T^{-j}(A \mathbin{\triangle} T^{-1}A)$ kümeleri sıfır ölçülüdür, dolayısıyla her $n$ için $A \mathbin{\triangle} T^{-n}A$ sıfır ölçülü bir kümedir. Bu yüzden, $A$'ya sonsuz kez uğrayan noktaların $A^* = \bigcap_{N} \bigcup_{n \ge N} T^{-n}A$ kümesi $A$'dan sıfır ölçülü bir küme kadar farklıdır. Ama $T^{-1}A^* = A^*$'dır, dolayısıyla $\mu(A) = \mu(A^*)$, $0$ ya da $1$'dir.

*2'den 3'e.* $B = \bigcup_{n \ge 1} T^{-n}A$ olsun. O zaman $T^{-1}B \subseteq B$ ve $\mu(T^{-1}B) = \mu(B)$'dir, dolayısıyla $\mu(B \mathbin{\triangle} T^{-1}B) = 0$'dır. $\mu(B) \ge \mu(T^{-1}A) > 0$ olduğundan $\mu(B) = 1$ elde ederiz.

*3'ten 5'e.* 3 gereğince $n \ge 1$ olan $T^{-n}A \cap B$ kümeleri $B$'yi sıfır ölçülü bir küme farkıyla örter, dolayısıyla bunlardan birinin ölçüsü pozitiftir.

*5'ten 1'e.* $A$ değişmezse bütün $T^{-n}A \cap (X \setminus A)$ kümeleri boştur. 5 gereğince $\mu(A) = 0$ ya da $\mu(X \setminus A) = 0$'dır.

*2'den 4'e.* Gerçek ve sanal kısmı alın; yani $f$ gerçek olsun. $q \in \mathbb{Q}$ için $\{ f > q \}$ kümesi ile ters görüntüsü $\{ f \circ T > q \}$ sıfır ölçülü bir küme kadar farklıdır, dolayısıyla $\mu \{ f > q \}$, $0$ ya da $1$'dir. Bir $q$ için $1$, başka bir $q$ için $0$'dır. $c$, değeri $1$ yapan $q$'ların supremumu olsun. O zaman hemen her yerde $f = c$'dir.

*4'ten 2'ye.* 4'ü $f = 1_A$'ya uygulayın.
:::

4\. biçim gereğince bir sistem, ancak ve ancak $U_T f = f$ denkleminin $L^2$'de yalnızca sabit çözümleri varsa ergodiktir: son adımda $1_A$ fonksiyonu $L^2$'dedir. Fourier serileri bunu test edebilir.

::: theorem thm:mps-rotation (Dönmeler)
Çemberin Lebesgue ölçüsüyle $R_\alpha$ dönmesi, ancak ve ancak $\alpha$ irrasyonelse ergodiktir.
:::

::: proof
$f \in L^2$'nin Fourier serisi $\sum_n c_n e_n$ olsun. $U_T f$'nin serisi $\sum_n c_n e^{2 \pi i n \alpha} e_n$'dir. Demek ki $U_T f = f$, her $n$ için $c_n (e^{2 \pi i n \alpha} - 1) = 0$ olduğunu söyler. $\alpha$ irrasyonelse parantez $n \ne 0$ için $0$ değildir, dolayısıyla $f = c_0$'dır. $\alpha = \frac pq$ ise $e_q$ değişmezdir ve sabit değildir.
:::

::: figure fig:mps-ergodic {fig=n16-mps-ergodic width=0.95}
$A = [0, \frac16)$ kümesi ve $R_\alpha^{-n}A$ ters görüntüleri; $0$'dan $11$'e kadar her $n$ için bir satır. Solda, $\alpha = \frac13$: satırlar tekrarlanır ve birleşimleri, ölçüsü $\frac12$ olan $E$'dir. Sağda, $\alpha = \sqrt2 - 1$: bu $12$ satır çemberi örter.
:::

::: proposition prop:mps-doubling (İkiye katlama dönüşümü)
İkiye katlama dönüşümü Lebesgue ölçüsüyle ergodiktir.
:::

::: proof
$f \in L^2$, $f \circ T = f$ olsun ve katsayıları $c_n$ olsun. $f \circ T$'nin serisi $\sum_n c_n e_{2n}$'dir. $e_{2n}$'nin katsayılarını karşılaştırırız ve $c_{2n} = c_n$ elde ederiz. Demek ki $n \ne 0$ için $c_n = c_{2n} = c_{4n} = \cdots$'dir. @thm:hilb-parseval gereğince katsayılar $0$'a yakınsar, dolayısıyla $n \ne 0$ için $c_n = 0$'dır.
:::

::: proposition prop:mps-bernoulli-ergodic (Bernoulli kaydırmaları)
Tek yönlü ya da iki yönlü her Bernoulli kaydırması ergodiktir.
:::

::: proof
$\sigma^{-1}A = A$ olsun. Tek yönlü kaydırmada $A = \sigma^{-n}A$, her $n$ için yalnızca $x_n, x_{n+1}, \dots$'e bağlıdır. Demek ki $A$ bağımsız değişkenlerin bir kuyruk olayıdır ve @thm:indep-kolmogorov-01 gereğince $\mu(A)$, $0$ ya da $1$'dir.

İki yönlü kaydırmada $\varepsilon > 0$ olsun. @lem:indep-approximation gereğince, sonlu sayıda $x_{-N}, \dots, x_N$ koordinatına bağlı olan ve $\mu(A \mathbin{\triangle} C) < \varepsilon$ olan bir $C$ kümesi vardır. $n = 2N + 1$ olsun. $C$ ve $\sigma^{-n}C$ kümeleri ayrık koordinat bloklarına bağlıdır, dolayısıyla $\mu(C \cap \sigma^{-n}C) = \mu(C)^2$'dir. Şimdi $A = A \cap \sigma^{-n}A$, $C \cap \sigma^{-n}C$'den ölçüsü $2 \varepsilon$'dan küçük bir küme kadar farklıdır ve $\lvert \mu(A)^2 - \mu(C)^2 \rvert < 2 \varepsilon$'dur. Demek ki her $\varepsilon > 0$ için $\lvert \mu(A) - \mu(A)^2 \rvert < 4 \varepsilon$'dur ve $\mu(A) = \mu(A)^2$'dir.
:::

::: pitfall pit:mps-product (Ergodik sistemlerin çarpımları)
İki ergodik sistemin çarpımı ergodik olmayabilir. $\alpha$ irrasyonel olsun. $\mathbb{T}^2$ üzerinde $R_\alpha \times R_\alpha$ dönüşümü $x - y$ farkını korur, dolayısıyla $e^{2 \pi i (x - y)}$ fonksiyonu değişmezdir ve sabit değildir. Bölüm 4, her ergodik sistemle çarpımı ergodik olan sistemleri inceler.
:::

Bu dört sistem kitabın bütün kesimlerinde geri gelir.

| Sistem | Ölçü | Tersinir | Ergodik |
| --- | --- | --- | --- |
| irrasyonel bir $\alpha$ kadar dönme | $\mathbb{T}$ üzerinde $m$ | evet | evet, @thm:mps-rotation |
| ikiye katlama dönüşümü | $[0, 1)$ üzerinde $m$ | hayır | evet, @prop:mps-doubling |
| Bernoulli kaydırması, bütün $j$'ler için $p_j < 1$ | $\mu_p$ | iki yönlü: evet; tek yönlü: hayır | evet, @prop:mps-bernoulli-ergodic |
| kedi dönüşümü | $\mathbb{T}^2$ üzerinde $m$ | evet | evet, ispatı Bölüm 4'te |

::: check chk:mps-ergodic
1. Her noktanın ölçüsü $\frac1n$ olmak üzere $\{1, \dots, n\}$'nin hangi dönüşümleri ergodiktir?
2. Çadır dönüşümü ergodik midir? Değişmez bir fonksiyonu $\sum_{n \ge 0} a_n \cos(\pi n x)$ serisi olarak yazın.
3. Bir Markov kaydırmasının matrisi $P = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ ve $\pi = (\frac12, \frac12)$'dir. Ölçüsü $\frac12$ olan bir değişmez küme bulun.
:::
