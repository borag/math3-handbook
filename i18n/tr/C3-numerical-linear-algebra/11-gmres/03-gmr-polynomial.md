---
title: Çok terimli yaklaşım olarak GMRES
source: content/C3-numerical-linear-algebra/11-gmres/03-gmr-polynomial.md
source_hash: "608e1776"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathcal{K}_k(A, r_0)$ uzayının her vektörü, derecesi $k$'den küçük bir $q$ polinomu için $q(A) r_0$ biçimindedir. Bu yüzden $x_0 + \mathcal{K}_k$ kümesinin her artığı, $p(z) = 1 - z q(z)$ olmak üzere $r_0 - A q(A) r_0 = p(A) r_0$ olur.

::: definition def:gmr-residual-polynomial (Artık polinomu)
$\mathcal{P}_k^0$, derecesi en çok $k$ olan ve $p(0) = 1$ koşulunu sağlayan gerçek polinomların kümesi olsun. GMRES'in $k$. adımının **artık polinomu** (residual polynomial), $r_k = p_k(A) r_0$ olacak biçimde $p_k \in \mathcal{P}_k^0$ polinomudur.
:::

::: lean def:gmr-residual-polynomial
:::

Böylece GMRES bir yaklaşım problemini çözer:
$$ \lVert r_k \rVert = \min_{p \in \mathcal{P}_k^0} \lVert p(A) r_0 \rVert . $$ {#eq:gmr-minpoly}
Eşlenik gradyan yöntemi, aynı problemi hatanın $A$-normunda çözer (@prop:itm-cg-polynomial).

::: proposition prop:gmr-finite (Monoton ve sonlu)
GMRES'in artık normları artmaz. $d$, $r_0$ vektörünün $A$'ya göre minimal polinomunun derecesi ise $r_d = 0$ olur.
:::

::: proof
$\mathcal{P}_{k - 1}^0 \subseteq \mathcal{P}_k^0$ olduğundan @eq:gmr-minpoly içindeki minimum $k$ ile birlikte artmaz. $\mu$, $\mu(A) r_0 = 0$ olan $d$ dereceli monik polinom olsun. $\mu(0) = 0$ ise $\mu(z) = z \nu(z)$ olur ve $A \nu(A) r_0 = 0$ eşitliğinden $\deg \nu < d$ olacak biçimde $\nu(A) r_0 = 0$ çıkar. Bu, $d$'nin seçimiyle çelişir. Demek ki $p = \mu / \mu(0)$ polinomu $\mathcal{P}_d^0$ içindedir ve $p(A) r_0 = 0$ olur.
:::

::: lean prop:gmr-finite
:::

## Özdeğerlerle sınırlar

::: theorem thm:gmr-diagonalizable (Özdeğer sınırı) {lean="none: the bound needs the 2-norm of p(A) = X p(Lambda) X^(-1) through the norms of X and its inverse, and Mathlib has the matrix 2-norm only as a scoped instance without this bound"}
$A = X \Lambda X^{-1}$ ve $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ olsun, ayrıca $\kappa(X) = \lVert X \rVert \lVert X^{-1} \rVert$ olsun. O zaman
$$ \frac{\lVert r_k \rVert}{\lVert r_0 \rVert} \le \kappa(X) \min_{p \in \mathcal{P}_k^0} \max_{i} \lvert p(\lambda_i) \rvert . $$ {#eq:gmr-eigbound}
:::

::: proof
Her $p \in \mathcal{P}_k^0$ için $p(A) = X p(\Lambda) X^{-1}$ ve $\lVert p(\Lambda) \rVert = \max_i \lvert p(\lambda_i) \rvert$ olur. Dolayısıyla $\lVert r_k \rVert \le \lVert p(A) r_0 \rVert \le \kappa(X) \max_i \lvert p(\lambda_i) \rvert \, \lVert r_0 \rVert$ elde edilir. $p$ üzerinden minimum alın.
:::

Normal bir matris için $X$ üniter olabilir, yani $\kappa(X) = 1$ olur ve sınır yalnızca özdeğerlere bağlıdır. Normal olmayan bir matris için ise, @sec:gmr-opening kısmındaki $A_2$ matrisinde olduğu gibi, $\kappa(X)$ çok büyük olabilir ve o zaman sınır pek bir şey söylemez.

Normal bir matris için $\lVert p(A) r_0 \rVert$'nin küçük olması, $p$'nin, $r_0$'ın kayda değer bir bileşeni olan her özdeğerde küçük olmasını gerektirir; bu sırada $p(0) = 1$'dir. @fig:gmr-polynomial, $[1, 4]$ aralığına yayılmış 40 özdeğeri olan köşegen bir $A$ için $\lvert p_k \rvert$ değerlerini gösterir. Spektrumda $\lvert p_k \rvert$, $k = 2, 4, 8$ için sırasıyla 0.32, 0.048 ve $5.1 \cdot 10^{-4}$ değerlerinin altında kalır. $p_k$'nin kökleri $[1, 4]$ içindedir.

::: figure fig:gmr-polynomial {fig=c3-gmr-polynomial width=0.85}
$A = \operatorname{diag}(\lambda_1, \dots, \lambda_{40})$ için GMRES artık polinomları $p_2$, $p_4$ ve $p_8$. $\lambda_i$ değerleri $[1, 4]$ içinde eşit aralıklıdır (noktalar) ve $b$ eşit elemanlıdır. Çukurlar köklerde 0'a iner.
:::

Basit bir $p$ seçimi bir hız verir.

::: proposition prop:gmr-disc (Diskteki özdeğerler) {lean="none: it follows from the eigenvalue bound, thm:gmr-diagonalizable, which is also not stated; the bound on the polynomial (1 - z/c)^k in the disc is the Lean exercise of the chapter"}
Köşegenleştirilebilir $A$ matrisinin her özdeğeri, $\rho < \lvert c \rvert$ olmak üzere $\lvert z - c \rvert \le \rho$ diskinde ise $\lVert r_k \rVert / \lVert r_0 \rVert \le \kappa(X) (\rho / \lvert c \rvert)^k$ olur.
:::

İspat, @eq:gmr-eigbound içinde $p(z) = (1 - z / c)^k$ alır (@exr:gmr-disc). Bu $p$ polinomunun bütün kökleri $c$ merkezindedir. $c$ gerçek değilse $\operatorname{Re} p \in \mathcal{P}_k^0$ olur ve $\lVert (\operatorname{Re} p)(A) r_0 \rVert \le \lVert p(A) r_0 \rVert$ sağlanır, dolayısıyla sınır yine geçerlidir. 0'ı içeren bir disk sınır vermez, çünkü her $p \in \mathcal{P}_k^0$ için $\lvert p(0) \rvert = 1$ olur. @fig:gmr-discs hızın keskin olabildiğini gösterir: özdeğerleri $\lvert z - 1 \rvert = 0.5$ ve $0.9$ çemberleri boyunca dağılmış normal matrislerde artıklar $0.5^k$ ve $0.9^k$ değerlerinin biraz altında kalır.

::: figure fig:gmr-discs {fig=c3-gmr-discs width=0.9}
(a) 200 mertebeli iki normal matrisin özdeğerleri; 1 merkezli, 0.5 ve 0.9 yarıçaplı çemberler üzerindedir. (b) GMRES artıkları ve @prop:gmr-disc içindeki $0.5^k$ ve $0.9^k$ hızları (kesikli çizgi); burada $\kappa(X) = 1$'dir. Artıklar 20. ve 124. adımlarda $10^{-6}$'ya ulaşır.
:::

## Değerler alanı

$A$ matrisinin [[field-of-values|değerler alanı]] $W(A) = \{ x^{*} A x : x \in \mathbb{C}^n, \lVert x \rVert = 1 \}$ kümesidir. Bu küme dışbükeydir (@thm:ept-toeplitz-hausdorff) ve özdeğerleri içerir. Gerçek kısmı $M = (A + A^{\mathsf T}) / 2$ simetrik kısmıyla belirlenir: gerçek $x$ için $x^{\mathsf T} A x = x^{\mathsf T} M x$ olur.

::: theorem thm:gmr-elman (Elman sınırı) {lean="none: the proof bounds one step of the minimal residual method through the symmetric part of A in the 2-norm, and Mathlib has the matrix 2-norm only as a scoped instance without this bound"}
$M = (A + A^{\mathsf T}) / 2$ pozitif tanımlı ve en küçük özdeğeri $\mu$ ise
$$ \lVert r_k \rVert \le \Bigl( 1 - \frac{\mu^2}{\lVert A \rVert^2} \Bigr)^{k / 2} \lVert r_0 \rVert . $$ {#eq:gmr-elman}
:::

::: proof
$\lVert r_k \rVert^2 \le (1 - \mu^2 / \lVert A \rVert^2) \lVert r_{k - 1} \rVert^2$ eşitsizliğini göstermek yeter, çünkü GMRES $k$. adımda $x_{k - 1} + \alpha r_{k - 1}$ vektörünü seçebilir. Bu vektör $x_0 + \mathcal{K}_k$ içindedir, dolayısıyla
$$ \lVert r_k \rVert^2 \le \lVert r - \alpha A r \rVert^2 = \lVert r \rVert^2 - 2 \alpha \, r^{\mathsf T} A r + \alpha^2 \lVert A r \rVert^2 , \qquad r = r_{k - 1} . $$
Burada $r^{\mathsf T} A r = r^{\mathsf T} M r \ge \mu \lVert r \rVert^2$ ve $\lVert A r \rVert \le \lVert A \rVert \lVert r \rVert$ olur. $\alpha = \mu / \lVert A \rVert^2$ alındığında sağ taraf en çok $(1 - 2 \mu^2 / \lVert A \rVert^2 + \mu^2 / \lVert A \rVert^2) \lVert r \rVert^2$ olur.
:::

Elman bu sınırı tezinde ispatladı [@elman1982]. İspat her seferinde tek bir adım kullanır, bu yüzden sınır yeniden başlatılan GMRES için de geçerlidir (@exr:gmr-elman-restart). $W(A)$ sağ yarı düzlemdeyse $\mu$ sayısı, 0'dan $W(A)$'nın sol kenarına olan uzaklıktır.

@fig:gmr-elman tipik bir durumu gösterir. Burada $\mu = 0.313$ ve $\lVert A \rVert = 1.715$ olduğundan Elman hızı adım başına $0.983$'tür. Ölçülen artık 10. adımda $7.2 \cdot 10^{-4}$, 20. adımda $2.6 \cdot 10^{-7}$ olur; bu, $0.5$ civarında bir hızdır. $\kappa(X) = 204$ ile disk sınırı doğru hızı verir. Elman sınırı güvenlidir ama keskin olmaktan uzaktır.

::: figure fig:gmr-elman {fig=c3-gmr-elman width=0.9}
100 mertebeli $A = I + 0.5 G$ matrisi; $G$ matrisinin elemanları varyansı $1/100$ olan rastgele sayılardır. (a) Değerler alanı, $\lvert z - 1 \rvert \le 0.52$ diskindeki 100 özdeğer ve $\operatorname{Re} z = \mu$ doğrusu. (b) GMRES artıkları, Elman sınırı ve @prop:gmr-disc içindeki $\kappa(X) \, 0.52^k$ sınırıyla karşılaştırılır.
:::

## Sözde spektrumlar

$\varepsilon > 0$ için [[pseudospectrum|$\varepsilon$-sözde spektrum]] $\Lambda_\varepsilon(A) = \{ z \in \mathbb{C} : \lVert (z I - A)^{-1} \rVert > 1 / \varepsilon \}$ kümesidir; özdeğerlerde $\lVert (z I - A)^{-1} \rVert = \infty$ alınır. Bu küme, $\lVert E \rVert < \varepsilon$ olan bütün $A + E$ matrislerinin özdeğerlerinin kümesidir [@trefethen2005].

::: theorem thm:gmr-pseudospectral (Sözde spektrum sınırı) {lean="none: the proof writes p(A) as a Cauchy integral of the resolvent over the curves, and Mathlib has no such integral over curves of a given length for matrices"}
$\Gamma$, toplam uzunluğu $L$ olan, $\Lambda_\varepsilon(A)$ kümesini çevreleyen ve üzerinde $\lVert (z I - A)^{-1} \rVert \le 1 / \varepsilon$ olan kapalı eğrilerin sonlu bir birleşimi olsun. O zaman
$$ \frac{\lVert r_k \rVert}{\lVert r_0 \rVert} \le \frac{L}{2 \pi \varepsilon} \min_{p \in \mathcal{P}_k^0} \max_{z \in \Gamma} \lvert p(z) \rvert . $$ {#eq:gmr-pseudo}
:::

::: proof
$\Gamma$ her özdeğeri çevrelediğinden, her $p$ polinomu için, matrislere ilişkin Cauchy integral formülü şunu verir:
$$ p(A) = \frac{1}{2 \pi i} \oint_\Gamma p(z) (z I - A)^{-1} \, dz . $$
Bir integralin normu, normun integralinden büyük olamaz; bu yüzden $\lVert p(A) \rVert \le \frac{L}{2 \pi} \max_{\Gamma} \lvert p \rvert \cdot \frac{1}{\varepsilon}$ olur. Bunu $\lVert r_k \rVert \le \lVert p(A) \rVert \lVert r_0 \rVert$ eşitsizliğinde kullanın ve $p$ üzerinden minimum alın.
:::

Küçük bir $\varepsilon$ sabiti büyütür, büyük bir $\varepsilon$ ise kümeyi büyütür. İki terimin dengelenmesi gerekir [@trefethenbau1997].

@fig:gmr-pseudospectra konveksiyon-difüzyon türünde bir matrisi gösterir. Özdeğerleri $2 + 1.6 \cos(j \pi / 41)$ gerçektir ve $[0.4, 3.6]$ içindedir. Bu aralığın Chebyshev polinomu $0.5$ hızını verir (@thm:itm-cg-chebyshev), ama $\kappa(X) > 10^{11}$ olur. Artık 30 adım boyunca $0.45$'in üstünde kalır. Sözde spektrumlar bunu açıklar: $\varepsilon = 10^{-2}$ için $\Lambda_\varepsilon$, $0.1$'den $3.9$'a uzanan, 0'a yakın bir ovaldir ve $\lvert z - 2 \rvert \le 1.93$ diskinin içindedir. Bu çember $\Gamma$ olarak ve $p(z) = (1 - z / 2)^k$ alınırsa sınır $0.965^k$ gibi azalır; bu, GMRES'in yaptığına yakındır.

::: figure fig:gmr-pseudospectra {fig=c3-gmr-pseudospectra width=0.9}
40 mertebeli $\operatorname{tridiag}(-1.6, 2, -0.4)$ matrisi. (a) $[0.4, 3.6]$ içindeki özdeğerleri ve $\varepsilon = 10^{-2}, 10^{-4}, 10^{-6}, 10^{-8}$ için $\Lambda_\varepsilon$ sınırları. (b) GMRES artıkları ve özdeğerlerin düşündürdüğü $0.5^k$ hızı.
:::

::: check chk:gmr-polynomial
1. $x_0 + \mathcal{K}_k(A, r_0)$ kümesinin her artığı neden $p(0) = 1$ olan bir $p$ için $p(A) r_0$ biçimindedir?
2. 0 çevresindeki bir özdeğer diski neden sınır vermez?
3. @thm:gmr-pseudospectral içinde $\varepsilon \to 0$ iken ne ters gider?
:::
