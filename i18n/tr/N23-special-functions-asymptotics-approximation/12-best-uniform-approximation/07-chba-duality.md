---
title: Dualite ve ortalama
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/07-chba-duality.md
source_hash: "89d84b36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir maksimum olarak uzaklık

$f$'nin $V$'ye uzaklığı $V$ üzerinde bir minimumdur. Aynı zamanda belirli ağırlıklar üzerinde bir maksimumdur. Her yaklaşım uzaklık için bir üst sınır, her ağırlık listesi bir alt sınır verir ve bunların en iyileri buluşur.

::: theorem thm:chba-duality (Dualite) {lean="none: Mathlib has no theorem on best uniform approximation; the proof comes with the Lean file of the volume"}
$V \subseteq C(K)$, boyutu $n \ge 1$ olan bir doğrusal uzay ve $f \notin V$ olmak üzere $f \in C(K)$ olsun. O zaman
$$ \operatorname{dist}(f, V) = \max \sum_{i=1}^k c_i \, f(x_i) . $$
Burada maksimum, $\sum_i |c_i| = 1$ ve her $v \in V$ için $\sum_i c_i v(x_i) = 0$ olan bütün $k \le n + 1$ tane $x_i \in K$ noktası ve $c_i$ gerçek sayısı seçimleri üzerinden alınır.
:::

::: proof
Böyle noktalar ve sayılar ve $u \in V$ için $\sum c_i f(x_i) = \sum c_i (f - u)(x_i) \le \lVert f - u \rVert$'dir. Demek ki bu toplamların her biri en çok uzaklık kadardır. Şimdi $p$ bir en iyi yaklaşım (@prop:chba-existence) ve $e = f - p$ olsun; @prop:chba-certificate içindeki noktaları ve $\lambda_i$ sayılarını alın. $c_i = \lambda_i \operatorname{sgn} e(x_i)$ ile $\sum |c_i| = 1$'dir ve @eq:chba-certificate gereğince
$$ \sum_i c_i f(x_i) = \sum_i c_i e(x_i) = \sum_i \lambda_i |e(x_i)| = \lVert e \rVert = \operatorname{dist}(f, V) . $$
:::

Fonksiyonel analizde, normlu bir uzayın bir noktasının bir alt uzaya uzaklığı, normu 1 olan ve alt uzay üzerinde sıfır olan bir fonksiyonelin alabileceği en büyük değerdir (@prop:hahn-distance). Teorem, burada en çok $n + 1$ nokta değerinin sonlu bir toplamının yeterli olduğunu söyler.

