---
title: İzdüşüm değerli ölçüler
source: content/N12-spectral-theory/03-bounded-spectral-theorem/03-spbd-pvm.md
source_hash: "83c01c07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir matris için $A = \sum_j \lambda_j P_j$'dir ve $P_j$ izdüşümleri özdeğer kümeleri üzerinden toplanır: $E(\Omega) = \sum_{\lambda_j \in \Omega} P_j$, özdeğerleri $\Omega$ içinde olan özuzayların toplamı üzerine izdüşümdür. Özvektörü olmayan operatörler için de ayakta kalan nesne bu küme fonksiyonudur.

::: definition def:spbd-pvm (İzdüşüm değerli ölçü)
$X$, $\mathbb{R}$ ya da $\mathbb{C}$ olsun. $X$ üzerinde bir **izdüşüm değerli ölçü** (projection-valued measure), $X$'in Borel kümelerinden $\mathcal{H}$ üzerindeki ortogonal izdüşümlere giden, $E(\emptyset) = 0$, $E(X) = I$ olan ve aşağıdaki eşitliği sağlayan bir $E$ dönüşümüdür:
$$ E \Big( \bigcup_{n} \Omega_n \Big) x = \sum_{n} E(\Omega_n) x \qquad \text{şu vektörlerin her biri için: } x \in \mathcal{H} $$ {#eq:spbd-pvm}
Bu eşitlik, $\Omega_1, \Omega_2, \dots$ ayrık olduğunda istenir. Seri $\mathcal{H}$'nin normunda yakınsar. Buna birim operatörün bir ayrışımı da denir. Desteği, $E(U) = 0$ olan $U$ açık kümelerinin birleşiminin tümleyenidir.
:::

Buradan iki kural çıkar. Birincisi, $E(\Omega \cap \Omega') = E(\Omega) E(\Omega')$'dür, dolayısıyla $E$'nin değerleri birbiriyle değişmelidir. Ayrık $\Omega$ ve $\Omega'$ için $P = E(\Omega)$ ile $Q = E(\Omega')$'nün toplamı olan $P + Q$ bir izdüşümdür, dolayısıyla $\lVert P y \rVert^2 + \lVert Q y \rVert^2 = \langle y, (P + Q) y \rangle \le \lVert y \rVert^2$ olur. $y = Q x$ ile bu, $\lVert P Q x \rVert^2 \le 0$ verir, dolayısıyla $PQ = 0$'dır. Genel durumda $\Omega$ ve $\Omega'$'yü, $\Omega \cap \Omega'$ ile sırasıyla $\Omega \setminus \Omega'$ ve $\Omega' \setminus \Omega$'nın ayrık birleşimleri olarak yazın ve çarpımı açın. İkincisi, her $x$ için
$$ \mu^E_x(\Omega) = \langle x, E(\Omega) x \rangle = \lVert E(\Omega) x \rVert^2 $$
toplam kütlesi $\lVert x \rVert^2$ olan ve @eq:spbd-pvm gereğince sayılabilir toplamsal olan sonlu pozitif bir ölçüdür; $\mu^E_{x, y}(\Omega) = \langle x, E(\Omega) y \rangle$ ise karmaşık bir ölçüdür.

