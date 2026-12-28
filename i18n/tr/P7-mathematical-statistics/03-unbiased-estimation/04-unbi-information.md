---
title: Bilgi matrisi
source: content/P7-mathematical-statistics/03-unbiased-estimation/04-unbi-information.md
source_hash: "ac537a0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P2, [[fisher-information|Fisher bilgisini]] tek bir gerçek parametre için tanımlar. Burada bütün cilt için geçerli olacak koşulları belirliyoruz.

## Koşullar

::: definition def:unbi-regular (Bilgi koşulları)
$\Theta \subseteq \mathbb{R}^k$ açık ve $\{P_\theta : \theta \in \Theta\}$, $\mathcal{X}$ üzerindeki σ-sonlu bir $\mu$ ölçüsüne göre $p_\theta$ yoğunlukları olan bir model olsun. Model şu üç koşulu sağlıyorsa *bilgi koşullarını* sağlar:

1. öyle ölçülebilir bir $\mathcal{X}_0$ kümesi vardır ki her $\theta$ için $p_\theta(x)$ yoğunluğu $x \in \mathcal{X}_0$ için pozitif, $x \notin \mathcal{X}_0$ için $0$'dır;
2. her $x \in \mathcal{X}_0$ için $\theta \mapsto p_\theta(x)$ fonksiyonu sürekli türevlenebilirdir;
3. [[score-function|skor]], $x \in \mathcal{X}_0$ için $s_\theta(x) = \nabla_\theta \ln p_\theta(x)$ ve başka yerlerde $s_\theta(x) = 0$ olmak üzere, *bilgi matrisi*
$$ I(\theta) = E_\theta \, s_\theta(X) \, s_\theta(X)^{\mathsf T} $$ {#eq:unbi-information}
sonludur ve elemanları $\theta$'nın sürekli fonksiyonlarıdır.
:::

Kısmi türevler fark bölümlerinin limitleridir, bu yüzden $x$'e göre ölçülebilirdir. $x$'e göre ölçülebilir ve $\theta$'ya göre sürekli olan bir fonksiyon, küçük küpler üzerinde $\theta$'ya göre sabit olan fonksiyonların limitidir. Demek ki $p_\theta(x)$ ve $s_\theta(x)$, Fubini teoreminin gerektirdiği gibi, $(x, \theta)$'ya göre ölçülebilirdir. Bütün $P_\theta$'ların sıfır kümeleri aynıdır.

$(0, \theta)$ üzerindeki düzgün dağılımlar 1. koşulu sağlamaz. Yoğunluğu $\frac12 e^{-\lvert x - \theta \rvert}$ olan dağılımlar 2. koşulu sağlamaz. O zaman başka araçlar gerekir (@sec:unbi-hcr ve Bölüm 10).

## Türevler integralin içine girer

$p_\theta$'nın türevlerine baskın olan integrallenebilir bir fonksiyona ihtiyacımız yoktur, çünkü $I(\theta)$'nın sürekliliği yeter. $L^2(\mu)$ içinde uzunluğu $1$ olan $r_\theta = \sqrt{p_\theta}$ fonksiyonuyla çalışıyoruz. Onun $\theta$'ya göre gradyanı şudur:
$$ \dot r_\theta = \tfrac12 s_\theta \sqrt{p_\theta} , \qquad \int \lvert \dot r_\theta \rvert^2 \, d\mu = \tfrac14 \operatorname{tr} I(\theta) . $$ {#eq:unbi-root}
Sıradaki lemmada $\lVert f \rVert$, değerleri $\mathbb{R}^k$ içinde olan $f$ fonksiyonları için de, $\lvert f \rvert$'nin $L^2(\mu)$ içindeki normudur.

::: lemma lem:unbi-interchange (Bir ortalamanın türevi) {lean="none: Mathlib has no differentiable statistical models"}
Model bilgi koşullarını sağlasın.

1. $\theta \mapsto \dot r_\theta$ dönüşümü $L^2(\mu)$ içinde süreklidir: $\theta' \to \theta$ iken $\lVert \dot r_{\theta'} - \dot r_\theta \rVert \to 0$ olur.
2. $\theta \mapsto r_\theta$ dönüşümü $L^2(\mu)$ içinde türevlenebilirdir ve türevi $\dot r_\theta$'dır: $h \to 0$ iken $\lVert r_{\theta + h} - r_\theta - h^{\mathsf T} \dot r_\theta \rVert = o(\lvert h \rvert)$ olur.
3. $U \subseteq \Theta$ açık, $T$ ise $E_\theta T^2$'si $\theta \in U$ için sınırlı olan gerçek değerli bir istatistik olsun. O zaman $\psi(\theta) = E_\theta T$, $U$ üzerinde sürekli türevlenebilirdir ve şu geçerlidir:
$$ \nabla \psi(\theta) = E_\theta ( T s_\theta ) . $$ {#eq:unbi-interchange}
4. Her $\theta \in \Theta$ için $E_\theta \, s_\theta = 0$'dır.
:::

::: proof
*Madde 1.* $\theta_j \to \theta$ olsun ve $a_j = \dot r_{\theta_j}$ ile $a = \dot r_\theta$ yazın. Her noktada $a_j \to a$ olur. 3. koşul ve @eq:unbi-root gereğince $\int \lvert a_j \rvert^2 \, d\mu \to \int \lvert a \rvert^2 \, d\mu$ da geçerlidir. $2 \lvert a_j \rvert^2 + 2 \lvert a \rvert^2 - \lvert a_j - a \rvert^2$ fonksiyonları negatif değildir ve $4 \lvert a \rvert^2$'ye yakınsar. Fatou lemması gereğince
$$ 4 \int \lvert a \rvert^2 \, d\mu \le 4 \int \lvert a \rvert^2 \, d\mu - \limsup_j \int \lvert a_j - a \rvert^2 \, d\mu . $$
Demek ki üst limit $0$'dır.

*Madde 2.* $h$ o kadar küçük olsun ki $\theta$ merkezli ve $\lvert h \rvert$ yarıçaplı kapalı yuvar $\Theta$'nın içinde kalsın. $x \in \mathcal{X}_0$ için $t \mapsto r_{\theta + th}(x)$ fonksiyonu $[0, 1]$ üzerinde sürekli türevlenebilirdir, çünkü orada $p > 0$'dır. Demek ki $r_{\theta + h} - r_\theta - h^{\mathsf T} \dot r_\theta = \int_0^1 h^{\mathsf T} (\dot r_{\theta + th} - \dot r_\theta) \, dt$ olur. $t$ üzerindeki integral için Cauchy-Schwarz eşitsizliği ve @thm:fub-tonelli gereğince
$$ \lVert r_{\theta + h} - r_\theta - h^{\mathsf T} \dot r_\theta \rVert^2 \le \lvert h \rvert^2 \int_0^1 \lVert \dot r_{\theta + th} - \dot r_\theta \rVert^2 \, dt . $$
Madde 1 gereğince integral $0$'a yakınsar.

*Madde 3.* $U$ üzerinde $E_\theta T^2 \le C$ olsun; demek ki $\lVert T r_\theta \rVert \le \sqrt C$'dir. Önce, sabit bir $b \in L^2(\mu)$ ve $U$ içinde $\theta' \to \theta$ için şunu gösteriyoruz:
$$ \int T \, r_{\theta'} \, b \, d\mu \to \int T \, r_\theta \, b \, d\mu . $$ {#eq:unbi-weak}
$T$'yi $K > 0$ değerinde kesin. İntegrallerin $\lvert T \rvert \le K$ olan parçası yakınsar, çünkü madde 2 gereğince $\lVert r_{\theta'} - r_\theta \rVert \to 0$ olur. $\lvert T \rvert > K$ olan parça $\theta'$ için de $\theta$ için de en çok $\sqrt C \, \lVert b \, \mathbf{1}\{\lvert T \rvert > K\} \rVert$'dir. Baskın yakınsaklık gereğince bu, büyük $K$ için küçüktür.

$h \to 0$ olsun. $p_{\theta + h} - p_\theta = (r_{\theta + h} + r_\theta)(r_{\theta + h} - r_\theta)$ olduğundan madde 2 şunu verir:
$$ \psi(\theta + h) - \psi(\theta) = \int T (r_{\theta + h} + r_\theta) \, h^{\mathsf T} \dot r_\theta \, d\mu + o(\lvert h \rvert) , $$
burada hata en çok, madde 2'deki normun $2 \sqrt C$ katıdır. $b$ yerine $\dot r_\theta$'nın bileşenleri alınınca @eq:unbi-weak gereğince integral $2 \int T r_\theta \, h^{\mathsf T} \dot r_\theta \, d\mu + o(\lvert h \rvert) = h^{\mathsf T} E_\theta(T s_\theta) + o(\lvert h \rvert)$ olur. Demek ki $\psi$ türevlenebilirdir ve gradyanı @eq:unbi-interchange ile verilir.

Gradyan süreklidir. $\theta' \to \theta$ olsun. O zaman $E_{\theta'}(T s_{\theta'}) = 2 \int T r_{\theta'} \dot r_{\theta'} \, d\mu$ ile $2 \int T r_{\theta'} \dot r_\theta \, d\mu$ arasındaki fark en çok $2 \sqrt C \, \lVert \dot r_{\theta'} - \dot r_\theta \rVert \to 0$'dır ve ikinci integrale @eq:unbi-weak uygulanır.

*Madde 4.* Madde 3'te $T = 1$ alın. $\psi = 1$ sabitinin gradyanı $0$'dır.
:::

Demek ki $I(\theta) = \operatorname{Cov}_\theta(s_\theta)$'dır ve bu matris pozitif yarı tanımlıdır.

::: example ex:unbi-expfam-information (Üstel aileler)
@def:smod-exponential içindeki gibi $p_\eta(x) = e^{\langle \eta, T(x) \rangle - A(\eta)} h(x)$ ve $\eta$ açık bir $\Theta \subseteq \Xi$ kümesinde olsun. Bütün yoğunluklar $\{h > 0\}$ üzerinde pozitiftir. @thm:smod-cumulants gereğince skor $T - \nabla A(\eta) = T - E_\eta T$'dir ve
$$ I(\eta) = \operatorname{Cov}_\eta T = \nabla^2 A(\eta) $$ {#eq:unbi-expfam-information}
süreklidir. Demek ki bilgi koşulları sağlanır.
:::

## Bilgi için kurallar

::: proposition prop:unbi-information-rules (Toplamlar ve yeni parametreler) {lean="none: Mathlib has no Fisher information"}
1. $Y$ ve $Z$ her $\theta \in \Theta$ altında bağımsız olsun ve modelleri bilgi koşullarını sağlasın. O zaman $(Y, Z)$'nin modeli de bu koşulları sağlar; skoru iki skorun, bilgisi iki matrisin toplamıdır. Büyüklüğü $n$ olan bir örneklemin bilgisi, tek bir gözlemin bilgisinin $n$ katıdır.
2. $\{P_\theta\}$ modeli bilgi koşullarını sağlasın, $\Lambda \subseteq \mathbb{R}^l$ açık ve $g \colon \Lambda \to \Theta$ sürekli türevlenebilir olsun. O zaman $\{P_{g(\lambda)} : \lambda \in \Lambda\}$ modeli de bu koşulları sağlar; skoru $\dot g(\lambda)^{\mathsf T} s_{g(\lambda)}$, bilgisi ise şudur:
$$ \dot g(\lambda)^{\mathsf T} \, I(g(\lambda)) \, \dot g(\lambda) . $$ {#eq:unbi-reparametrize}
:::

::: proof
*Madde 1.* Çarpım ölçüsüne göre yoğunluk bir çarpımdır; bu yoğunluk 1. koşuldaki iki kümenin çarpımı üzerinde pozitif, dışında $0$'dır ve logaritması bir toplamdır. İki skor bağımsızdır ve @lem:unbi-interchange gereğince ortalamaları $0$'dır, bu yüzden bilginin karışık terimleri $0$'dır. Bir örneklem için bunu $n - 1$ kez tekrarlayın.

*Madde 2.* Zincir kuralı gereğince $\ln p_{g(\lambda)}(x)$'in $\lambda$'ya göre gradyanı $\dot g(\lambda)^{\mathsf T} s_{g(\lambda)}(x)$'tir ve $\lambda$'ya göre süreklidir. Bunun kare matrisinin ortalaması @eq:unbi-reparametrize matrisidir ve bu matris süreklidir.
:::

$g$ dönüşümünün birebir olması gerekmez ve $l$, $k$'den farklı olabilir.

Bir Poisson sayımı için $\eta = \ln \lambda$ hakkındaki bilgi, varyans olan $\lambda$'dır. Demek ki $\lambda$ hakkındaki bilgi $\lambda \cdot \frac{1}{\lambda^2} = \frac1\lambda$'dır.

## Bir istatistikteki bilgi

Bir $T$ istatistiğinin dağılımlarının her noktada türevi olan yoğunlukları bulunmayabilir, bu yüzden onun skorunu ortalamalar üzerinden tanımlıyoruz.

::: definition def:unbi-statistic-score (Bir istatistiğin skoru)
Model bilgi koşullarını sağlasın ve $T \colon \mathcal{X} \to \mathcal{T}$ bir istatistik olsun. $T$'nin $\theta$ noktasındaki bir *skoru*, $E_\theta \lvert v(T) \rvert^2 < \infty$ olan ve şu koşulu sağlayan ölçülebilir bir $v \colon \mathcal{T} \to \mathbb{R}^k$ fonksiyonudur: her sınırlı ölçülebilir $g \colon \mathcal{T} \to \mathbb{R}$ için $\theta' \mapsto E_{\theta'} \, g(T)$ fonksiyonunun $\theta$ noktasındaki gradyanı $E_\theta ( g(T) \, v(T) )$'dir. $T$'deki *bilgi* $I_T(\theta) = E_\theta \, v(T) \, v(T)^{\mathsf T}$'dir.
:::

$T$'nin $\theta$ noktasındaki iki skoru hemen hemen kesin olarak aynıdır: $u$ farkları ise $g = \operatorname{sign} u_i$ seçimi $E_\theta \lvert u_i(T) \rvert = 0$ verir. $T$'nin dağılımları $q_\theta$ yoğunluklarıyla bilgi koşullarını sağlıyorsa, @lem:unbi-interchange lemmasının 3. maddesi gereğince $\nabla_\theta \ln q_\theta$, $T$'nin bir skorudur.

::: theorem thm:unbi-information-loss (Bir istatistikte veridekinden çok bilgi yoktur) {lean="none: Mathlib has no Fisher information"}
Model bilgi koşullarını sağlasın ve $T$ bir istatistik olsun. $v_\theta$, $v_\theta(T) = E_\theta(s_\theta \mid T)$ olan ölçülebilir bir fonksiyon olsun.

1. $v_\theta$, $T$'nin $\theta$ noktasındaki bir skorudur.
2. $I(\theta) - I_T(\theta) = E_\theta \operatorname{Cov}_\theta(s_\theta \mid T) \ge 0$.
3. $I_T(\theta) = I(\theta)$ ancak ve ancak $P_\theta$ altında hemen hemen kesin olarak $s_\theta = v_\theta(T)$ ise geçerlidir. $T$ yeterliyse bu her $\theta$ için geçerlidir.
:::

::: proof
1. Jensen eşitsizliği (@lem:dcsn-jensen) gereğince $E_\theta \lvert v_\theta(T) \rvert^2 \le E_\theta \lvert s_\theta \rvert^2 < \infty$'dur. $g$ sınırlı olsun. @lem:unbi-interchange gereğince $E_\theta \, g(T)$'nin gradyanı $E_\theta(g(T) s_\theta)$'dır ve @thm:cexp-properties gereğince bu $E_\theta(g(T) v_\theta(T))$'dir.
2. $w = s_\theta - v_\theta(T)$ olsun. $T$ verildiğinde koşullu ortalaması $0$'dır, bu yüzden $E_\theta \, w \, v_\theta(T)^{\mathsf T} = 0$ olur. Buradan $I(\theta) = I_T(\theta) + E_\theta \, w w^{\mathsf T}$ çıkar ve $E_\theta(w w^{\mathsf T} \mid T) = \operatorname{Cov}_\theta(s_\theta \mid T)$'dir.
3. Farkın izi $E_\theta \lvert w \rvert^2$'dir ve bu ancak ve ancak hemen hemen kesin olarak $w = 0$ ise $0$'dır. $T$ yeterli, $f$ de $\mathcal{X}$ üzerinde sınırlı bir fonksiyon olsun. O zaman bütün $\theta$'lar için $\eta(T) = E_\theta(f \mid T)$ olan, $\theta$'ya bağlı olmayan sınırlı bir $\eta$ vardır, bu yüzden $E_\theta f = E_\theta \, \eta(T)$ olur. İki tarafın gradyanlarını alın:
$$ E_\theta(f s_\theta) = E_\theta ( \eta(T) \, v_\theta(T) ) = E_\theta ( f \, v_\theta(T) ) . $$
$f$ keyfi olduğundan $P_\theta$ altında hemen hemen kesin olarak $s_\theta = v_\theta(T)$ olur.
:::

Tersine, $\Theta$ bağlantılıysa ve her yerde $I_T = I$ ise $T$ yeterlidir (@exr:unbi-same-information).

::: check chk:unbi-information
1. Bir paranın $n$ atışındaki, $p$ olasılığı hakkındaki ve $\ln \frac{p}{1 - p}$ hakkındaki bilgiyi hesaplayın.
2. $(0, \theta)$ üzerindeki düzgün dağılım için $\frac{\partial}{\partial \theta} \ln p_\theta$'nın ortalamasını hesaplayın. @lem:unbi-interchange lemmasının hangi maddesi geçerli olmaz?
3. $X$'in dağılımı $N(\theta, 1)$ olsun. $X$'in işareti $T$ için $I_T(0)$'ı bulun.
:::
