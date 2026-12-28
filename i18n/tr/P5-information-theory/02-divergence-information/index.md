---
title: Göreli entropi, karşılıklı bilgi ve veri işleme
source: content/P5-information-theory/02-divergence-information/index.md
source_hash: "a7d94646"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilesiz bir bit, her seferinde bir önceki kopyadan olmak üzere on kez kopyalanıyor. Her kopya, biti $0.1$ olasılıkla ters çevirir. Son kopya ilk bit hakkında hâlâ ne kadar bilgi verir? @fig:mutu-processing her adım için cevabı veriyor. Bir kopya $0.531$ bit, iki kopya $0.320$ bit, onuncu kopya ise $0.008$ bit korur.

::: figure fig:mutu-processing {fig=p5-mutu-processing width=1.0}
İlk bit $X_0$ hakkında $X_k$ kopyasında kalan bilgi, $k = 0, \ldots, 10$ için. Her kopya $0.1$ olasılıkla yanlıştır. Sütunlar kesin değerlerdir. Çizgi, bu bölümdeki $0.64^k$ sınırıdır.
:::

Sütunlar yalnızca alçalabilir, çünkü hiçbir kopya ilk bit hakkında kendinden önceki kopyadan daha fazlasını bilemez. Bu, veri işleme eşitsizliğidir. Bu örnekte her adım ayrıca sabit bir payı da kaybeder: kalan bilginin en az $\%36$'sını.

Bütün bunların arkasında bir nicelik durur: iki dağılımın ıraksaması $D(p \,\Vert\, q)$. Bu, $p$ doğruyken $q$ inancının maliyetidir. Karşılıklı bilgi, bir ikilinin dağılımının iki bağımsız değişkenin dağılımından ıraksamasıdır. Böylece ıraksama için eşitsizlikler; bilgi için, iki hipotezin testleri için ve en büyük entropiye sahip dağılımlar için eşitsizliklere dönüşür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki dağılımın ıraksamasını ve iki değişken arasındaki bilgiyi hesaplamak, bu sayıların bir oyuncu için ve bir test için ne anlama geldiğini söylemek;
- ıraksamayı ve bilgiyi zincir kurallarıyla açmak ve üç değişkenle ilgili yanlış resimlerden kaçınmak;
- log-toplam eşitsizliğini ispatlamak ve ondan dışbükeyliği ve veri işlemeyi çıkarmak;
- bir bit üzerindeki ve birçok bağımsız bit üzerindeki gürültüden sonra kalan bilgiyi sınırlamak;
- Pinsker eşitsizliğiyle bir ıraksamayı bütün olaylar için bir sınıra dönüştürmek;
- iki dağılım arasındaki en iyi testin üssünü, sonlu sayıda örneklem için açık sınırlarla bulmak;
- verilen beklenen değerler için en büyük entropili dağılımı ve dışbükey bir kümenin verilen bir dağılıma en yakın dağılımını bulmak.

## Ön koşullar

Bölüm 1: @def:entr-entropy, @lem:entr-gibbs, @thm:entr-bounds, @def:entr-conditional, @thm:entr-chain-rule, @thm:entr-conditioning. Alıştırmalar ayrıca @thm:entr-concave ve @cor:entr-subadditivity sonuçlarını kullanır. P1: @def:jd-joint-pmf, @def:conditional-pmf, @def:independent-random-variables, @thm:chebyshev-inequality, @thm:variance-of-sum, @def:total-variation, @prop:markov-tv-formula ve iki alıştırma için @def:stationary-distribution. N1: @thm:taylor-lagrange, @thm:intermediate-value, @prop:derivative-sign-monotone, @prop:convex-second-derivative ve bir alıştırma için @prop:jensen-finite. N3: @thm:cpt-heine-borel, @thm:mcont-extreme-value.

Bölüm 1'deki gibi, bütün $\mathcal{X}, \mathcal{Y}, \mathcal{Z}, \mathcal{U}$ kümeleri sonludur ve boş değildir, $\mathcal{X}$ üzerinde bir dağılım $\sum_x p(x) = 1$ koşulunu sağlayan bir $p \ge 0$ fonksiyonudur ve $\log$, $2$ tabanında logaritmadır. Doğal logaritma için $\ln$ yazarız. $p$'nin desteği, $p(x) > 0$ olan bütün $x$'lerin kümesidir. $(X, Y)$'nin ortak dağılımı $P_{XY}$'dir, $P_X$ ve $P_Y$ de onun marjinalleridir. $(x_1, \ldots, x_n)$ kelimesi $x^n$ ile gösterilir ve $p^n$, $p$'nin $n$ bağımsız örnekleminin dağılımıdır.

$\mathcal{X}$'ten $\mathcal{Y}$'ye bir $W$ kanalı, her $x$ girdisi için $\mathcal{Y}$ üzerinde bir $W_x$ dağılımı verir; burada $W_x(y) = W(y \mid x)$ olur. Girdinin dağılımı $p$ ise çıktının dağılımı $pW$'dir ve $(pW)(y) = \sum_x p(x) W_x(y)$ olur. Gürültüsü $p$ olan ikili simetrik kanal, bir biti $p$ olasılıkla ters çevirir. İki olasılık $a$ ve $b$ için $a * b = a(1 - b) + b(1 - a)$ yazarız. Bu, olasılıkları bunlar olan iki bağımsız olaydan yalnız birinin gerçekleşmesi olasılığıdır.

Programlar `examples/P5/divergence/` içindedir.
