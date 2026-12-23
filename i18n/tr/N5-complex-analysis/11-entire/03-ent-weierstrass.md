---
title: Weierstrass çarpanlara ayırma teoremi
source: content/N5-complex-analysis/11-entire/03-ent-weierstrass.md
source_hash: "14115956"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a_1, a_2, \dots$ sıfırdan farklı karmaşık sayılar olsun ve $|a_n| \to \infty$ olsun. Sıfırları tam da bu sayılar olan bir tam fonksiyon var mıdır? $\sum 1/|a_n| < \infty$ ise $\prod (1 - z/a_n)$ çarpımı @thm:ent-product-holomorphic gereğince yerel düzgün yakınsar ve aranan türden bir fonksiyondur. $a_n = n$ için çarpım her $z \ne 0$ noktasında ıraksar: $z = -x < 0$ için çarpanları pozitiftir ve $\sum x/n = \infty$ olur. Sinüs çarpımı bu sorunu $n$ ile $-n$'yi eşleyerek aşmıştı. Weierstrass her dizi için işleyen bir yöntem buldu.

## Temel çarpanlar

Fikir, $1 - w$ ifadesini, logaritmasının ilk terimlerini yok eden bir üstel ifadeyle çarpmaktır. $|w| < 1$ için $\operatorname{Log}(1 - w) = -w - \frac{w^2}{2} - \cdots$ olduğundan, $(1 - w) e^{w + w^2/2 + \cdots + w^p/p}$ çarpanı, $w^{p + 1}$ ile başlayan bir kuvvet serisinin üstelidir.

::: definition def:ent-elementary-factor (Temel çarpan)
Şu tam fonksiyonlara **temel çarpan** (elementary factor) denir:
$$ E_0(w) = 1 - w , \qquad E_p(w) = (1 - w) \exp \Big( w + \frac{w^2}{2} + \cdots + \frac{w^p}{p} \Big) \quad (p \ge 1) . $$
:::

::: lean def:ent-elementary-factor
:::

Her $E_p$ fonksiyonunun yalnızca bir sıfırı vardır: $w = 1$ noktasında, basit bir sıfır. $w = 0$ yakınında $E_p(w)$ ile $1$ arasındaki fark $p + 1$ mertebesindedir; bunu ifade eden sınır kapalı diskin tamamında geçerlidir.

