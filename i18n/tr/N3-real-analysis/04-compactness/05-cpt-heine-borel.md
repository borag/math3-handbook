---
title: R^m'nin ve dizi uzaylarının kompakt kümeleri
source: content/N3-real-analysis/04-compactness/05-cpt-heine-borel.md
source_hash: "72c445cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:cpt-equivalence kısmındaki ana teorem, kompaktlık sorusunu iki soruya çevirir: küme tam mı ve tümüyle sınırlı mı? $\mathbb{R}^m$ içinde ikisinin de yanıtı kolaydır. $\ell^2$ içinde ikincisi zor kısımdır ve yanıt dizilerin kuyruklarına bağlıdır.

## Heine ve Borel teoremi

::: theorem thm:cpt-heine-borel (Heine-Borel teoremi)
$\mathbb{R}^m$ içindeki bir alt küme, $d_1$, $d_2$ ve $d_\infty$ metriklerinden herhangi biriyle, ancak ve ancak kapalı ve sınırlı ise kompakttır.
:::

::: proof
Kompakt bir küme, @prop:cpt-closed-bounded gereğince kapalı ve sınırlıdır. Tersine, $K$ kapalı ve sınırlı olsun. $\mathbb{R}^m$ uzayı tamdır (@prop:cmpl-rm-complete), bu yüzden $K$, @thm:cmpl-closed-subspace gereğince tamdır. @prop:cpt-rm-totally-bounded gereğince $K$ tümüyle sınırlıdır. @thm:cpt-sequential-equivalence gereğince $K$ kompakttır.
:::

::: lean thm:cpt-heine-borel
:::

Ana teorem dizilerden geçtiği için bu ispat da dizilerden geçer. Özgün ispatlar yalnızca örtülerle ve ikiye bölmeyle çalışıyordu. İşte böyle bir ispat. Cantor kesişim teoreminin içindeki kullanım dışında dizi kullanmaz.

::: proof (İkinci bir ispat, ikiye bölerek)
@prop:cpt-closed-subset gereğince bir $Q_0 = [-R, R]^m$ küpünün kompakt olduğunu göstermek yeter, çünkü kapalı ve sınırlı her küme böyle bir küpün içinde yer alır. Üç metriğin açık kümeleri aynıdır, dolayısıyla açık örtüleri de aynıdır ve $d_\infty$ kullanabiliriz. Bu metrikte bir küpün çapı kenarına eşittir. $\mathcal{U}$, $Q_0$ için bir açık örtü olsun ve hiçbir sonlu alt ailenin $Q_0$'ı örtmediğini varsayın.

$Q_0$'ın her kenarını ikiye bölün. Bu, $Q_0$'ı kenarı $R$ olan $2^m$ kapalı küpe ayırır. Bunların her birinin sonlu bir alt örtüsü olsaydı, hepsi birlikte $Q_0$ için bir sonlu alt örtü verirdi. Demek ki bu küpler arasında sonlu alt örtüsü olmayan bir $Q_1$ küpü vardır. Bunu yineleyerek $Q_0 \supseteq Q_1 \supseteq Q_2 \supseteq \cdots$ kapalı küplerini buluruz. Burada $Q_k$'nin kenarı $2R/2^k$'dir ve sonlu alt örtüsü yoktur (@fig:cpt-bisection).

@thm:cmpl-cantor-intersection gereğince küplerin ortak bir $x$ noktası vardır. $\mathcal{U}$'nun bir $U$ üyesi $x$'i içerir ve $U$ içinde bir $B(x, r)$ yuvarı bulunur. $2R/2^k < r$ olacak biçimde $k$ seçin. Her $y \in Q_k$ noktası için, iki nokta da $Q_k$ içinde olduğundan $d_\infty(y, x) \le 2R/2^k < r$ olur. Böylece $Q_k \subseteq U$ olur ve tek bir $U$ kümesi $Q_k$ için sonlu bir alt örtüdür. Bu, $Q_k$'nin seçimiyle çelişir.
:::

::: figure fig:cpt-bisection {fig=n3-cpt-bisection width=0.75}
İkinci ispattaki ikiye bölme, $m = 2$ için. $Q_0$ karesi dört kareye bölünür ve $Q_1$, sonlu alt örtüsü olmayan bir karedir. O da yeniden bölünür ve böyle sürer. Gölgeli kareler tek bir $x$ noktasına doğru daralır ve örtünün $x$'i içeren bir açık kümesi bütün bir $Q_k$ karesini yutar.
:::

