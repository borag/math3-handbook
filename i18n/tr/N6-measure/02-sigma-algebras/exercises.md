---
title: Alıştırmalar
source: content/N6-measure/02-sigma-algebras/exercises.md
source_hash: "325b1a3a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:salg-two-sets {level=1}
$X = \{1, 2, 3, 4, 5\}$, $A = \{1, 2, 3\}$ ve $B = \{3, 4\}$ olsun. $\{A, B\}$ ailesinin atomlarını bulun ve $\sigma(\{A, B\})$ içindeki bütün üyeleri listeleyin. $\{1\}$ bir üye midir? $\{1, 2, 5\}$ bir üye midir?
:::

::: exercise exr:salg-which-families {level=1}
$X = \{1, 2, 3, 4\}$ olsun. Her aile için π-sistemi, Dynkin sistemi, küme cebiri olup olmadığını söyleyin.

1. $\{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$.
2. $\{\emptyset, X, \{1\}, \{2, 3, 4\}, \{1, 2\}, \{3, 4\}\}$.
3. $\{\emptyset, X, \{1, 2\}, \{3, 4\}, \{1, 3\}, \{2, 4\}\}$.
4. $\{\emptyset, X, \{1\}, \{2\}, \{1, 2\}, \{3, 4\}, \{2, 3, 4\}, \{1, 3, 4\}\}$.
:::

::: exercise exr:salg-three-sets {level=1}
$\mu$ bir ölçü, $A$, $B$, $C$ ölçülebilir kümeler olsun.

1. $A$, $B$, $C$ ayrık ise ve $\mu(A) = 0.2$, $\mu(B) = 0.3$ ve $\mu(A \cup B \cup C) = 0.9$ ise $\mu(C)$ ve $\mu(A \cup C)$ değerlerini bulun.
2. Bütün değerler sonlu ise $\mu(A \cup B \cup C) = \mu(A) + \mu(B) + \mu(C) - \mu(A \cap B) - \mu(A \cap C) - \mu(B \cap C) + \mu(A \cap B \cap C)$ olduğunu gösterin.
:::

::: exercise exr:salg-generators {level=2}
Her ailenin $\mathcal{B}(\mathbb{R})$ σ-cebirini ürettiğini gösterin:

1. kompakt kümeler;
2. $a < b$ rasyonel olmak üzere $[a, b)$ aralıkları.

Açık disklerin $\mathcal{B}(\mathbb{R}^2)$ σ-cebirini ürettiğini gösterin.
:::

::: exercise exr:salg-finite-or-uncountable {level=2}
$\mathcal{A}$, $X$ üzerinde sonsuz bir σ-cebir olsun.

1. $\mathcal{A}$ içinde boş olmayan ayrık kümelerden oluşan bir $A_1, A_2, \dots$ dizisi olduğunu gösterin. ($\mathcal{A}$ içindeki bir $E$ için $\{F \in \mathcal{A} : F \subseteq E\}$ sonsuz ise $E$'yi boş olmayan iki üyeye ayırın. Bunlardan birinin altında yine sonsuz sayıda üye vardır.)
2. $\mathcal{A}$'nın sayılamaz olduğunu çıkarın. Yani bir σ-cebir ya sonludur ya da sayılamazdır ve hiçbir σ-cebirin tam $\aleph_0$ üyesi yoktur.
:::

::: exercise exr:salg-finitely-additive {level=2}
1. $\mathcal{P}(\mathbb{N})$ üzerinde sonlu $E$ için $\mu(E) = 0$, sonsuz $E$ için $\mu(E) = \infty$ olsun. $\mu$'nün sonlu toplamsal olduğunu ve bir ölçü olmadığını gösterin.
2. $\mathbb{N}$'nin sonlu kümelerinden ve onların tümleyenlerinden oluşan küme cebiri üzerinde sonlu $E$ için $\nu(E) = 0$, sonlu tümleyenli $E$ için $\nu(E) = 1$ olsun. $\nu$'nün sonlu toplamsal olduğunu ama sayılabilir toplamsal olmadığını gösterin.
:::

::: exercise exr:salg-countable-measure {level=2}
$\mathcal{A}$, $\mathbb{R}$'nin sayılabilir ve tümleyeni sayılabilir alt kümelerinden oluşan σ-cebir olsun (@ex:salg-examples). $E$ sayılabilir ise $\mu(E) = 0$, $E^c$ sayılabilir ise $\mu(E) = 1$ olsun. $\mu$'nün bir ölçü olduğunu gösterin. Tam mıdır?
:::

::: exercise exr:salg-dirac-completion {level=2}
$\mathcal{B}(\mathbb{R})$ üzerinde $\mu = \delta_0$ olsun. $\mu$'nün sıfır kümelerini betimleyin, $\mu$'nün tam olmadığını gösterin ve tamlamasının $\mathbb{R}$'nin bütün alt kümeleri üzerinde $\delta_0$ olduğunu gösterin. $\mathbb{R}$'nin Borel kümesi olmayan bir alt kümesi bulunduğunu kullanabilirsiniz.
:::

::: exercise exr:salg-restriction {level=2}
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı ve $E \in \mathcal{A}$ olsun.

1. $\mu_E(A) = \mu(A \cap E)$ ifadesinin $\mathcal{A}$ üzerinde bir ölçü olduğunu gösterin.
2. $\mathcal{A}_E = \{A \cap E : A \in \mathcal{A}\}$ ailesinin $E$ üzerinde bir σ-cebir olduğunu ve $\mathcal{A}$'nın $E$ içinde kalan üyelerinden oluştuğunu gösterin.
3. $\mu$'nün ancak ve ancak $X$, $\mu(X_n) < \infty$ olan artan $X_n \in \mathcal{A}$ kümelerinin birleşimi ise σ-sonlu olduğunu gösterin.
:::

::: exercise exr:salg-compute {level=2 compute=true}
@alg:salg-generate algoritmasının `examples/N6/sigma` paketini ya da kendi programınızı kullanın. $X = \{0, \dots, 9\}$ kümesinin $m$ tane rastgele alt kümesini seçin. Her noktayı her kümeye $\frac12$ olasılıkla koyun.

1. $m = 1, \dots, 6$ için $10\,000$ denemede atomların ortalama sayısını bulun.
2. Atomların beklenen sayısının $2^m \left(1 - (1 - 2^{-m})^{10}\right)$ olduğunu gösterin ve sonuçlarla karşılaştırın.
3. $m = 6$ için ailenin $\sigma$'sı ne sıklıkla bütün kuvvet kümesi olur?
:::

::: exercise exr:salg-lean {level=2 lean=true}
Mathlib'li Lean'de `Measure.dirac a`, bir ölçülebilir uzay üzerindeki $\delta_a$ Dirac ölçüsüdür. Şunları ispatlayın:

1. her `s` kümesi için `a ∈ s` olduğunda `Measure.dirac a s = 1`;
2. `s` ölçülebilir ve `a ∉ s` olduğunda `Measure.dirac a s = 0`;
3. bir `μ` ölçüsü ve artan bir `A : ℕ → Set α` küme dizisi için @thm:salg-continuity teoreminin 1. maddesi, `Filter.Tendsto` hakkında bir önerme olarak.
:::

::: exercise exr:salg-limits-of-sets {level=3}
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı ve $E_1, E_2, \dots \in \mathcal{A}$ olsun. $\limsup E_n = \bigcap_n \bigcup_{k \ge n} E_k$ ve $\liminf E_n = \bigcup_n \bigcap_{k \ge n} E_k$ olsun.

1. $\mu(\liminf E_n) \le \liminf \mu(E_n)$ olduğunu gösterin.
2. $\mu(X) < \infty$ ise $\limsup \mu(E_n) \le \mu(\limsup E_n)$ olduğunu gösterin. $\mu(X) = \infty$ olduğunda bunun sağlanmadığı bir örnek verin.
3. $\sum_n \mu(E_n) < \infty$ ise $\mu(\limsup E_n) = 0$ olduğunu gösterin: hemen her nokta yalnızca sonlu sayıda $E_n$ kümesindedir.
:::

::: exercise exr:salg-completion-sandwich {level=3}
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı ve $(X, \overline{\mathcal{A}}, \bar\mu)$ onun tamlaması olsun. Ancak ve ancak $A \subseteq E \subseteq B$ ve $\mu(B \setminus A) = 0$ olan $A, B \in \mathcal{A}$ kümeleri varsa $E \in \overline{\mathcal{A}}$ olduğunu ve bu durumda $\bar\mu(E) = \mu(A) = \mu(B)$ olduğunu gösterin.
:::

::: exercise exr:salg-monotone-class {level=3}
$X$'in alt kümelerinden oluşan bir $\mathcal{M}$ ailesi, üyelerinin her artan dizisinin birleşimini ve her azalan dizisinin kesişimini içeriyorsa bu aileye monoton sınıf denir. $\mathcal{A}_0$, $X$ üzerinde bir küme cebiri olsun.

1. Küme cebiri olan bir monoton sınıfın σ-cebir olduğunu gösterin.
2. $\mathcal{M}$, $\mathcal{A}_0$'ı içeren en küçük monoton sınıf olsun. @thm:salg-pi-lambda teoreminin ispatındaki iki adımla $\mathcal{M}$'nin bir küme cebiri olduğunu gösterin.
3. $\mathcal{M} = \sigma(\mathcal{A}_0)$ olduğu sonucuna varın. Bu, monoton sınıf teoremidir.
:::

::: exercise exr:salg-four-points {level=3}
$X = \{1, 2, 3, 4\}$ olsun.

1. $\mathcal{P}(X)$ üzerinde $\{1, 2\}$ ve $\{1, 3\}$ kümelerinde aynı değeri alan ama birbirinden farklı iki olasılık ölçüsü bulun. Bu iki küme $\mathcal{P}(X)$'i üretir mi?
2. $\{1, 2\}$, $\{1, 3\}$ ve $\{1\}$ kümelerinde aynı değeri alan iki olasılık ölçüsünün eşit olduğunu gösterin.
3. $\mu$ ve $\nu$, $\mathcal{P}(\mathbb{Q})$ üzerinde sayma ölçüsü ve sayma ölçüsünün iki katı olsun. $a < b$ olmak üzere $(a, b] \cap \mathbb{Q}$ kümelerinden oluşan ve $\mathcal{P}(\mathbb{Q})$'yu üreten π-sisteminde ikisinin aynı değeri aldığını gösterin. @prop:salg-sigma-finite-uniqueness önermesinin hangi varsayımı sağlanmıyor?
:::

::: exercise exr:salg-translation {level=3}
$\mu$, $\mathcal{B}(\mathbb{R})$ üzerinde $\mu((0, 1]) = 1$ olan ve öteleme altında değişmeyen bir ölçü olsun: her Borel kümesi $B$ ve her $x \in \mathbb{R}$ için $\mu(B + x) = \mu(B)$.

1. Her $q \ge 1$ tam sayısı için $\mu((0, \frac1q]) = \frac1q$ olduğunu ve $a < b$ rasyonel iken $\mu((a, b]) = b - a$ olduğunu gösterin.
2. @thm:salg-continuity teoremini kullanarak her $a < b$ için $\mu((a, b]) = b - a$ olduğunu gösterin.
3. Böyle en fazla bir ölçü olduğu sonucuna varın.
:::

::: exercise exr:salg-borel-1898 {level=4 source=borel1898}
Borel, 1898 tarihli derslerinde $[0, 1]$ aralığının hangi kümelerini ölçeceğini söyler. Bunlar aralıklar ve aralıklardan iki işlemle ulaşılan kümelerdir. Birinci işlem, sayılabilir çoklukta ayrık kümenin birleşimidir ve ölçüsü ölçülerinin toplamıdır. İkinci işlem, $F \subseteq E$ olan iki kümenin $E \setminus F$ farkıdır ve ölçüsü ölçülerinin farkıdır. Metni okuyun. @thm:salg-pi-lambda teoremini kullanarak, aralıkları içeren ve bu iki işlem altında kapalı olan, $[0, 1]$'in alt kümelerinden oluşan en küçük ailenin $\mathcal{B}([0, 1])$ olduğunu gösterin. Borel'in ölçüsünün iyi tanımlı olduğunu bilmek için daha neyi göstermesi gerekiyordu?
:::

::: exercise exr:salg-dynkin-1961 {level=4 source=dynkin1961}
Dynkin'in Markov süreçleri hakkındaki kitabı, $X$'i içeren ve $A \subseteq B$ olan $B \setminus A$ öz farkları ve artan dizilerin birleşimleri altında kapalı olan küme sistemlerini kullanır. Bunların tam olarak @def:salg-dynkin tanımındaki Dynkin sistemleri olduğunu gösterin. Sonra π-λ teoremini onun terimleriyle ifade edin ve @thm:salg-pi-lambda teoreminin ispatını bu terimlere uyarlayın.
:::