::: proposition prop:ent-elementary-bound (Temel çarpanlar için sınır) {lean="none: needs the signs of the Taylor coefficients of an elementary factor; the proof is long"}
$p \ge 0$ ve $|w| \le 1$ için şu eşitsizlik geçerlidir:
$$ |1 - E_p(w)| \le |w|^{p + 1} . $$ {#eq:ent-elementary-bound}
:::

::: proof
$p = 0$ için eşitlik vardır. $p \ge 1$ olsun ve $q(w) = w + \cdots + w^p/p$ olsun. O zaman $q'(w) = 1 + w + \cdots + w^{p-1}$ ve $(1 - w) q'(w) = 1 - w^p$ olur, dolayısıyla
$$ E_p'(w) = -e^{q(w)} + (1 - w) q'(w) e^{q(w)} = -w^p e^{q(w)} . $$
$q$'nun katsayıları pozitif olduğundan $e^{q(w)}$ kuvvet serisinin katsayıları negatif değildir. Böylece tüm $c_k \ge 0$ olmak üzere $-E_p'(w) = \sum_{k \ge p} c_k w^k$ yazılır. $0$'dan başlayarak integralini alın: tüm $b_j \ge 0$ olmak üzere $1 - E_p(w) = \sum_{k \ge p} \frac{c_k}{k + 1} w^{k + 1} = \sum_{j \ge p + 1} b_j w^j$ olur. $w = 1$ için bu, $\sum_j b_j = 1 - E_p(1) = 1$ verir. Böylece $|w| \le 1$ için
$$ |1 - E_p(w)| \le \sum_{j \ge p + 1} b_j |w|^{j} \le |w|^{p + 1} \sum_{j} b_j = |w|^{p + 1} . $$
:::

@fig:ent-elementary içindeki resim, ilk üç çarpanı $[-1, 1]$ gerçek doğru parçası üzerinde karşılaştırıyor. $0$ yakınında üstel ifadenin her yeni terimi $|w|$'nin bir kuvvetini kazandırır.

::: figure fig:ent-elementary {fig=n5-ent-elementary width=0.55}
$p = 0$, $1$ ve $2$ için ve $-1 \le x \le 1$ aralığında $|1 - E_p(x)|$ değerleri, logaritmik ölçekte (düz çizgi), @eq:ent-elementary-bound içindeki $|x|^{p+1}$ sınırlarıyla birlikte (kesikli çizgi). $x = 1/2$ noktasında değerler $0.5$, $0.176$ ve $0.066$'dır ve $0.5$, $0.25$ ve $0.125$ sınırlarının altındadır. $x = 1$ noktasında bütün değerler ve sınırlar $1$'dir.
:::

## Verilen sıfırlara sahip tam fonksiyonlar

::: theorem thm:ent-weierstrass (Weierstrass çarpanlara ayırma teoremi) {lean="none: rests on prop:ent-elementary-bound"}
1. $a_1, a_2, \dots$ sıfırdan farklı karmaşık sayılar olsun, $|a_n| \to \infty$ olsun, bir sayı birden fazla kez görünebilsin ve $m \ge 0$ olsun. $p_n \ge 0$ olan ve şu koşulu sağlayan $p_1, p_2, \dots$ tam sayıları olsun:
$$ \sum_{n} \Big( \frac{r}{|a_n|} \Big)^{p_n + 1} < \infty \qquad \text{şu değerlerin her biri için: } r > 0 . $$ {#eq:ent-weierstrass-condition}
O zaman şu çarpım $\mathbb{C}$ üzerinde yerel düzgün yakınsar:
$$ P(z) = z^m \prod_{n=1}^{\infty} E_{p_n} \Big( \frac{z}{a_n} \Big) $$ {#eq:ent-weierstrass-product}
$P$, sıfırları mertebesi $m$ olan $0$ noktası ile $a_n$ noktaları olan bir tam fonksiyondur; her $a_n$ noktasının mertebesi, o noktanın dizide kaç kez geçtiğine eşittir. $p_n = n - 1$ seçimi, bu türden her dizi için @eq:ent-weierstrass-condition koşulunu sağlar.
2. $f \ne 0$ bir tam fonksiyon olsun; $0$'da mertebesi $m \ge 0$ olan bir sıfırı ve mertebeleri kadar tekrarlanan diğer sıfırları $a_n$ olsun. O zaman bir $g$ tam fonksiyonu için $f = e^{g} P$ olur; burada $P$, madde 1'deki çarpımdır.
:::

::: proof
1. $r > 0$ sabitleyin. Sonlu sayıda $n$ dışında hepsi için $|a_n| \ge r$ olur ve o zaman $|z| \le r$ üzerinde $|z/a_n| \le 1$ olur. Bu $n$ değerleri için @prop:ent-elementary-bound, $|z| \le r$ üzerinde $|1 - E_{p_n}(z/a_n)| \le (r/|a_n|)^{p_n + 1}$ verir. Diğer sonlu sayıdaki çarpan disk üzerinde sınırlıdır. Böylece @eq:ent-weierstrass-condition, $\sum_n \sup_{|z| \le r} |1 - E_{p_n}(z/a_n)| < \infty$ verir ve her $r$ için $D(0, r)$ üzerinde @thm:ent-product-holomorphic uygulanır. $E_{p_n}(z/a_n)$ çarpanının $a_n$ noktasında basit bir sıfırı vardır ve başka sıfırı yoktur, bu yüzden sıfırları ve mertebelerini @thm:ent-product-holomorphic içindeki madde 2 verir. $p_n = n - 1$ için, sonlu sayıda $n$ dışında hepsinde $|a_n| \ge 2r$ olur ve bunlar için $(r/|a_n|)^{n} \le 2^{-n}$ olur.

2. $f/P$ fonksiyonu, $\mathbb{C}$'den $P$'nin sıfırları çıkarılarak elde edilen kümede holomorftur. Her sıfırda $f$ ve $P$ aynı mertebeye sahiptir, bu yüzden @prop:cif-factor gereğince oranın orada kaldırılabilir bir tekil noktası vardır ve oranın orada aldığı değer sıfırdan farklıdır. Böylece $f/P$ sıfırı olmayan bir tam fonksiyondur. @cor:cint-log-simply-connected gereğince $\mathbb{C}$ üzerinde bir $g$ logaritması vardır: $f/P = e^{g}$.
:::

@thm:ent-weierstrass için **Weierstrass çarpım teoremi** (Weierstrass product theorem) adı da kullanılır. Madde 2'deki $e^{g}$ çarpanı genel olarak tek değildir: çarpım $p_n$ seçimine bağlıdır ve $p_n$ değişince $g$ değişir. @sec:ent-hadamard içindeki Hadamard teoremi, sonlu büyümeli fonksiyonlar için kanonik bir seçim yapar.

İki durum sık görülür. $\sum 1/|a_n| < \infty$ ise $p_n = 0$ işe yarar ve $P(z) = z^m \prod (1 - z/a_n)$ olur. $\sum 1/|a_n|^{2} < \infty$ ise $p_n = 1$ işe yarar ve çarpım şudur:
$$ P(z) = z^m \prod_{n=1}^{\infty} \Big( 1 - \frac{z}{a_n} \Big) e^{z/a_n} . $$
$a_n = n$ ve $a_n = -n$ için bu, $z \prod_{n \ne 0} (1 - z/n) e^{z/n}$ verir. $n$ ve $-n$ için çarpanlar çarpılınca $1 - z^2/n^2$ olur, dolayısıyla bu çarpım $\sin(\pi z)/\pi$'dir.

Başka sıfır olmaksızın $a_n = -n$ noktaları için $p_n = 1$ seçimi şu fonksiyonu verir:
$$ G(z) = z \prod_{n=1}^{\infty} \Big( 1 + \frac{z}{n} \Big) e^{-z/n} , $$
yani $0, -1, -2, \dots$ noktalarında basit sıfırları olan bir tam fonksiyon. Bölüm 12, $\gamma$ Euler sabiti olmak üzere $1/\Gamma(z) = e^{\gamma z} G(z)$ olduğunu gösterir. Yavaş büyüyen $a_n = \log(n + 1)$ dizisi için hiçbir sabit $p$ işe yaramaz, çünkü her $k$ için $\sum (\log n)^{-k} = \infty$ olur. $p_n = n - 1$ seçimi yine de işe yarar (@exr:ent-weierstrass-proof).

::: check chk:ent-weierstrass
1. $E_1(w)$ ve $E_2(w)$ ifadelerini yazın ve $0$ yakınında $E_1(w) = 1 - \frac{w^2}{2} + \cdots$ olduğunu kontrol edin.
2. $a_n = n^{2/3}$ için $\prod E_p(z/a_n)$ çarpımının yakınsaması için hangi $p$ uygundur?
3. $f$ sıfırı olmayan bir tam fonksiyon olsun. @thm:ent-weierstrass içindeki madde 2, $f$ hakkında ne söyler?
:::
