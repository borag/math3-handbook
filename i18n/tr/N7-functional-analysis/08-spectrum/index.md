---
title: "Eşlenikler ve sınırlı bir operatörün spektrumu"
source: content/N7-functional-analysis/08-spectrum/index.md
source_hash: "5729d704"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $A$ kare matrisi, ancak ve ancak $A x = 0$ yalnızca $x = 0$ için sağlanıyorsa tersinirdir. Demek ki $z - A$, $A$'nın sonlu sayıdaki özdeğeri dışında bütün $z$ karmaşık sayıları için tersinirdir. Sonsuz boyutlu bir uzay üzerindeki bir $T$ operatörü için $z - T$ birebir olabilir ve yine de sınırlı bir tersi olmayabilir. $z - T$'nin sınırlı bir tersi olmayan $z$ sayılarının kümesi $T$'nin spektrumudur. @fig:sptr-opening içindeki resim onu Bölüm 3'ün dört operatörü için çiziyor.

::: figure fig:sptr-opening {fig=n7-sptr-opening width=0.95}
Bölüm 3'ün dört operatörünün karmaşık düzlemdeki spektrumları; birim çember kılavuz olarak çizilmiştir. $\ell^2$ üzerindeki $S$ sağa kaydırması: kapalı birim disk. $L^2[0, 1]$ üzerindeki $M$ çarpma operatörü: $[0, 1]$ doğru parçası. $V$ Volterra operatörü: $0$ noktası. Telin $K$ operatörü: $n = 1, 2, \ldots$ için $1/(n^2 \pi^2)$ noktaları ve bunların limiti olan $0$.
:::

$S$, $M$ ve $V$ operatörlerinin üçünün de özdeğeri yoktur, ama her birinin boş olmayan bir spektrumu vardır. Karmaşık bir $X \ne \{0\}$ Banach uzayı üzerindeki sınırlı bir operatörün spektrumu boş olmayan kompakt bir kümedir ve en büyük modülü $\lVert T^n \rVert^{1/n}$'nin limitidir. Bir Hilbert uzayında $T^*$ eşleniği daha çok yapı katar. Öz-eşlenik bir operatörün spektrumu gerçektir ve $\langle x, T x \rangle$'in birim küre üzerindeki en küçük değeri ile en büyük değeri arasındadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Hilbert uzayı ve bir Banach uzayı üzerindeki sınırlı bir operatörün eşleniğini kurmak ve onu Bölüm 3'ün operatörleri için hesaplamak;
- bir operatörün spektrumunu bulmak ve onu nokta spektrumuna, sürekli spektruma ve artık spektruma ayırmak;
- spektrumun kompakt olduğunu ve boş olmadığını, rezolvent özdeşliğiyle ve rezolventin çemberler üzerindeki ortalama değerleriyle ispatlamak;
- spektral yarıçapı Gelfand formülüyle hesaplamak ve $T$'nin bir polinomunun spektrumunu bulmak;
- öz-eşlenik ya da normal bir operatörün spektrumunun yerini sayısal değer kümesiyle belirlemek;
- kaydırmayı Hardy uzayı üzerinde $z$ ile çarpma olarak betimlemek ve sınırlı bir holomorf fonksiyonu Blaschke çarpımıyla ayırmak.

## Ön koşullar

A2'den bir matrisin eşleniği (@thm:cip-adjoint-exists), öz-eşlenik ve normal matrisler (@thm:cip-self-adjoint-real, @def:spec-normal) ve matrisler için Gelfand formülü (@thm:man-gelfand) gerekir. N2'den Green teoremi (@thm:green-general), N3'ten Neumann serisi (@prop:cmap-neumann, @cor:cmap-invertible-open) gerekir. N5'ten Liouville teoremi (@thm:cif-liouville) ve Blaschke çarpımları (@thm:ent-blaschke-condition) gerekir. Önceki bölümlerden Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet), Bölüm 3'ün dört operatörü (@sec:bop-examples), Bölüm 4'ün normlayan fonksiyonelleri (@thm:hahn-norming) ve sınırlı ters teoremi (@thm:omap-bounded-inverse) gerekir.

Bu bölümden başlayarak skalerler karmaşıktır. $L^2[0, 1]$ ve $\ell^p$ uzayları artık karmaşık fonksiyonları ve dizileri içerir; $V$, $S$, $M$ ve $K$ onlara aynı formüllerle etki eder. Bölüm 3 ile 5'in sonuçları karmaşık skalerler için aynı ispatlarla geçerlidir. Hahn-Banach teoreminin karmaşık biçimi @thm:hahn-complex teoremidir ve @thm:hahn-norming teoreminin karmaşık biçimi @exr:hahn-complex-real alıştırmasıdır. $\langle x, y \rangle$ iç çarpımı, A2'deki gibi, $y$'de doğrusal ve $x$'te eşlenik doğrusaldır. Bir $X$ Banach uzayı karmaşıktır ve $X \ne \{0\}$'dır; $I$ ise $X$ üzerindeki özdeşlik dönüşümüdür. $z I - T$ yerine $z - T$ yazarız.
