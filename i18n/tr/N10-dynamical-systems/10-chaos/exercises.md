---
title: Alıştırmalar
source: content/N10-dynamical-systems/10-chaos/exercises.md
source_hash: "d220be41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:chao-tripling-exponent {level=1}
Çember üzerinde $E(x) = 3x \bmod 1$ olsun.

1. Her noktanın Lyapunov üssünün $\log 3$ olduğunu gösterin.
2. @ex:chao-doubling-entropy örneğini uyarlayarak $h(E) = \log 3$ olduğunu gösterin.
:::

::: exercise exr:chao-rotation-entropy {level=1}
1. $[0, 1]$ üzerinde $f(x) = x/2$ dönüşümü için $d_n = d$ olduğunu gösterin ve $h(f) = 0$ sonucunu çıkarın.
2. Kompakt bir metrik uzayın, her $x, y$ için $d(f(x), f(y)) \le d(x, y)$ koşulunu sağlayan bir $f$ dönüşümünün $h(f) = 0$ olduğunu gösterin.
:::

::: exercise exr:chao-identity {level=1}
Her dönüşüm için @def:chao-devaney içindeki üç koşuldan hangileri sağlanır?

1. $[0, 1]$ aralığının birim dönüşümü.
2. Çemberin $R_{1/3}$ dönmesi.
3. $\mathbb{R}$ üzerinde $x \mapsto 2x$ dönüşümü.
:::

::: exercise exr:chao-exponent-periodic {level=1}
1. Çadır dönüşümünün ve $L(x) = 4x(1 - x)$ dönüşümünün her sabit noktasının Lyapunov üssünü bulun.
2. $\mu = 3.2$ olsun. $p_\mu$ sabit noktasının üssünü bulun ve noktanın çekip çekmediğini söyleyin.
3. $f_\mu$ dönüşümünün $\frac12$ dönüm noktasını içeren bir süperkararlı çevrimin, @eq:chao-mean-log anlamında üssünün $-\infty$ olduğunu gösterin.
:::

::: exercise exr:chao-doubling-devaney {level=2}
$D$, çember üzerindeki ikiye katlama dönüşümü olsun.

1. $D^n$ dönüşümünün her $[j 2^{-n}, (j + 1) 2^{-n}]$ yayını çemberin tamamı üzerine gönderdiğini gösterin.
2. $D$ dönüşümünün topolojik geçişli olduğunu ve @prop:orb-doubling-periodic ile $D$ dönüşümünün Devaney anlamında kaotik olduğunu çıkarın.
3. $D$ için başlangıç koşullarına hassas bağımlılık tanımında işe yarayan bir $\delta$ bulun.
:::

::: exercise exr:chao-tent-laps {level=2}
1. Çadır dönüşümü için $\ell(T^n) = 2^n$ olduğunu gösterin.
2. $f$, $c$ dönüm noktalı ve $f(c) \le c$ koşulunu sağlayan tek tepeli bir dönüşüm olsun. Her $n$ için $\ell(f^n) = 2$ olduğunu gösterin ve $h(f) = 0$ sonucunu çıkarın. Bu durum $f_\mu$ için hangi $\mu$ değerlerinde geçerlidir?
3. @alg:chao-laps algoritmasını $f_4$ için üç adım boyunca elle çalıştırın.
:::

::: exercise exr:chao-two-cycle-exponent {level=2}
$3 < \mu < 1 + \sqrt6$ için lojistik dönüşümün çarpanı $5 - (\mu - 1)^2$ olan çeken bir $2$-çevrimi vardır (@prop:logi-two-cycle).

1. Bu çevrimin Lyapunov üssünün $\frac12 \log |4 + 2\mu - \mu^2|$ olduğunu gösterin.
2. Üssün $0$ olduğu parametreleri ve $-\infty$ olduğu parametreyi bulun.
3. @fig:chao-lyapunov-logistic ile karşılaştırın.
:::

::: exercise exr:chao-middle-half {level=2}
$[0, 1]$ aralığının açık orta yarısını silin, $[0, \frac14]$ ve $[\frac34, 1]$ parçalarını tutun ve işlemi her parçada tekrarlayın. $C_{1/4}$, tüm aşamaların kesişimi olsun.

1. $C_{1/4}$ kümesinin $f_1(x) = x/4$ ve $f_2(x) = x/4 + \frac34$ dönüşümlerinin çekicisi olduğunu gösterin.
2. @prop:chao-box-cantor önermesini uyarlayarak $\dim_B C_{1/4} = \frac12$ olduğunu gösterin.
:::

