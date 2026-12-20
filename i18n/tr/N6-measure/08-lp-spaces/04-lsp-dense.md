---
title: Yoğun sınıflar
source: content/N6-measure/08-lp-spaces/04-lsp-dense.md
source_hash: "7a39f658"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]$ üzerindeki $f(x) = x$ fonksiyonu, $[\frac{i}{n}, \frac{i + 1}{n})$ üzerinde $\frac{i}{n}$ değerini alan $s$ basamak fonksiyonuna $L^1$ anlamında yakındır. Her parçada $f - s$, $0$'dan $\frac1n$'ye yükselir, bu yüzden $\lVert f - s \rVert_1 = n \cdot \frac{1}{2n^2} = \frac{1}{2n}$ olur. Bu kısım, $p < \infty$ için $L^p(\mathbb{R}^n)$ uzayının her fonksiyonuna bu biçimde yaklaşılabileceğini gösterir.

## Yoğun sınıflar

$\mathbb{R}^n$ üzerinde bir basamak fonksiyonu, sınırlı $B_i$ kutularıyla yazılan $\sum_i c_i \mathbf{1}_{B_i}$ biçimindeki sonlu bir toplamdır. Sınırlı bir kümenin dışında $0$ olan bir fonksiyona kompakt destekli denir.

::: theorem thm:lsp-dense (Yoğun sınıflar)
$1 \le p < \infty$ olsun.

1. $\mu\{s \ne 0\} < \infty$ koşulunu sağlayan $s$ basit fonksiyonları $L^p(\mu)$ içinde yoğundur.
2. Basamak fonksiyonları $L^p(\mathbb{R}^n)$ içinde yoğundur. Kompakt destekli sürekli fonksiyonlar da öyledir.
:::

::: proof
1. $f \in L^p$ olsun. $f^+$ ve $f^-$ fonksiyonlarının merdivenleri (@thm:mfn-simple-approx), $|s_k| \le |f|$ ve $s_k \to f$ koşullarını sağlayan $s_k$ basit fonksiyonlarını verir. $|s_k|$ fonksiyonunun sıfırdan farklı her $c$ değeri, $\{|f| \ge c\}$ kümesinin bir alt kümesi üzerinde alınır. Bu küme, $|f|^p$ fonksiyonuna uygulanan Markov eşitsizliği gereğince sonlu ölçülüdür. $|s_k - f|^p \le 2^p |f|^p$ olduğundan baskın yakınsaklık teoremi $\lVert s_k - f \rVert_p \to 0$ sonucunu verir.
2. Madde 1 ve Minkowski eşitsizliği gereğince, $m(E) < \infty$ olan $\mathbf{1}_E$ fonksiyonuna yaklaşmak yeterlidir. $\varepsilon > 0$ olsun. $\mathbb{R}^n$ içinde de geçerli olan @thm:omeas-regularity gereğince (@sec:omeas-rn), $E \subseteq U$ ve $m(U \setminus E) < \varepsilon$ koşullarını sağlayan bir $U$ açık kümesi vardır. $U$ kümesi, köşeleri rasyonel olan $B_1, B_2, \dots$ açık kutularının birleşimidir. @thm:salg-continuity gereğince $V = B_1 \cup \dots \cup B_K$ için $m(U \setminus V) < \varepsilon$ olacak biçimde bir $K$ vardır. $V$ kümesi, @prop:omeas-box ispatındaki gibi sonlu sayıda ayrık kutuya bölünebilir, bu yüzden $\mathbf{1}_V$ bir basamak fonksiyonudur. $|\mathbf{1}_E - \mathbf{1}_V|$, $(U \setminus E) \cup (U \setminus V)$ kümesinin bir alt kümesinin gösterge fonksiyonu olduğundan $\lVert \mathbf{1}_E - \mathbf{1}_V \rVert_p^p < 2 \varepsilon$ buluruz.

Bir $B$ kutusu ve $\delta > 0$ için $g(x) = \max\big(0, 1 - \delta^{-1} \operatorname{dist}(x, B)\big)$ fonksiyonu süreklidir, kompakt desteğe sahiptir ve $\mathbf{1}_B$ ile $\mathbf{1}_{B_\delta}$ arasında kalır. Burada $B_\delta$, $B$'ye uzaklığı en çok $\delta$ olan noktaların kümesidir. Böylece $\lVert g - \mathbf{1}_B \rVert_p^p \le m(B_\delta \setminus B)$ olur. $B_\delta$ kümesi kapalı kutuya doğru azaldığından ve kapalı kutunun sınırı sıfır ölçülü bir küme olduğundan bu değer $\delta \to 0$ iken $0$'a gider.
:::

$p = \infty$ için teorem geçerli değildir. Bir $s$ basamak fonksiyonu, sınırlı bir kümenin dışında $0$'dır. Bu yüzden $\mathbb{R}$ üzerindeki sabit $1$ fonksiyonu için $\lVert 1 - s \rVert_\infty \ge 1$ olur.

## N3'ün $L^1$ uzayı