Teorem, birçok kümeyi bir anda kompakt yapar. $\mathbb{R}^m$ içinde kapalı yuvarlar, küreler, kapalı küpler ve bunların sonlu birleşimleri kompakttır. $\{ (x, y) : x^2 + y^4 \le 1 \}$ kümesi de öyledir: koşul sürekli fonksiyonlar arasında katı olmayan bir eşitsizlik olduğundan küme kapalıdır ve $[-1, 1]^2$ karesinin içinde olduğundan sınırlıdır. $\{ (x, y) : xy = 1 \}$ kümesi kapalıdır ama sınırlı değildir, bu yüzden kompakt değildir.

## Kompakt olmayan kapalı ve sınırlı kümeler

Dizi ve fonksiyon uzaylarında kapalı ve sınırlı olmak artık yetmez.

::: proposition prop:cpt-l2-ball ($\ell^2$ uzayının kapalı birim yuvarı kompakt değildir)
$\{ x \in \ell^2 : d_2(x, 0) \le 1 \}$ kapalı birim yuvarı kapalı ve sınırlıdır ama kompakt değildir.
:::

::: proof
Bu küme bir kapalı yuvardır, bu yüzden kapalıdır ve sınırlıdır. @ex:cpt-l2-ball-not-tb gereğince tümüyle sınırlı değildir, dolayısıyla @thm:cpt-sequential-equivalence gereğince kompakt değildir. Doğrudan görmek için, içindeki birim vektörlerin $(e^{(n)})$ dizisinin yakınsak bir alt dizisi yoktur.
:::

Aynısı $\ell^1$ ve $\ell^\infty$ uzaylarının kapalı birim yuvarları için birim vektörlerle, düzgün uzaklıkla $C[0, 1]$ uzayının kapalı birim yuvarı için de @sec:cpt-sequential kısmındaki çadır fonksiyonlarıyla geçerlidir. $\ell^1$ uzayının kapalı birim yuvarı @exr:cpt-l1-ball alıştırmasının konusudur. Bölüm 7 bunun bir rastlantı olmadığını ispatlar. Normlu bir uzayda kapalı birim yuvar, ancak ve ancak uzay sonlu boyutlu ise kompakttır.

## Hilbert küpü

$\ell^2$ içinde kompakt kümeler vardır ama uzaklarda ince olmaları gerekir. Standart örnek, $n$'inci terimin, uzunluğu $n$ büyüdükçe küçülen bir aralıkta değişmesine izin verir.

::: definition def:cpt-hilbert-cube (Hilbert küpü)
$\ell^2$ uzayının $d_2$ metriğiyle donatılmış
$$ H = \{ x \in \ell^2 : 0 \le x_n \le 1/n \text{ şu değerlerin her biri için: } n \ge 1 \} $$
kümesine **Hilbert küpü** (Hilbert cube) denir.
:::

::: lean def:cpt-hilbert-cube
:::

$0 \le x_n \le 1/n$ koşulunu sağlayan her dizi $\ell^2$ içindedir, çünkü $\sum 1/n^2$ yakınsar. Yani $H$, $[0, 1/n]$ aralıklarının çarpımıdır ve $\ell^2$ içine yerleştirilmiştir (@fig:cpt-hilbert-cube).

::: figure fig:cpt-hilbert-cube {fig=n3-cpt-hilbert-cube width=1}
Hilbert küpünün bir $x$ noktası. Gri çubuklar $n = 1, \dots, 14$ için $[0, 1/n]$ aralıklarıdır ve renkli noktalar, her çubukta bir tane olmak üzere $x_n$ terimlerini gösterir. Çubuklar küçülür, bu yüzden küpün bütün noktaları için uzaktaki terimler aynı anda küçüktür.
:::

::: proposition prop:cpt-hilbert-cube (Hilbert küpü kompakttır)
Hilbert küpü $H$, $\ell^2$ uzayının kompakt bir kümesidir.
:::

::: proof
$H$ kümesi $\ell^2$ içinde kapalıdır. $x^{(k)} \in H$ ve $\ell^2$ içinde $x^{(k)} \to x$ ise $|x^{(k)}_n - x_n| \le d_2(x^{(k)}, x)$ olur, yani her terim yakınsar. Limitler $0 \le x^{(k)}_n \le 1/n$ eşitsizliklerini korur, dolayısıyla $x \in H$ olur. $\ell^2$ uzayı tamdır (@prop:cmpl-l2-complete), bu yüzden @cor:cpt-closed-totally-bounded gereğince $H$'nin tümüyle sınırlı olduğunu göstermek yeter.