::: proposition prop:spbd-pvm-integral (İzdüşüm değerli bir ölçüye göre integral)
$E$ izdüşüm değerli bir ölçü, $f$ sınırlı bir Borel fonksiyonu olsun. Şu koşulu sağlayan tek bir $\int f \, dE \in B(\mathcal{H})$ operatörü vardır:
$$ \Big\langle x, \Big( \int f \, dE \Big) y \Big\rangle = \int f \, d\mu^E_{x, y} \qquad \text{şunların hepsi için: } x, y . $$
Basit bir $f = \sum_j c_j \chi_{\Omega_j}$ fonksiyonu için bu, $\sum_j c_j E(\Omega_j)$'dir. $f \mapsto \int f \, dE$ dönüşümü doğrusal ve çarpımsaldır, $\int \overline{f} \, dE = (\int f \, dE)^*$'dır ve şunlar geçerlidir:
$$ \Big\lVert \Big( \int f \, dE \Big) x \Big\rVert^2 = \int |f|^2 \, d\mu^E_x , \qquad \Big\lVert \int f \, dE \Big\rVert \le \sup |f| . $$ {#eq:spbd-pvm-norm}
:::

İspat, @exr:spbd-pvm-integral alıştırmasıdır: her şeyi basit fonksiyonlar için yukarıdaki iki kuralla kontrol edin ve düzgün limitlere geçin.

$E$'nin $L$ desteği sınırlıysa kompakttır ve $E(X \setminus L) = 0$ olur, çünkü $X \setminus L$, $E(U) = 0$ olan $U$ açık kümelerinin sayılabilir bir birleşimidir. $X$ üzerinde sürekli olan, $\lambda$ ya da $z$ gibi bir $f$ için $\int f \, dE$ integrali o zaman $\int f \chi_L \, dE$ demektir. @eq:spbd-pvm-norm gereğince, $E$'yi taşıyan her kompakt kümeden aynı operatör gelir.

::: example ex:spbd-pvm-multiplication
$L^2[0, 1]$ üzerinde $E(\Omega)$, $\chi_\Omega$ ile çarpma olsun. Her $E(\Omega)$ ortogonal bir izdüşümdür ve $L^2$ içinde baskın yakınsaklık gereğince @eq:spbd-pvm geçerlidir. $f \in L^2[0, 1]$ için $\mu^E_f(\Omega) = \int_\Omega |f|^2 \, dx$'tir ve sınırlı bir $g$ Borel fonksiyonu için $\int g \, dE = M_g$'dir, çünkü iki tarafın $\int g \, \overline{u} v \, dx$ formu aynıdır. Özel olarak $\int \lambda \, dE(\lambda) = M_x$'tir. $E$'nin desteği $[0, 1]$'dir, ama her $\lambda$ için $E(\{\lambda\}) = 0$'dır.
:::

$\lambda \mapsto \langle x, E((-\infty, \lambda]) x \rangle$ fonksiyonu $\mu^E_x$'in dağılım fonksiyonudur. Bir matris için, özdeğerlerde $\lVert P_j x \rVert^2$ sıçramaları olan bir merdivendir; $f = 1$ ile @ex:spbd-pvm-multiplication için ise $[0, 1]$ üzerindeki $\lambda$ rampasıdır (@fig:spbd-pvm).

::: figure fig:spbd-pvm {fig=n12-spbd-pvm width=0.95}
$\lambda \mapsto \langle x, E((-\infty, \lambda]) x \rangle$ dağılım fonksiyonları. (a) $\operatorname{diag}(0.2, 0.5, 0.5, 0.9)$ ve $x = \frac12 (1, 1, 1, 1)$ için: sıçramaları $\frac14, \frac12, \frac14$ olan bir merdiven. (b) $L^2[0, 1]$ üzerindeki $M_x$ ve $1$ fonksiyonu için: sıçraması olmayan $\lambda$ rampası.
:::

::: pitfall
@eq:spbd-pvm serisi her $x$ için yakınsar, operatör normunda değil. @ex:spbd-pvm-multiplication örneğinde $[0, 1]$, $\{0\}$ ile $(2^{-n}, 2^{1-n}]$ aralıklarının ayrık birleşimidir, ama kısmi toplamlar $I$'dan $E([0, 2^{-N}])$ kadar farklıdır ve bunun normu her $N$ için $1$'dir.
:::

::: check chk:spbd-pvm
1. $E(\mathbb{R} \setminus \Omega) = I - E(\Omega)$ olduğunu ve $\Omega \subseteq \Omega'$ olduğunda, kuadratik formlar anlamında, $E(\Omega) \le E(\Omega')$ olduğunu gösterin.
2. $A = \operatorname{diag}(0, 1, 1)$ ve $x = (1, 1, 1)$ için, bütün $\lambda$ değerleri için $\langle x, E((-\infty, \lambda]) x \rangle$'i bulun.
:::
