---
title: "Bağlantı: yoğunluklar ve koşullu beklenen değerler"
source: content/N6-measure/09-radon-nikodym/08-radn-link-p1.md
source_hash: "17d2b3da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, yoğunluğu bir Riemann integraliyle tanımladı ve genel koşullu beklenen değer için yalnızca teklik kısmını ispatladı. Bu kısım, ikisinin de birer ölçü türevi olduğunu gösterir ve P1'in açık bıraktığı varlık kısmını ispatlar. Burada $X$, bir ölçü uzayının kümesi değil, $(\Omega, \mathcal{F}, \mathbb{P})$ olasılık uzayı üzerinde bir rastgele değişkendir.

## Olasılıkta türevler {#sec:radn-probability link=P1}

### Yoğunluk bir türevdir

$X$, $(\Omega, \mathcal{F}, \mathbb{P})$ üzerinde $\mu_X(B) = \mathbb{P}(X \in B)$ dağılımına sahip bir rastgele değişken olsun (@def:distribution). $f$, @def:density anlamında $X$'in bir yoğunluğuysa, @thm:lint-riemann ve @thm:lint-improper gereğince $\mu_X$ ve $f \cdot m$, her $(-\infty, x]$ yarı doğrusunda aynı değeri alan sonlu ölçülerdir. @cor:salg-line gereğince bu ölçüler eşittir. Böylece şunu buluruz:
$$ f = \frac{d\mu_X}{dm} . $$
Bu, genel tanımı akla getirir: $X$'in ancak ve ancak $\mu_X \ll m$ ise bir yoğunluğu vardır ve bu durumda yoğunluk, $\frac{d\mu_X}{dm}$ türevinin herhangi bir sürümüdür. @thm:radn-radon-nikodym gereğince bu türev vardır. @prop:lint-translation ve @prop:radn-chain-rule gereğince $h \ge 0$ olan her Borel fonksiyonu için $\mathbb{E}[h(X)] = \int h \, d\mu_X = \int h f \, dm$ olur.

::: example ex:radn-square-uniform (Düzgün bir sayının karesi)
$U$, $[0, 1]$ üzerinde düzgün olsun ve $X = U^2$ alalım. $0 \le t \le 1$ için $F_X(t) = \mathbb{P}(U \le \sqrt t) = \sqrt t = \int_0^t \frac{ds}{2 \sqrt s}$ olur. Yani $(0, 1]$ üzerinde $\frac{d\mu_X}{dm}(t) = \frac{1}{2 \sqrt t}$, başka yerde $0$ olur. Bu yoğunluk $0$ yakınında sınırsızdır. Yine de integrallenebilirdir ve @fig:radn-density onu $\mu_X(I) / m(I)$ oranlarının limiti olarak gösterir.
:::

::: figure fig:radn-density {fig=n6-radn-density width=0.95}
$U$, $[0, 1]$ üzerinde düzgün olmak üzere $X = U^2$ rastgele değişkeninin dağılımı. Solda: $F_X(t) = \sqrt t$ dağılım fonksiyonu. Sağda: $\frac{1}{2 \sqrt t}$ yoğunluğu ve uzunluğu $2^{-4}$ olan dyadik aralıklardaki $\mu_X(I) / m(I)$ oranları, basamaklar olarak. İlk basamağın yüksekliği $4$'tür ve yoğunluk $0$ yakınında sınırsızdır.
:::

Bir dağılımın yoğunluğu olmak zorunda değildir. Kesikli bir dağılım sayılabilir bir küme üzerinde taşınır ve Cantor ölçüsü, nokta kütlesi ve yoğunluğu olmayan bir dağılımdır. @prop:radn-line-decomposition gereğince her dağılım; mutlak sürekli, tekil sürekli ve atomik bir kısmın toplamıdır.

### Bir rastgele değişkene göre koşullu beklenen değer

Şimdi @thm:conditional-expectation-exists teoreminin varlık kısmını ispatlayalım. $X$ bir rastgele değişken ve $Y$ integrallenebilir olsun. $B \subseteq \mathbb{R}$ Borel kümeleri için şunu yazalım:
$$ \nu(B) = \mathbb{E}[Y \, \mathbf{1}_{\{X \in B\}}] . $$
$\lambda(E) = \mathbb{E}[Y \mathbf{1}_E]$ dönüşümü, $\mathcal{F}$ üzerinde $Y \cdot \mathbb{P}$ işaretli ölçüsüdür (@ex:radn-signed-kinds) ve $\nu(B) = \lambda(\{X \in B\})$ olur. $X$ altındaki ters görüntüler ayrık birleşimleri korur, bu yüzden $\nu$, $\mathcal{B}(\mathbb{R})$ üzerinde bir işaretli ölçüdür. $\mu_X(B) = 0$ ise hemen hemen kesin olarak $Y \mathbf{1}_{\{X \in B\}} = 0$ olur, dolayısıyla $\nu(B) = 0$ bulunur. Böylece $\nu \ll \mu_X$ olur ve $\mu_X$ sonludur. @thm:radn-radon-nikodym, $\mu_X$'e göre integrallenebilir ve $\nu(B) = \int_B g \, d\mu_X$ eşitliğini sağlayan bir $g$ Borel fonksiyonu verir. $T = X$ ile @prop:lint-translation gereğince $Z = g(X)$ integrallenebilirdir ve şu eşitlik geçerlidir:
$$ \int_B g \, d\mu_X = \int (g \mathbf{1}_B) \circ X \, d\mathbb{P} = \mathbb{E}[Z \, \mathbf{1}_{\{X \in B\}}] . $$
Yani her Borel $B$ kümesi için $\mathbb{E}[Y \mathbf{1}_{\{X \in B\}}] = \mathbb{E}[Z \mathbf{1}_{\{X \in B\}}]$ olur ve $Z$, $Y$'nin $X$'e göre bir koşullu beklenen değeridir (@def:ce-general).

$\{X \in B\}$ kümeleri, $X$'in ürettiği $\sigma(X) \subseteq \mathcal{F}$ σ-cebirini oluşturur. Böylece $Z$, $\mathcal{G} = \sigma(X)$ için @eq:radn-conditional koşulunu da sağlar ve hemen hemen kesin olarak $\mathbb{E}[Y \mid X] = \mathbb{E}[Y \mid \sigma(X)]$ olur. Yukarıdaki ispat daha fazlasını verir: koşullu beklenen değer, $X$'in bir Borel fonksiyonudur; yani $\frac{d\nu}{d\mu_X}$ türevinin $X$ noktasında alınmış değeridir. P1'deki kule kuralının (@thm:tower-rule) ilk formülü olan $\mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y]$, @prop:radn-tower önermesinin $\mathcal{G} = \sigma(X)$ ve $\mathcal{H} = \{\emptyset, \Omega\}$ durumudur.

::: check chk:radn-link-p1
1. $X$, $\{0, 1\}$ üzerinde düzgün olsun ve $Y = 2X + 1$ alın. $B = \{1\}$ için $\nu(B)$ değerini ve $g = \frac{d\nu}{d\mu_X}$ türevinin $0$ ve $1$ noktalarındaki değerlerini bulun.
2. $U$, $(0, 1)$ üzerinde düzgün olmak üzere $X = -\ln U$ rastgele değişkeninin yoğunluğunu $\frac{d\mu_X}{dm}$ olarak bulun.
3. $\frac12 \delta_0 + \frac12 \mu_c$ dağılımına sahip bir rastgele değişkenin yoğunluğu var mıdır?
:::
