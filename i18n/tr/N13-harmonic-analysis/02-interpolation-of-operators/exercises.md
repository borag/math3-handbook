---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/exercises.md
source_hash: "37c94628"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hip-diagram {level=1}
$g \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$ ve $Tf = f * g$ olsun. Tip diyagramının, @cor:hip-young sonucunun verdiği bölgesini çizin.
:::

::: exercise exr:hip-identity {level=1}
Bütün $1 \le p, q \le \infty$ için $\mathbb{C}^n$ üzerinde $\ell^p$'den $\ell^q$'ya birim dönüşümün normunu bulun.
:::

::: exercise exr:hip-three-values {level=1}
Doğru üzerinde $f = 2 \cdot 1_{[0, 3)} + 5 \cdot 1_{[3, 4)} + 1_{[4, 6)}$ olsun. $d_f$, $f^*$, $\lVert f \rVert_1$ ve $\lVert f \rVert_{1,\infty}$'u bulun.
:::

::: exercise exr:hip-hls-exponent {level=1}
$n = 3$, $a = 2$ ve $p = \frac65$ olsun. @thm:hip-hls içindeki $q$'yu bulun. $\iint \frac{|f(x)| |f(y)|}{|x - y|} \, dx \, dy \le C \lVert f \rVert_{6/5}^2$ olduğunu gösterin.
:::

::: exercise exr:hip-log-convex {level=2}
@eq:hip-log-convex eşitsizliğini Hölder eşitsizliğinden ispatlayın. Onu $p_0 < p_1 < \infty$ için @thm:hip-three-lines teoreminden bir kez daha ispatlayın.
:::

::: exercise exr:hip-schur {level=2}
@prop:hip-schur önermesini ispatlayın.
:::

::: exercise exr:hip-hardy {level=2}
$1 < p < \infty$ için Hardy operatörünün $L^p(0, \infty)$ üzerindeki normunun en çok $p'$ olduğunu @prop:hip-schur ile gösterin. Daha küçük hiçbir sabitin işe yaramadığını gösterin.
:::

::: exercise exr:hip-maximal {level=2}
@thm:hip-marcinkiewicz teoreminin ispatını maksimal fonksiyon için, $0 < \lambda < 1$ olmak üzere, $|f| > \lambda \alpha$'daki kesimle yineleyin. En iyi $\lambda$'yı seçin ve $\lVert Mf \rVert_p \le p' (3^n p)^{1/p} \lVert f \rVert_p$ olduğunu gösterin. $p \to 1$ ve $p \to \infty$ için davranışı @ex:hip-maximal örneğiyle karşılaştırın.
:::