::: exercise exr:chao-kaplan-yorke {level=2}
1. Kedi dönüşümünün, Hénon dönüşümünün ve Lorenz sisteminin @sec:chao-lyapunov içinde verilen üsleri için $D_{KY}$ değerini hesaplayın.
2. @eq:chao-kaplan-yorke içinde $j \le D_{KY} < j + 1$ olduğunu gösterin.
3. Düzlemin bir dönüşümünün $\lambda_1 > 0 > \lambda_2$ ve $\lambda_1 + \lambda_2 < 0$ koşullarını sağlayan üsleri olsun. $1 < D_{KY} < 2$ olduğunu gösterin. $\lambda_1 + \lambda_2 < 0$ koşulu alanlar hakkında ne söyler?
:::

::: exercise exr:chao-henon-basics {level=2}
$H$, @eq:chao-henon ile verilen ve $b \ne 0$ olan Hénon dönüşümü olsun.

1. $H$ dönüşümünün, tersi $(x, y) \mapsto (y/b, \, x - 1 + a y^2/b^2)$ olan, düzlemin birebir örten bir dönüşümü olduğunu gösterin.
2. Her yerde $\det DH = -b$ olduğunu gösterin ve üsleri olan her yörünge için $\lambda_1 + \lambda_2 = \log |b|$ sonucunu çıkarın.
3. $a = 1.4$ ve $b = 0.3$ için $H$ dönüşümünün sabit noktalarını bulun.
:::

::: exercise exr:chao-lyapunov-compute {level=2 compute=true}
`chaos` paketinin `Lyapunov`, `LyapunovFlow` ve `KaplanYorke` fonksiyonlarını kullanın (@alg:chao-lyapunov).

1. Hénon dönüşümünün üslerini $n = 10^3, 10^4, 10^5, 10^6$ adım için hesaplayın. Ne kadar hızlı dengeleniyorlar ve $\lambda_1 + \lambda_2$ değeri $\log 0.3$ değerine ne kadar yakın?
2. Lorenz sisteminin üslerini $h = 0.01$ ve $0.005$ adımlarıyla, $1000$ ve $4000$ zamanları için hesaplayın. Hangi basamaklar kararlıdır?
3. Her ikisi için $D_{KY}$ değerini hesaplayın ve Hénon dönüşümü için bulduğunuz değeri @fig:chao-box-counting içindeki kutu sayımıyla karşılaştırın.
:::

::: exercise exr:chao-lean {level=2 lean=true}
Lean'de $\mathbb{R}$ üzerindeki $x \mapsto 2x$ dönüşümünü `def dbl (x : ℝ) : ℝ := 2 * x` ile tanımlayın. `HasDerivAt.iterate` ile $n$-inci yinelemenin $0$ sabit noktasındaki türevinin $2^n$ olduğunu, yani `HasDerivAt dbl^[n] (2 ^ n) 0` ifadesini ispatlayın. Sonra `dbl^[n] = fun x => 2 ^ n * x` eşitliğini ispatlayın ve aynı türevin her noktada geçerli olduğunu çıkarın. Böylece Lyapunov üssü her yerde $\log 2$ olur.
:::

::: exercise exr:chao-banks-finite {level=3}
1. $X$, ayrık metrikli sonlu bir küme olsun ve $f$ onu tek bir çevrim hâlinde permüte etsin. $f$ dönüşümünün geçişli olduğunu ve periyodik noktalarının yoğun olduğunu, ama başlangıç koşullarına hassas bağımlılığının bulunmadığını gösterin. @thm:chao-banks ispatının hangi adımı bozulur?
2. $(0, \infty)$ üzerinde $x \mapsto 2x$ dönüşümünün başlangıç koşullarına hassas bağımlılığı olduğunu ve bu dönüşümün $\mathbb{R}$ üzerinde hassas bağımlılığı olmayan bir dönüşümle eşlenik olduğunu gösterin.
3. Kompakt metrik uzayların dönüşümleri arasındaki bir eşlenikliğin hassas bağımlılığı koruduğunu gösterin.
:::

