---
title: Göreli entropi
source: content/P8-high-dimensional-probability/05-entropy-method/04-lsi-relative.md
source_hash: "41302061"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mu$ ölçülebilir bir uzay üzerinde bir olasılık ölçüsü ve $Y \ge 0$, $\int Y \, d\mu = 1$ olan bir fonksiyon olsun. O zaman $Y$, başka bir $\nu$ olasılık ölçüsünün yoğunluğudur. Böylece $\operatorname{Ent}(Y)$ iki dağılımı karşılaştırır.

::: definition def:lsi-relative-entropy (Bir entropi olarak göreli entropi)
$\nu$ ve $\mu$ aynı ölçülebilir uzay üzerinde olasılık ölçüleri olsun. $\nu$'nün [[radon-nikodym-derivative|yoğunluğu]] $h = d\nu / d\mu$ varsa
$$ D(\nu \Vert \mu) = \operatorname{Ent}_\mu(h) = \int h \log h \, d\mu = \int \log h \, d\nu , $$ {#eq:lsi-relative}
olur; burada $\operatorname{Ent}_\mu$, $\mu$ olasılığı için entropidir. $\nu$'nün yoğunluğu yoksa $D(\nu \Vert \mu) = \infty$ olur.
:::

Bu, P3'teki [[relative-entropy|göreli entropi]]dir; P3 onu $H(\nu \mid \mu)$ diye yazar (@def:ldev-relative-entropy). Negatif değildir ve yalnızca $\nu = \mu$ için $0$'dır. Simetrik değildir. $\nu$ ve $\mu$ çarpım ise yoğunluğun logaritması bir toplamdır, bu yüzden $D(\nu_1 \otimes \nu_2 \Vert \mu_1 \otimes \mu_2) = D(\nu_1 \Vert \mu_1) + D(\nu_2 \Vert \mu_2)$ olur.

Entropi için dual formül şimdi göreli entropiyi üstel ortalamalara bağlar.

::: theorem thm:lsi-variational (Varyasyonel formül) {lean="none: planned with InformationTheory.klDiv"}
$\mu$ bir olasılık ölçüsü, $f$ de sınırlı ve ölçülebilir olsun. O zaman
$$ \log \int e^f \, d\mu = \sup_\nu \Big( \int f \, d\nu - D(\nu \Vert \mu) \Big) , $$ {#eq:lsi-variational}
olur; burada $\nu$ bütün olasılık ölçülerini dolaşır. Supremuma, yoğunluğu $e^f / \int e^f \, d\mu$ olan $\nu$ dağılımı için ulaşılır.
:::

@exr:lsi-variational bunu @thm:lsi-entropy-dual yardımıyla ispatlar. @fig:lsi-dual, supremumun altındaki ifadeyi iki nokta üzerindeki dağılımlar için gösterir.

::: figure fig:lsi-dual {fig=p8-lsi-dual width=0.75 panels=1}
İki nokta üzerindeki $\nu$ dağılımları; burada $\mu = (\frac12, \frac12)$ ve $f = (2, 0)$. Yatay eksen, birinci noktanın $p$ kütlesidir. Kesikli çizgi: $\int f \, d\nu = 2p$. Düz çizgi: $2p - D(\nu \Vert \mu)$. Nokta, $\log \frac{e^2 + 1}{2} = 1.434$ maksimumudur ve $p = \frac{e^2}{e^2 + 1} = 0.881$ değerindedir (ince çizgi).
:::

Herhangi bir ölçülebilir uzay üzerindeki iki dağılımın [[total-variation-distance|toplam varyasyon uzaklığı]] şudur:
$$ d_{TV}(\nu, \mu) = \sup_A \lvert \nu(A) - \mu(A) \rvert , $$ {#eq:lsi-tv}
burada $A$ ölçülebilir kümeleri dolaşır. Göreli entropi bu uzaklığı denetler.

::: theorem thm:lsi-pinsker (Pinsker eşitsizliği) {lean="none: not found in Mathlib"}
Aynı ölçülebilir uzay üzerindeki $\nu$ ve $\mu$ olasılık ölçüleri için şu geçerlidir:
$$ d_{TV}(\nu, \mu)^2 \le \tfrac12 D(\nu \Vert \mu) . $$ {#eq:lsi-pinsker}
:::

Varyasyonel formülde $f$'nin yerine bir kümenin göstergesinin bir katını koyarsak **Pinsker eşitsizliği** (Pinsker's inequality) elde edilir.

::: proof
$A$ ölçülebilir bir küme, $p = \mu(A)$ ve $s = \nu(A) - p$ olsun. $s < 0$ ise $A$'nın tümleyenini alın. Bu yüzden $s \ge 0$ olsun. $\lambda \ge 0$ için @eq:lsi-variational eşitliğini $f = \lambda \mathbf{1}_A$ ile kullanın. Değerleri uzunluğu $1$ olan bir aralıkta bulunan $\mathbf{1}_A - p$ değişkeni için @lem:lln-hoeffding-lemma gereğince
$$ \lambda \nu(A) - D(\nu \Vert \mu) \le \log \int e^{\lambda \mathbf{1}_A} \, d\mu \le \lambda p + \frac{\lambda^2}{8} . $$
Böylece $D(\nu \Vert \mu) \ge \lambda s - \lambda^2/8$ olur. $\lambda = 4s$ için sağ taraf $2s^2$'dir. $A$ üzerinden supremum alın.
:::

::: example ex:lsi-coins (İki madenî para)
Hilesiz bir madenî para ile $0.6$ olasılıkla tura gelen bir madenî para veriliyor. İkinci dağılımın birinciye göre göreli entropisi $D = \log 2 + 0.6 \log 0.6 + 0.4 \log 0.4 = 0.0201$ olur. Bir atış için Pinsker eşitsizliğinin $\sqrt{D/2}$ sınırı $0.1003$, gerçek uzaklık ise $0.1$'dir. $10$ atış için göreli entropi $10D$'dir. Sınır $0.317$, gerçek uzaklık ise $0.256$'dır. Demek ki $10$ atış gören her test için, iki paradaki “hileli” cevabının olasılıkları arasındaki fark en çok bu uzaklık kadardır.
:::

::: check chk:lsi-relative
1. $\{0, 1\}$ üzerinde $D(\nu \Vert \mu) < \infty$ ve $D(\mu \Vert \nu) = \infty$ olan iki $\nu$ ve $\mu$ dağılımı bulun.
2. @eq:lsi-variational, sabit bir $f$ fonksiyonu için ne söyler?
:::
