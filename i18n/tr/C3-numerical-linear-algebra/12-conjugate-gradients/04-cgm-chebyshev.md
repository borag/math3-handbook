---
title: Chebyshev min-max problemi
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/04-cgm-chebyshev.md
source_hash: "b9f7d5d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$0 < a < b$ olsun ve $A$'nın özdeğerlerinin $[a, b]$ aralığında olduğunu varsayalım. @eq:cgm-minmax gereğince,
$$ \frac{\lVert e_k \rVert_A}{\lVert e_0 \rVert_A} \le E_k(a, b) = \min_{p \in \mathcal{P}_k^0} \max_{a \le x \le b} \lvert p(x) \rvert . $$ {#eq:cgm-ek}
Bölüm 9 bu problem için iyi bir aday kurdu: @eq:cit-chebyshev-p ile verilen ölçeklenmiş Chebyshev polinomu. Bölüm 9 bu polinomun en iyi olduğunu söyledi ve ispatı @exr:cit-chebyshev-optimal alıştırmasına bıraktı. Biz burada onu tekliğiyle birlikte ispatlıyoruz.

## Dönüm noktası

$T_k$, $k$ dereceli Chebyshev polinomu olsun (@def:bap-chebyshev-t), yani $T_k(\cos t) = \cos k t$. Şunları tanımlayalım:
$$ \kappa = \frac{b}{a} , \qquad \gamma = \frac{b + a}{b - a} = \frac{\kappa + 1}{\kappa - 1} , \qquad s(x) = \frac{b + a - 2x}{b - a} . $$
$s$ dönüşümü $[a, b]$ aralığını sırayı tersine çevirerek $[-1, 1]$ üzerine gönderir ve 0'ı $\gamma > 1$ değerine götürür. Bu kısımda $b$ aralığın uç noktasıdır, denklemin sağ tarafı değildir. C1 ve Bölüm 9, bizim $\gamma$ dediğimiz niceliğe $\sigma$ der. Ölçeklenmiş polinom şudur:
$$ p^{*}_k(x) = \frac{T_k(s(x))}{T_k(\gamma)} . $$ {#eq:cgm-pstar}
@fig:cgm-chebyshev-scaled bunu $k = 3$ ve $k = 6$ için çiziyor.

::: figure fig:cgm-chebyshev-scaled {fig=c3-cgm-chebyshev-scaled width=0.85}
$[a, b] = [1, 10]$ için ölçeklenmiş $p^{*}_3$ ve $p^{*}_6$ polinomları. İkisi de $(0, 1)$ noktasından geçer ve $[1, 10]$ üzerinde $\pm M$ arasında salınır. Burada $M = 1/T_k(\gamma)$ değeri $k = 3$ için $0.2750$, $k = 6$ için $0.0393$'tür.
:::

$x \ge 1$ için $T_k$ polinomunun kapalı bir biçimi vardır.

::: proposition prop:cgm-cosh-form (Aralığın dışında Chebyshev polinomları)
$\lvert x \rvert \ge 1$ için,
$$ T_k(x) = \tfrac12 \Bigl( \bigl( x + \sqrt{x^{2} - 1} \bigr)^{k} + \bigl( x - \sqrt{x^{2} - 1} \bigr)^{k} \Bigr) , $$ {#eq:cgm-cosh}
ve $x \ge 1$ için bu, C1'deki gibi (@eq:bap-chebyshev-outside) $\cosh(k \operatorname{arccosh} x)$ değerine eşittir.
:::

::: proof
$w_{\pm} = x \pm \sqrt{x^{2} - 1}$ olsun; bunlar $w^{2} - 2 x w + 1 = 0$ denkleminin kökleridir. Dolayısıyla $w_{\pm}^{k + 1} = 2 x w_{\pm}^{k} - w_{\pm}^{k - 1}$ olur ve @eq:cgm-cosh eşitliğinin sağ tarafı $T_{k + 1} = 2 x T_k - T_{k - 1}$ indirgeme bağıntısını sağlar. Sağ taraf $k = 0$ için 1, $k = 1$ için $x$ değerini alır; $T_0$ ve $T_1$ de öyledir. $t \ge 0$ olmak üzere $x = \cosh t$ için $w_{\pm} = e^{\pm t}$ olur ve sağ taraf $\cosh k t$ değerine eşittir.
:::

::: lean prop:cgm-cosh-form
:::

::: theorem thm:cgm-chebyshev-minmax (Chebyshev min-max teoremi)
$0 < a < b$, $\kappa = b/a$ ve $\sigma = (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ olsun. O zaman şu eşitlik geçerlidir:
$$ E_k(a, b) = \frac{1}{T_k(\gamma)} = \frac{2}{\sigma^{k} + \sigma^{-k}} , $$ {#eq:cgm-minmax-value}
ve @eq:cgm-pstar ile verilen $p^{*}_k$, $\mathcal{P}_k^0$ içinde minimumun alındığı tek polinomdur.
:::

::: lean thm:cgm-chebyshev-minmax
:::

İspat dört adımdan oluşur. $M = 1/T_k(\gamma)$ olsun.

::: proof
Adım 1: alternans. $p^{*}_k(0) = 1$ ve $[-1, 1]$ üzerinde $\lvert T_k \rvert \le 1$ olduğundan $p^{*}_k \in \mathcal{P}_k^0$ ve $[a, b]$ üzerinde $\lvert p^{*}_k \rvert \le M$ olur. Şu $k + 1$ noktada
$$ x_j = \tfrac{b + a}{2} - \tfrac{b - a}{2} \cos \tfrac{j \pi}{k} , \qquad j = 0, 1, \dots, k , $$
$s(x_j) = \cos(j \pi / k)$ olur, dolayısıyla $p^{*}_k(x_j) = (-1)^j M$ bulunur. Maksimum, $x_0 = a$ noktasından $x_k = b$ noktasına kadar dönüşümlü işaretlerle alınır.

Adım 2: hiçbir polinom daha iyisini yapamaz. $[a, b]$ üzerinde $\lvert p \rvert < M$ olan bir $p \in \mathcal{P}_k^0$ alalım ve $d = p^{*}_k - p$ olsun. O zaman $(-1)^j d(x_j) = M - (-1)^j p(x_j) > 0$ olur. Yani $d$, $x_{j - 1}$ ile $x_j$ arasında işaret değiştirir ve $(a, b)$ içinde $k$ sıfıra sahiptir. Ayrıca $d(0) = 1 - 1 = 0$ ve $0 < a$ olur. Böylece $d$'nin $k + 1$ sıfırı vardır ve derecesi en çok $k$'dir, o hâlde $d = 0$ olur. Bu, $d(x_0) > 0$ ile çelişir. Demek ki $E_k(a, b) = M$.

Adım 3: formül. @prop:cgm-cosh-form gereğince $T_k(\gamma) = \tfrac12 \bigl( (\gamma + \sqrt{\gamma^{2} - 1})^{k} + (\gamma - \sqrt{\gamma^{2} - 1})^{k} \bigr)$.

Adım 4: $\gamma$ noktasındaki değer. $\gamma = (\kappa + 1)/(\kappa - 1)$ olduğundan $\gamma^{2} - 1 = 4 \kappa / (\kappa - 1)^{2}$ olur ve şu eşitlik elde edilir:
$$ \gamma + \sqrt{\gamma^{2} - 1} = \frac{\kappa + 2 \sqrt{\kappa} + 1}{\kappa - 1} = \frac{\sqrt{\kappa} + 1}{\sqrt{\kappa} - 1} = \frac{1}{\sigma} . $$
$w_{\pm}$ köklerinin çarpımı 1'dir, bu yüzden $\gamma - \sqrt{\gamma^{2} - 1} = \sigma$ ve $T_k(\gamma) = (\sigma^{-k} + \sigma^{k})/2$ olur.

Teklik. $[a, b]$ üzerinde $\lvert p \rvert \le M$ olan bir $p \in \mathcal{P}_k^0$ alalım ve $y = s(x)$ olmak üzere $P(y) = T_k(\gamma) \, p(x)$ diyelim. O zaman $P$'nin derecesi en çok $k$'dir, $[-1, 1]$ üzerinde $\lvert P \rvert \le 1$ olur ve $P(\gamma) = T_k(\gamma)$ sağlanır. $y_j = \cos(j \pi / k)$ noktalarında Lagrange polinomları $\ell_j$ ile interpolasyon yapalım:
$$ P(y) = \sum_{j = 0}^{k} P(y_j) \ell_j(y) , \qquad T_k(y) = \sum_{j = 0}^{k} (-1)^j \ell_j(y) . $$
$y > 1$ için $\ell_j(y) = \prod_{i \ne j} (y - y_i)/(y_j - y_i)$ değerinin işareti $(-1)^j$'dir, çünkü $i < j$ olan $j$ tane indis için $y_i > y_j$ olur. Böylece $P(y) \le \sum_j \lvert \ell_j(y) \rvert = T_k(y)$ elde edilir; eşitlik yalnızca her $j$ için $P(y_j) = (-1)^j$ olduğunda sağlanır. $y = \gamma$ noktasında eşitlik vardır, bu yüzden $P$ ve $T_k$ $k + 1$ noktada örtüşür, $P = T_k$ ve $p = p^{*}_k$ olur.
:::

@fig:cgm-equioscillation, 2. adımı $k = 3$ için gösteriyor. İlk $k$ alternans noktasında mutlak değerce daha küçük olan bir rakip, bu noktalar arasında $p^{*}_3$ ile kesişmek zorundadır. O zaman farkın başka sıfırı kalmaz ve rakip $b$ noktasında küçük kalamaz.

::: figure fig:cgm-equioscillation {fig=c3-cgm-equioscillation width=0.85}
$[1, 10]$ için ölçeklenmiş $p = p^{*}_3$ polinomu, 1, 3.25, 7.75 ve 10 noktalarında dönüşümlü işaretlerle $\pm M$ değerine değer. $q = p - x(x - 2)(x - 7)/1000$ rakibi için de $q(0) = 1$ olur. İlk üç noktada büyüklükçe $M$'den küçüktür, 2 ve 7 noktalarında $p$ ile kesişir ve 10 noktasında büyüklükçe $M$'yi aşar.
:::

$y \ge 1$ için $P(y) \le T_k(y)$ eşitsizliği, Mathlib'deki sınırlı polinomların türevleri hakkındaki bir teoremin sıfırıncı türev durumudur. @exr:cgm-lean alıştırması bunu Lean'de türetir.

## CG için sınır

::: corollary cor:cgm-kappa-bound (CG için Chebyshev sınırı) {lean="none: the bound needs the optimality of CG over polynomials in the A-norm and an orthonormal eigenbasis, and the CG iteration is not modelled in Lean; the value of the Chebyshev problem is thm:cgm-chebyshev-minmax"}
$A$, uç özdeğerleri $\lambda_1$ ve $\lambda_n$ olan simetrik pozitif tanımlı bir matris olsun; $\kappa = \lambda_n / \lambda_1 > 1$ olsun ve $\sigma$ @eq:cgm-sigma ile verilsin. O zaman şu eşitsizlikler geçerlidir:
$$ \lVert e_k \rVert_A \le \frac{2}{\sigma^{k} + \sigma^{-k}} \lVert e_0 \rVert_A \le 2 \sigma^{k} \lVert e_0 \rVert_A . $$ {#eq:cgm-bound}
:::

::: proof
@eq:cgm-ek eşitsizliğini $[a, b] = [\lambda_1, \lambda_n]$ ile ve @thm:cgm-chebyshev-minmax teoremini uygulayın. İkinci eşitsizlik, paydadan $\sigma^{k}$ terimini atar.
:::

Bu, C1'deki @thm:itm-cg-chebyshev teoreminin en iyi sabitle verilmiş hâlidir. @thm:cgm-chebyshev-minmax gereğince, yalnızca $[\lambda_1, \lambda_n]$ aralığını kullanan hiçbir akıl yürütme daha küçük bir sınır veremez. İlk biçim, $2\sigma^{k}$ değerinin $1 + \sigma^{2k}$ çarpanına bölünmüş hâlidir ve bu çarpan yalnızca ilk adımlarda önem taşır.

## Adımları saymak

Sınırı bir $\varepsilon$ toleransının altına indirmek için kaç adım gerekir?

::: proposition prop:cgm-steps (Bir tolerans için adım sayısı)
$k \ge \tfrac12 (\sqrt{\kappa} + 1) \ln(2 / \varepsilon)$ ise $2 \sigma^{k} \le \varepsilon$ olur.
:::

::: proof
$t = 2/(\sqrt{\kappa} + 1)$ olmak üzere $\sigma = 1 - t$ yazın. $\ln(1 - t) \le -t$ olduğundan $\sigma^{k} \le e^{-k t} \le \varepsilon / 2$ bulunur.
:::

::: lean prop:cgm-steps
:::

$\kappa = 100$ ve $\varepsilon = 10^{-6}$ için $\sigma = 9/11$ olur ve kural 80 adım ister. $2\sigma^{k}$ sınırının kendisi 73. adımdan itibaren $10^{-6}$'nın altındadır, çünkü $\ln(11/9) = 0.2007$ değeri $t = 2/11$ değerini aşar. Kural basit ve güvenlidir. Verdiği mesaj, adım sayısının $\sqrt{\kappa}$ gibi büyüdüğüdür.

::: algorithm alg:cgm-chebyshev-bound (Chebyshev sınırı ve adım sayısı)
1. $\sigma \leftarrow (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$, $\ s \leftarrow \sigma^{k}$ olsun
2. sınır $\leftarrow 2 s / (1 + s^{2})$ olsun
3. adım sayısı $\leftarrow \lceil \tfrac12 (\sqrt{\kappa} + 1) \ln(2/\varepsilon) \rceil$ olsun
:::

`ChebyshevBound` ve `Steps` Go fonksiyonları bunları hesaplar, `BoundSteps` ise $2\sigma^{k} \le \varepsilon$ olan ilk $k$ değerini bulur. En dik iniş yöntemi, en kötü durumda enerji normunu adım başına $(\kappa - 1)/(\kappa + 1)$ katına indirir (@sec:itm-descent), bu yüzden adımları $\kappa$ gibi büyür. @fig:cgm-rate ikisini karşılaştırıyor.

::: figure fig:cgm-rate {fig=c3-cgm-rate width=0.85}
(a) CG'nin $\sigma$ hızı ve en dik inişin $(\kappa - 1)/(\kappa + 1)$ hızı, $\kappa$'ya karşı. (b) $10^{-6}$ için gereken adımlar: CG için @prop:cgm-steps ile, en dik iniş için sınırla verilmiştir. $\kappa = 100$ için CG'de 80, en dik inişte 691 adım; $\kappa = 10^{4}$ için 733 ve 69078 adım.
:::

## N3'te Chebyshev polinomları {#sec:cgm-link-n3 link=N3}

Bu kısım min-max problemini N3'ün yaklaşım teorisine bağlar. $p(x) = 1 - x q(x)$ yazın; burada $q$'nun derecesi $k$'den küçüktür. O zaman $E_k(a, b)$, $[a, b]$ üzerindeki düzgün normda 1 sabitinin $x q(x)$ biçimindeki fonksiyonların uzayına uzaklığıdır. Bu uzayın boyutu $k$'dir ve $a > 0$ olduğundan içindeki sıfırdan farklı bir fonksiyonun $[a, b]$ içinde en çok $k - 1$ sıfırı vardır. N3, polinomlar için Chebyshev'in eşit salınım teoremini ispatlar (@thm:sw-equioscillation). Aynı karakterizasyon, $k + 1$ noktayla, boyutu $k$ olan ve sıfırdan farklı fonksiyonlarının aralıkta en çok $k - 1$ sıfırı bulunan her uzay için geçerlidir; bu uzay da böyledir. @prop:sw-chebyshev-minimal gereğince $T_k / 2^{k - 1}$, $[-1, 1]$ üzerinde en küçük düzgün norma sahip $k$ dereceli monik polinomdur. Burada ise normalleştirme $\gamma$ noktasında yapılır. $\sigma^{k}$ geometrik hızı, $1/x$ fonksiyonunun $[a, b]$ yakınında analitik olmasından gelir.

::: check chk:cgm-chebyshev
1. $[a, b] = [1, 9]$ için $p^{*}_2$ polinomunun alternans noktalarını ve $M$ değerini bulun.
2. İspatın 2. adımı için neden $0 < a$ gerekir?
3. $T_k(\gamma) \ge \tfrac12 \sigma^{-k}$ olduğunu gösterin.
:::