::: exercise exr:chao-entropy-power {level=3}
1. $(a_n)$, $a_{m+n} \le a_m + a_n$ koşulunu sağlayan gerçek sayılar olsun. $a_n/n \to \inf_n a_n/n$ olduğunu gösterin; bu infimum $-\infty$ olabilir.
2. $f$, kompakt bir metrik uzayın sürekli bir dönüşümü ve $k \ge 1$ olsun. $h(f^k) = k \, h(f)$ olduğunu gösterin.
3. Lojistik $f_\mu$ dönüşümü için $h(f_\mu^2) = 2 h(f_\mu)$ olduğunu çıkarın ve $h(L^3)$ değerini bulun.
:::

::: exercise exr:chao-doubling-shadowing {level=3}
$D$, çember üzerindeki ikiye katlama dönüşümü olsun.

1. $(y_k)_{0 \le k \le N}$, $\delta < \frac18$ olan bir $\delta$-sözde yörünge olsun. $|e_k| \le \delta$ olmak üzere $\tilde y_{k+1} = 2 \tilde y_k + e_k$ yazın ve $u_k = \sum_{j \ge 0} 2^{-(j+1)} e_{k+j}$ ifadesinin, onu $\delta$-gölgeleyen $\tilde y_k + u_k$ gerçek yörüngesini verdiğini gösterin.
2. Sonlu bir sözde yörünge için gölgeleyen yörüngenin neden tek olmak zorunda olmadığını, $\delta$ küçükken $k \ge 0$ ile indislenen bir sözde yörünge için ise neden tek olduğunu açıklayın.
3. Bir program $D$ dönüşümünü ikili kayan noktalı sayılarla hesaplıyor. Program neyi hesaplar ve onu hangi gerçek yörünge gölgeler?
:::

::: exercise exr:chao-entropy-factor {level=3}
1. Çadır dönüşümünün $T \circ T = T \circ D$ eşitliğini sağladığını gösterin; böylece $T$, çemberi $[0, 1]$ üzerine gönderen bir dönüşüm olarak $D$'den $T$'ye bir yarı eşleniklik olur.
2. @thm:chao-entropy-conjugacy ile $h(T) \le \log 2$ olduğunu gösterin.
3. İkili basamakların, iki sembollü tam kaydırmadan $D$ üzerine bir yarı eşleniklik verdiğini gösterin. Bu bir eşleniklik midir?
:::

::: exercise exr:chao-akm {level=4 source=adler1965}
Adler, Konheim ve McAndrew entropiyi açık örtülerle tanımladılar. Kompakt bir $X$ uzayının sonlu bir $\mathcal{U}$ açık örtüsü için $N(\mathcal{U})$, $X$'i örten kümelerinin en küçük sayısı olsun ve $\mathcal{U}_n$, $U_i \in \mathcal{U}$ olmak üzere $U_0 \cap f^{-1}(U_1) \cap \cdots \cap f^{-(n-1)}(U_{n-1})$ kümelerinden oluşan örtü olsun.

1. @exr:chao-entropy-power ile $\lim \frac1n \log N(\mathcal{U}_n)$ limitinin var olduğunu gösterin.
2. $h_{AKM}(f)$, bu limitlerin bütün sonlu açık örtüler üzerindeki supremumu olsun. Yuvarlarla örtüleri ve bir Lebesgue sayısını kullanarak bunun kompakt bir metrik uzayda @def:chao-entropy ile aynı olduğunu gösterin.
3. @thm:chao-entropy-conjugacy teoremini eşleniklikler için bu kez metrik kullanmadan yeniden çıkarın.
:::

::: exercise exr:chao-lorenz-paper {level=4 source=lorenz1963}
Lorenz'in 1963 tarihli makalesini okuyun.

1. Lorenz, @fig:chao-lorenz-map içindeki gibi $z$ değerinin ardışık maksimumlarını çizdi. Bir aralığın, türevlenebildiği her yerde $|g'| > 1$ olan ve sonlu sayıda köşesi bulunan sürekli bir $g$ dönüşümünün çeken bir çevrimi olmadığını gösterin. Bu, Lorenz sistemi hakkında ne düşündürür?
2. Lorenz, ikinci mertebeden bir yöntemle $0.01$ adımıyla hesap yaptı. @fig:chao-opening içindeki resmi Euler yöntemi ve $0.01$ adımıyla yeniden çizin. Aynı başlangıçtan iki yöntem ne kadar süre birbirine uyar?
3. Resimlerinin buna rağmen neden güvenilir olabileceğini @thm:chao-shadowing ile açıklayın ve teoremin neden Lorenz sistemine doğrudan uygulanmadığını söyleyin.
:::