::: example ex:chba-chebyshev-weights (Chebyshev noktaları için ağırlıklar)
$N = n + 1$ ve $0 \le j \le N$ için $\eta_j = \cos \frac{j\pi}{N}$ olsun. $j = 0$ ve $j = N$ için yarısı alınan $(-1)^j$ ağırlıklarının $\mathcal{P}_n$ üzerinde 0 verdiğini ileri sürüyoruz. $0 \le k \le n$ olan $T_k$'lere bakmak yeter. $T_k$ için toplamın iki katı şudur:
$$ \sum_{j=-N+1}^{N} (-1)^j \cos \frac{jk\pi}{N} = \operatorname{Re} \sum_{j=-N+1}^N r^j , \qquad r = e^{i \pi (k + N)/N} . $$
$r^{2N} = 1$ ve $r \ne 1$ olduğundan, art arda gelen $2N$ kuvvetin toplamı 0'dır. Ağırlıkların mutlak değerlerinin toplamı $N$'dir. Demek ki her $f \in C[-1, 1]$ için
$$ E_n(f) \ge \frac{1}{n + 1} \Big| \tfrac12 f(\eta_0) - f(\eta_1) + f(\eta_2) - \dots + \tfrac12 (-1)^{n+1} f(\eta_{n+1}) \Big| . $$ {#eq:chba-chebyshev-bound}
$e^x$ ve $n = 2$ için noktalar $1$, $\frac12$, $-\frac12$, $-1$'dir ve sınır $\frac13 \big( \sinh 1 - 2 \sinh \frac12 \big) = 0.0443369$'dur. Uzaklık $0.0450174$'tür.
:::

## Ortalama anlamında en iyi yaklaşım

Hatanın küçük bir küme üzerinde büyük olmasında sakınca yoksa, hata mutlak değerinin integraliyle ölçülür. $f \in L^1[-1, 1]$ için $\lVert f \rVert_1 = \int_{-1}^1 |f(x)| \, dx$ olsun. Bu normdaki bir en iyi yaklaşıma *ortalama anlamında* en iyi yaklaşım denir. Ölçütün biçimi Kolmogorov ölçütününkiyle aynıdır; ekstrem noktaların yerinde bir integral vardır.

::: theorem thm:chba-mean (Ortalama anlamında en iyi yaklaşım) {lean="none: Mathlib has no criterion for best approximation in the space L1; the proof comes with the Lean file of the volume"}
$V$, $L^1[-1, 1]$'in bir doğrusal alt uzayı, $f \in L^1[-1, 1]$ ve $p \in V$ olsun. Her $u \in V$ için $\lVert f - p \rVert_1 \le \lVert f - u \rVert_1$ ancak ve ancak şu koşul sağlanıyorsa geçerlidir:
$$ \Big| \int_{-1}^1 q \, \operatorname{sgn}(f - p) \, dx \Big| \le \int_{\{f = p\}} |q| \, dx \qquad \text{şunların hepsi için: } q \in V . $$ {#eq:chba-mean}
:::

::: proof
$e = f - p$, $Z = \{ e = 0 \}$ ve $q \in V$ için şöyle olsun:
$$ D(q) = - \int_{-1}^1 q \operatorname{sgn} e \, dx + \int_Z |q| \, dx . $$
$D(-q)$'nun birinci terimi zıt işaretli olduğundan, @eq:chba-mean her $q \in V$ için $D(q) \ge 0$ olduğunu söyler.

Bunu varsayalım ve $u \in V$ ve $q = u - p$ olsun. $Z$ dışında $|e - q| \ge (e - q) \operatorname{sgn} e = |e| - q \operatorname{sgn} e$, $Z$ üzerinde ise $|e - q| = |q|$'dur. Demek ki $\lVert f - u \rVert_1 = \lVert e - q \rVert_1 \ge \lVert e \rVert_1 + D(q) \ge \lVert e \rVert_1$'dir.

Tersine, $p$ en iyisi ve $q \in V$ olsun. $0 < t \le 1$ için $\frac{|e - tq| - |e|}{t}$ fark bölümünün mutlak değeri en çok $|q|$'dur. $t \to 0$ iken bu fark bölümü $Z$ dışında $-q \operatorname{sgn} e$'ye, $Z$ üzerinde $|q|$'ya yakınsar. Baskın yakınsaklık (@thm:mct-dominated) gereğince
$$ 0 \le \frac{\lVert e - tq \rVert_1 - \lVert e \rVert_1}{t} \to D(q) \qquad (t \to 0+) . $$
:::

$f = p$ yalnızca ölçüsü 0 olan bir küme üzerinde geçerliyse, koşul her $q \in V$ için $\int q \operatorname{sgn}(f - p) \, dx = 0$'dır. Bu yalnızca $f - p$'nin işaret değiştirdiği yerlere bağlıdır, $f - p$'nin büyüklüğüne bağlı değildir. Polinomlar için, bu yerlerin birçok $f$ fonksiyonu için aynı anda uygun olan bir seçimi vardır: $U_{n+1}$'in sıfırları. Bunlar $1 \le k \le n + 1$ için $x_k = \cos \frac{k\pi}{n + 2}$'dir, çünkü $U_{n+1}(\cos \theta) = \frac{\sin (n+2)\theta}{\sin \theta}$'dır.

::: corollary cor:chba-canonical ($U_{n+1}$'in sıfırlarında interpolasyon) {lean="none: Mathlib has the zeros of the Chebyshev polynomials of the second kind, but no criterion for best approximation in the space L1"}
$n \ge 0$ olsun.

1. Derecesi en çok $n$ olan her $q$ polinomu için $\int_{-1}^1 q \, \operatorname{sgn} U_{n+1} \, dx = 0$'dır.
2. $f \in C[-1, 1]$ ve $p \in \mathcal{P}_n$ olsun. $f - p$, $(-1, 1)$ içinde $U_{n+1}$'in sıfırlarında 0 ise, başka hiçbir yerde 0 değilse ve bu sıfırların her birinde işaret değiştiriyorsa, $p$, $f$'ye ortalama anlamında bir en iyi yaklaşımdır ve
$$ \lVert f - p \rVert_1 = \Big| \int_{-1}^1 f \, \operatorname{sgn} U_{n+1} \, dx \Big| . $$ {#eq:chba-mean-error}
3. $f \in C[-1, 1]$'in $(-1, 1)$ içinde $n + 1$ türevi varsa ve $f^{(n+1)}$'in orada hiç sıfırı yoksa, $1 \le k \le n + 1$ için $p(x_k) = f(x_k)$ olan $p \in \mathcal{P}_n$ polinomu 2'deki koşulu sağlar.
:::

::: proof
*Madde 1.* $N = n + 2$ ve $x = \cos \theta$ olsun. İntegral, $S(\theta) = \operatorname{sgn} \sin N\theta$ ile $\int_0^\pi q(\cos \theta) \sin \theta \, S(\theta) \, d\theta$'dır. $2 \cos m\theta \sin \theta = \sin (m+1)\theta - \sin (m-1)\theta$ olduğundan, $q(\cos \theta) \sin \theta$ fonksiyonu, $1 \le j \le n + 1 = N - 1$ olan $\sin j\theta$'ların bir doğrusal bileşimidir. $\sin j\theta \, S(\theta)$ fonksiyonları çift fonksiyondur, dolayısıyla $0 < j < N$ için $I_j = \int_{-\pi}^\pi e^{ij\theta} S(\theta) \, d\theta$'nın 0 olduğunu göstermek yeter. $\theta$'yı $\frac\pi N$ kadar kaydırırız. $S(\theta + \frac\pi N) = - S(\theta)$ olduğundan ve bütün fonksiyonların periyodu $2\pi$ olduğundan $I_j = - e^{ij\pi/N} I_j$ elde ederiz. Çarpan 1 değildir, çünkü $0 < \frac{j\pi}{N} < \pi$'dir. Demek ki $I_j = 0$'dır.

*Madde 2.* Sonlu bir küme dışında $\operatorname{sgn}(f - p) = \sigma \operatorname{sgn} U_{n+1}$ olan bir $\sigma$ işareti vardır. 1. madde gereğince @eq:chba-mean koşulunun sol tarafı her $q \in \mathcal{P}_n$ için 0'dır. Demek ki $p$ en iyisidir. Ayrıca $\lVert f - p \rVert_1 = \sigma \int (f - p) \operatorname{sgn} U_{n+1} \, dx$'tir ve 1. madde gereğince $p$'li terim 0'dır.

*Madde 3.* $e = f - p$ fonksiyonunun $n + 1$ tane $x_k$ sıfırı vardır. $(-1, 1)$ içinde bir sıfırı daha olsaydı, Rolle teoremi gereğince $e'$'nün en az $n + 1$, $e''$'nün en az $n$ sıfırı olurdu, böyle sürerek $e^{(n+1)} = f^{(n+1)}$'in de en az bir sıfırı olurdu. $e$ bir $x_k$'de işaret değiştirmeseydi $e'(x_k) = 0$ olurdu ve $e'$'nün bu sıfırı ile $x_k$'ler arasında $n$ sıfırı daha olurdu. Bu aynı çelişkiyi verir.
:::

@fig:chba-mean, $n = 3$ durumunu gösteriyor.

::: figure fig:chba-mean {fig=n23-chba-mean width=1}
$n = 3$ için ortalama anlamında en iyi yaklaşım. (a) $U_4$ polinomu (düz) ve işareti (kesikli). İşaretin üçüncü dereceden bir polinomla çarpımının integrali 0'dır. (b) $x^4$ fonksiyonu (düz) ve onun için üçüncü dereceden en iyi polinom $\frac{12 x^2 - 1}{16}$ (kesikli). $U_4$'ün dört sıfırında, $\pm 0.3090$ ve $\pm 0.8090$'da buluşurlar ve fark orada işaret değiştirir.
:::

::: example ex:chba-mean-line ($e^x$ için ortalama anlamında en iyi doğru)
$n = 1$ için $U_2 = 4x^2 - 1$'in sıfırları $\pm \frac12$'dir ve $f'' = e^x$'in hiç sıfırı yoktur. Demek ki ortalama anlamında en iyi doğru, grafiği $\pm \frac12$'de keser. Bu doğru şudur:
$$ p(x) = \cosh \tfrac12 + 2x \sinh \tfrac12 = 1.127626 + 1.042191 \, x . $$
@eq:chba-mean-error gereğince ortalama anlamındaki hatası $\int_{1/2}^1 e^x \, dx + \int_{-1}^{-1/2} e^x \, dx - \int_{-1/2}^{1/2} e^x \, dx = 2 \sinh 1 - 4 \sinh \frac12 = 0.266021$'dir. @sec:chba-opening kısmındaki doğrunun ortalama anlamındaki hatası $0.338024$'tür. Maksimum normu için durum tersinedir. Orada ortalama anlamında en iyi doğrunun hatası $x = 1$'de $0.548465$'tir, en iyi hata ise $0.278802$'dir.
:::

::: pitfall pit:chba-mean-points (Noktalar $f$'ye bağlı değildir, ama teoremin bir koşulu vardır)
$U_{n+1}$'in sıfırlarında interpolasyon bir doğrusal dönüşümdür ve değişim yönteminden çok daha basittir. Ama @cor:chba-canonical, bunun ortalama anlamında en iyi yaklaşımı verdiğini yalnızca hatası bu noktalarda işaret değiştiren ve başka hiçbir yerde işaret değiştirmeyen fonksiyonlar için gösterir. Başka fonksiyonlar için bu geçerli olmayabilir. $f = |x|$ ve $n = 1$ için $\pm \frac12$'deki interpolasyon $\frac12$ sabitini verir ve hata yalnızca bu iki noktada işaret değiştirir. Demek ki en iyisidir. $n = 2$ için $U_3$'ün sıfırları $0$ ve $\pm \frac{1}{\sqrt 2}$'dir. İnterpolasyon polinomu $\sqrt2 \, x^2$'dir ve hata 0'da işaret değiştirmez. Demek ki @cor:chba-canonical bunun hakkında hiçbir şey söylemez.
:::

::: check chk:chba-duality
1. $E_0(f)$'yi @thm:chba-duality içindeki maksimum olarak yazın. Hangi noktalar ve hangi $c_i$ sayıları ortaya çıkar?
2. Kesin artan bir $f \in C[-1, 1]$ için ortalama anlamında en iyi sabiti @thm:chba-mean yardımıyla bulun.
3. $[-1, 1]$ üzerinde $x^3$'e ortalama anlamında en iyi yaklaşım, derecesi en çok 2 olan hangi polinomdur?
:::