*@thm:leb-l1-complete ispatı.* Önce, N3'ün $L^1[a, b]$ uzayı, $[a, b]$ üzerindeki Lebesgue ölçüsünün $L^1$ uzayıdır. @sec:lint-riemann kısmında gördüğümüz gibi, N3'ün her Lebesgue integrallenebilir fonksiyonu aynı integralle $L^1[a, b]$ içinde yer alır. Tersine, $f \in L^1[a, b]$ olsun. $f$ fonksiyonunu $\mathbb{R}$ üzerine $0$ ile genişletin ve @thm:lsp-dense içindeki basamak fonksiyonlarını $[a, b]$ üzerine kısıtlayın. @thm:lsp-riesz-fischer ispatıyla birlikte bu, $[a, b]$ üzerinde $\lVert t_{k+1} - t_k \rVert_1 \le 2^{-k}$ koşulunu sağlayan ve hemen her yerde $t_k \to f$ olan $t_k$ basamak fonksiyonlarını verir. Şunları tanımlayın:
$$ u_k = t_1^+ + \sum_{j < k} (t_{j+1} - t_j)^+ , \qquad v_k = t_1^- + \sum_{j < k} (t_{j+1} - t_j)^- . $$
Bunlar $k$ ile artan basamak fonksiyonlarıdır ve integralleri en çok $\int |t_1| + 1$ kadardır. Bu yüzden bunların $u$ ve $v$ limitleri üst fonksiyonlardır (@def:leb-upper-function) ve hemen her yerde $f = u - v$ olur. Böylece $f$, N3 anlamında Lebesgue integrallenebilirdir (@def:leb-integrable).

İki uzay aynıdır. Bu yüzden @thm:lsp-riesz-fischer, $L^1[a, b]$ uzayının $d_1(f, g) = \lVert f - g \rVert_1$ için tam olduğunu söyler. @thm:lsp-dense ise $[a, b]$ üzerindeki basamak fonksiyonlarının bu uzayda yoğun olduğunu söyler. Böylece $L^1[a, b]$, N3'ün belirttiği gibi basamak fonksiyonlarının bir tamlamasıdır (@def:cmpl-completion). $\square$

## Öteleme süreklidir

$h \in \mathbb{R}^n$ için $\tau_h f$, $x \mapsto f(x + h)$ fonksiyonu olsun. $|f|^p$ için uygulanan @prop:lint-translation gereğince $\lVert \tau_h f \rVert_p = \lVert f \rVert_p$ olur. $\mathbb{R}$ üzerinde $f = \mathbf{1}_{[0, 1]}$ alın. O zaman $\tau_h f = \mathbf{1}_{[-h, 1 - h]}$ olur ve $|h| \le 1$ için iki aralık, uzunluğu $|h|$ olan iki parçada farklıdır. Buradan şunu elde ederiz:
$$ \lVert \tau_h f - f \rVert_p = (2 |h|)^{1/p} \to 0 \quad (h \to 0), \qquad \lVert \tau_h f - f \rVert_\infty = 1 \quad (h \ne 0) . $$

::: proposition prop:lsp-translation (Ötelemenin sürekliliği)
$1 \le p < \infty$ ve $f \in L^p(\mathbb{R}^n)$ olsun. O zaman $h \to 0$ iken $\lVert \tau_h f - f \rVert_p \to 0$ olur.
:::

::: proof
$g$ sürekli olsun ve $|x| \le R$ yuvarının dışında $0$ olsun. $g$ düzgün süreklidir, bu yüzden $\delta \to 0$ iken $\omega(\delta) = \sup \{ |g(x) - g(y)| : |x - y| \le \delta \} \to 0$ olur. $|h| \le 1$ için $\tau_h g - g$ fonksiyonu, $B = \{|x| \le R + 1\}$ yuvarının dışında $0$'dır ve $|\tau_h g - g| \le \omega(|h|)$ olur. Böylece $\lVert \tau_h g - g \rVert_p \le \omega(|h|) \, m(B)^{1/p} \to 0$ olur. Şimdi $\varepsilon > 0$ olsun ve $\lVert f - g \rVert_p < \varepsilon$ olacak biçimde böyle bir $g$ seçin (@thm:lsp-dense). Minkowski eşitsizliği gereğince şu eşitsizlik geçerlidir:
$$ \lVert \tau_h f - f \rVert_p \le \lVert \tau_h (f - g) \rVert_p + \lVert \tau_h g - g \rVert_p + \lVert g - f \rVert_p < 2 \varepsilon + \lVert \tau_h g - g \rVert_p , $$
ve küçük $|h|$ için bu değer $3 \varepsilon$'dan küçüktür.
:::

::: check chk:lsp-dense
1. $[0, 1]$ üzerinde $f(x) = x$ için, $\lVert f - s \rVert_1 \le 0.01$ koşulunu sağlamak üzere ilk paragraftaki basamak fonksiyonu kaç parça ister?
2. $f = \mathbf{1}_{[0, 2]}$ ve $|h| \le 2$ için $\lVert \tau_h f - f \rVert_1$ değerini bulun.
3. @thm:leb-l1-complete ispatında $u_k - v_k = t_k$ neden doğrudur?
:::