$\varepsilon > 0$ olsun. Seri yakınsadığı için $\sum_{n > N} 1/n^2 < \varepsilon^2 / 4$ olacak biçimde $N$ seçin. $x \in H$ için $P(x) = (x_1, \dots, x_N, 0, 0, \dots)$ olsun. O zaman
$$ d_2(x, P(x))^2 = \sum_{n > N} x_n^2 \le \sum_{n > N} \frac{1}{n^2} < \frac{\varepsilon^2}{4} . $$
$N$'inci yerden sonra sıfır olan diziler, $d_2$ metriğiyle $\mathbb{R}^N$ uzayının bir kopyasını oluşturur. Bu kopyada $P(H)$ kümesi sınırlıdır, bu yüzden @prop:cpt-rm-totally-bounded gereğince bu kümenin sonlu bir $G$ $(\varepsilon/2)$-ağı vardır. $x \in H$ için $d_2(P(x), g) < \varepsilon/2$ olacak biçimde $g \in G$ seçin. O zaman $d_2(x, g) \le d_2(x, P(x)) + d_2(P(x), g) < \varepsilon$ olur. Böylece $G$, $H$'nin sonlu bir $\varepsilon$-ağıdır.
:::

İspat yalnızca $\sum_{n > N} x_n^2$ kuyruklarının tüm $x \in H$ için aynı anda küçük olduğunu kullandı. @exr:cpt-l2-tails, bu koşulun kapalı ve sınırlı olmakla birlikte $\ell^2$ uzayının kompakt kümelerini nitelediğini gösterir. $0 \le x_n \le 1$ koşulunu sağlayan tüm dizilerin küpü $\ell^2$ içinde yer almaz. $0 \le x_n \le 1$ koşulunu sağlayan $x \in \ell^2$ elemanlarının kümesi ise $\ell^2$ içindedir, birim vektörleri içerir ve kompakt değildir.

::: check chk:cpt-heine-borel
1. Şu kümelerden hangileri kompakttır: $d_1$ ile $\mathbb{R}^5$ uzayının kapalı birim yuvarı, $\{ x \in \mathbb{R}^2 : 1 \le d_2(x, 0) < 2 \}$ kümesi, $\{ (x, \sin(1/x)) : 0 < x \le 1 \}$ grafiği?
2. $\{ x \in \ell^2 : |x_n| \le 2^{-n} \text{ şu değerlerin her biri için: } n \}$ kümesinin kompakt olduğunu gösterin.
3. @thm:cpt-heine-borel teoreminin ikinci ispatında, $Q_k$ küplerinin kapalı olduğu nerede kullanılır?
:::

## R^n içinde kompakt kümeler yeniden {#sec:cpt-link-n2 link=N2}

N2, Bölüm 2, $\mathbb{R}^n$ uzayının kompakt kümesini dizilerle (@def:compact-rn), yani dizisel kompakt küme olarak tanımladı. Bunların kapalı ve sınırlı kümeler olduğunu (@thm:heine-borel), $\mathbb{R}^n$ içindeki Bolzano ve Weierstrass teoremiyle (@thm:bolzano-weierstrass-rn) ispatladı. Oradaki bir açıklama (@rem:top-open-covers) kompaktlığı açık örtülerle anlattı ve @exr:top-lebesgue-number, $\mathbb{R}^n$ içinde Lebesgue sayısı lemmasını ispatlayıp ondan sonlu alt örtüleri çıkardı.

Bu bölüm o sonuçları her metrik uzaya yerleştirir. N2'deki dizisel tanım ile burada kullanılan örtüler yoluyla tanım, @thm:cpt-sequential-equivalence gereğince her metrik uzayda örtüşür. Dizisel kompakt bir kümenin kompakt olduğunun ispatı, @exr:top-lebesgue-number alıştırmasındaki akıl yürütmenin, $\mathbb{R}^n$ küpleri yerine sonlu bir $\delta$-ağı konmuş biçimidir. Taşınmayan şey, sınırlıdan kompakta geçiş adımıdır. $\mathbb{R}^n$ içinde sınırlı bir küme tümüyle sınırlıdır; $\ell^2$, $\ell^\infty$ ve $C[0, 1]$ içinde ise olmak zorunda değildir. Bu yüzden bu uzaylarda kapalı ve sınırlı olmanın yerini kapalı ve tümüyle sınırlı olmak alır; dizi kümeleri için ise kapalı, sınırlı ve kuyrukları düzgün olarak küçük olmak alır.