::: exercise exr:hip-finite {level=3}
$1 < p < 2$ olsun ve $\hat f$, @eq:uncp-dft içindeki, $\mathbb{Z}/N\mathbb{Z}$ üzerindeki dönüşüm olsun. Sayma ölçüsü için $\ell^p$ normlarıyla $\lVert \hat f \rVert_{p'} \le N^{-1/p} \lVert f \rVert_p$ olduğunu gösterin. $f \ne 0$ için eşitliğin, ancak ve ancak bir $H$ altgrubuyla $f = c \, e^{2\pi i jm/N} 1_{a + H}$ ise geçerli olduğunu gösterin.
:::

::: exercise exr:hip-hls-ends {level=3}
1. $f \ge 0$ sınırlı, kompakt destekli ve $0$'dan farklı olsun. $T_a f$'nin $L^{n/(n-a)}$'da olmadığını gösterin.
2. $|x| < \frac12$ için $f(x) = |x|^{-a} (\log \frac{1}{|x|})^{-1}$ ve başka yerlerde $f = 0$ olsun. $f \in L^{n/a}$ olduğunu ve $T_a f$'nin $0$'ın yakınında sınırsız olduğunu gösterin.
:::

::: exercise exr:hip-paley {level=3}
Paley eşitsizliğini ispatlayın: $1 < p \le 2$ için öyle bir $C$ sabiti vardır ki
$$ \int_{\mathbb{R}^n} |\hat f(\xi)|^p \, |\xi|^{n(p-2)} \, d\xi \le C \int_{\mathbb{R}^n} |f|^p \, dx . $$
:::

::: exercise exr:hip-dual {level=3}
$\mu$ $\sigma$-sonlu ve $1 < p < \infty$ olsun. $\int |fg| \, d\mu \le \lVert f \rVert_{p,1} \lVert g \rVert_{p',\infty}$ olduğunu gösterin. $L^{p,1}$ üzerinde $|\ell(f)| \le K \lVert f \rVert_{p,1}$ olan her $\ell$ doğrusal fonksiyonelinin, $\lVert g \rVert_{p',\infty} \le p K$ ile, $\ell(f) = \int fg \, d\mu$ biçiminde olduğunu gösterin.
:::

::: exercise exr:hip-fourier-lorentz {level=3}
$1 < p < 2$ olsun. $\mathbb{R}^n$ üzerinde $\lVert \hat f \rVert_{p',p} \le C \lVert f \rVert_p$ olduğunu gösterin. Her $t > 0$ için $f$'yi $f^*(\frac1t)$ yüksekliğinde kesin. Bu, $\lVert \hat f \rVert_{p'}$'nün sınırından neden daha iyidir?
:::

::: exercise exr:hip-lorentz-holder {level=3}
$p_1, p_2 < \infty$ ile $\frac1p = \frac{1}{p_1} + \frac{1}{p_2} \le 1$ ve $\frac1q = \frac{1}{q_1} + \frac{1}{q_2} \le 1$ olsun. $\lVert fg \rVert_{p,q} \le 2^{1/p} \lVert f \rVert_{p_1,q_1} \lVert g \rVert_{p_2,q_2}$ olduğunu gösterin.
:::

::: exercise exr:hip-beckner {level=4 source=beckner1975}
$1 < p < 2$ için $A_p(n)$, $\mathcal{F}$'nin $L^p(\mathbb{R}^n)$'den $L^{p'}(\mathbb{R}^n)$'ye normu olsun. $A_p(m + n) = A_p(m) A_p(n)$ olduğunu gösterin. Beckner teoremi $A_p(1)$ için hangi değeri verir ve neden bütün $n$'ler için $A_p(n)$'yi verir?
:::

::: exercise exr:hip-zygmund {level=4 source=zygmund1956}
$1$ uç noktasında bir sınır ispatlayın. $\mu$ $\sigma$-sonlu ve $\nu(Y) < \infty$ olsun ve $T$, $1 < r < \infty$ olmak üzere, $L^1(\mu) + L^r(\mu)$ üzerinde alt doğrusal, $M_0$ sabitiyle zayıf $(1, 1)$ tipli ve $M_1$ sabitiyle zayıf $(r, r)$ tipli olsun. Şunu gösterin:
$$ \int_Y |Tf| \, d\nu \le 2 \nu(Y) + 2 M_0 \int_X |f| \log^+ |f| \, d\mu + \frac{2 M_1^r}{r - 1} \int_X |f| \, d\mu . $$
:::

::: exercise exr:hip-hilbert-compute {level=3 compute=true}
1. @prop:hip-power önermesinin 3. maddesini ispatlayın.
2. Elemanları $\frac{1}{i + j - 1}$, $1 \le i, j \le N$ olan matrisin $\ell^p$ üzerindeki normunu $p = 2, 3$ ve $N = 10, 100, 300$ için `Power` ile hesaplayın.
3. $N \to \infty$ iken normların büyüyerek $\frac{\pi}{\sin(\pi/p)}$'ye yakınsadığını gösterin.
:::

::: exercise exr:hip-lean {level=2 lean=true}
Gerçek $a, b \ge 0$ ve $0 \le \theta \le 1$ için $a^{1-\theta} b^\theta \le (1 - \theta) a + \theta b$ olduğunu Lean'de ifade edin ve ispatlayın. Bu bölüm onu nerede kullanır?
:::

::: lean exr:hip-lean
:::

## Konuşalım

- Bir sınıf arkadaşınıza, tip diyagramının koordinatlarının neden $\frac1p$ ve $\frac1q$ olduğunu öğretin.
- Tartışın: doğrusal bir operatör için iki teoremden hangisini, bir supremum için hangisini kullanırsınız?
- Proje: boyutu $3$ olan bazı matrislerin $\ell^p$'den $\ell^{p'}$'ye normlarını, $p$'nin bir ızgarası üzerinde hesaplayın. Grafikte kırılmalar arayın.
