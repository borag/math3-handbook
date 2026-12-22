---
title: Çözümler
source: content/N6-measure/07-fubini-tonelli/solutions.md
source_hash: "d6911513"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fub-rectangles
1. $0 \le x \le 1$ için $E_x = [0, x]$ olur, diğer $x$ için $E_x = \emptyset$ olur. $0 \le y \le 1$ için $E^y = [y, 1]$ olur, diğer $y$ için $E^y = \emptyset$ olur.
2. Köşegen, $(x, y) \mapsto x - y$ sürekli dönüşümünün sıfır kümesidir, bu yüzden kapalıdır. @prop:fub-borel-plane gereğince $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$ içindedir.
3. Evet. $(x, y) \mapsto x - y$ dönüşümü süreklidir ve $\mathbb{Q}$ bir Borel kümesidir, bu yüzden $\{f = 1\}$ bir Borel kümesidir. $f_x$ kesiti, sayılabilir bir küme olan $x + \mathbb{Q}$ kümesinin gösterge fonksiyonudur. Böylece her $x$ için $\int f_x \, dm = 0$ olur.
:::

::: answer chk:fub-product-measure
1. Her noktanın kütlesi $\frac12 \cdot \frac12 = \frac14$ olur, bu yüzden cevap $\frac34$ olur.
2. Tümleyenler adımında. $\nu(Y) - \nu(E_x)$ farkı için $\nu(Y) < \infty$ gerekir ve integraller ancak sonlu olduklarında birbirinden çıkarılabilir. Bu yüzden orada $\mu$ da sonlu olmalıdır.
3. $\int_0^1 m(E_x) \, dx = \int_0^1 x \, dx = \frac12$ ve $\int_0^1 m(E^y) \, dy = \int_0^1 (1 - y) \, dy = \frac12$ olur.
:::

::: answer chk:fub-tonelli
1. $\int_0^1 (x + y)^2 \, dx = \frac{(1 + y)^3 - y^3}{3} = \frac13 + y + y^2$ olur ve bunun $y$ üzerinden integrali $\frac13 + \frac12 + \frac13 = \frac76$ olur. Simetri gereğince öbür sıra da $\frac76$ verir.
2. İntegrant pozitif ve süreklidir, bu yüzden Tonelli teoremi uygulanır. İç integral $\int_0^1 (x + y)^{-3/2} \, dx = 2 y^{-1/2} - 2 (1 + y)^{-1/2}$ olur ve bunun $y$ üzerinden integrali $\big[ 4 \sqrt y - 4 \sqrt{1 + y} \big]_0^1 = 8 - 4 \sqrt 2 \approx 2.34$ olur.
3. İspat, artarak $f$'ye yakınsayan $\varphi_n \ge 0$ basit fonksiyonlarını ve monoton yakınsaklık teoremini kullanır. İkisi de $f \ge 0$ ister. Her iki işareti de alan bir fonksiyonda integraller $\infty - \infty$ da olabilir.
:::

::: answer chk:fub-fubini
1. $|f| \le (x + y) e^{-x - y}$ olur ve Tonelli teoremi gereğince $\int (x + y) e^{-x - y} = 2 \int_0^\infty x e^{-x} \, dx \int_0^\infty e^{-y} \, dy = 2$ olur. Yani $f$ integrallenebilirdir. Sonra $\int f = \int\!\!\int x e^{-x - y} - \int\!\!\int y e^{-x - y} = 1 - 1 = 0$ olur.
2. Bir $\mu$-sıfır kümesindeki $x$ değerleri için $f_x$ integrallenebilir olmayabilir. O zaman $\int f_x^+ \, d\nu$ ve $\int f_x^- \, d\nu$ ikisi de $\infty$ olabilir ve farklarının bir anlamı kalmaz.
3. $\pi_1(x, y) = x$ ve $\pi_2(x, y) = y$ izdüşümleriyle $h$ fonksiyonu, $f \circ \pi_1$ ile $g \circ \pi_2$ fonksiyonlarının çarpımıdır, bu yüzden ölçülebilirdir. Tonelli teoremi $\int |h| = \int |f| \int |g| < \infty$ verir. Sonra @eq:fub-fubini, $\int h = \int f(x) \big( \int g \big) dx = \int f \int g$ verir.
:::

::: answer chk:fub-counterexamples
1. $m$. satır $b_{mm} = 1$ ve $b_{m, m+1} = -1$ değerlerini içerir, toplamı $0$ olur. 1. sütun yalnızca $b_{11} = 1$ değerini, $n \ge 2$ için $n$. sütun $b_{n-1, n} = -1$ ve $b_{nn} = 1$ değerlerini içerir. Yani satırlara göre toplam $0$, sütunlara göre toplam $1$ olur. Bu dizilim $a_{mn}$ diziliminin devriğidir ve sonuçlar yer değiştirir.
2. Bölüm kuralı gereğince $\frac{\partial}{\partial y} \frac{y}{x^2 + y^2} = \frac{(x^2 + y^2) - 2 y^2}{(x^2 + y^2)^2} = \frac{x^2 - y^2}{(x^2 + y^2)^2}$ olur.
3. Hiçbiri. Her biri bir sıra için makul bir cevaptır ve ikisi birbirinden farklıdır. @thm:fub-product-measure teoremindeki çarpım ölçüsü için iki ölçünün de σ-sonlu olması gerekir ve $[0, 1]$ üzerindeki sayma ölçüsü σ-sonlu değildir.
:::

::: answer chk:fub-uses
1. $0 \le t < 1$ için $\{x \in [0, 1] : x^2 > t\} = (\sqrt t, 1]$ olur ve ölçüsü $1 - \sqrt t$ olur. $t \ge 1$ için küme boştur. Böylece $\int_0^1 x^2 \, dx = \int_0^1 (1 - \sqrt t) \, dt = 1 - \frac23 = \frac13$ olur.
2. $(\mathbf{1}_{[0, 1]} * \mathbf{1}_{[0, 2]})(x) = m\big([x - 1, x] \cap [0, 2]\big)$ olur. Bu, $[0, 1]$ üzerinde $x$, $[1, 2]$ üzerinde $1$, $[2, 3]$ üzerinde $3 - x$ ve başka yerde $0$ olur. İntegrali $\frac12 + 1 + \frac12 = 2 = 1 \cdot 2$ olur, @eq:fub-convolution da bunu söyler.
3. $x$ ile $s$ sırasının değiştirildiği yerde. İntegrant pozitif olduğu için Tonelli teoremi buna integrallenebilirlik testi yapmadan izin verir.
:::

::: answer chk:fub-link-p1
1. $U_3$, $r = 8 (2j + 1)$ olacak şekilde $d_r$ basamaklarını alır, yani $d_8, d_{24}, d_{40}, \dots$ basamaklarını.
2. Basamaklar $d_1 = 1$, $d_2 = 0$, $d_3 = 1$, $d_4 = 1$, $d_5 = 0$, $d_6 = 1$ olur. $U_0$, $d_1, d_3 = 1, 1$ ile başlar ve $U_1$, $d_2, d_6 = 0, 1$ ile başlar.
3. $\mathbb{E}[X] = 2$ olur. Ayrıca $\mathbb{P}(X > t)$ değeri $[0, 1)$ üzerinde $1$, $[1, 2)$ üzerinde $\frac23$, $[2, 3)$ üzerinde $\frac13$ ve sonrasında $0$ olur. İntegral $1 + \frac23 + \frac13 = 2$ olur.
:::

::: answer chk:fub-strong-law
1. $X_i$ değişkenlerinin hepsi aynı dağılıma sahiptir, bu yüzden $\mathbb{P}(X_i > i) = \mathbb{P}(X_1 > i)$ olur.
2. $1.5^n$ değerleri $1.5$, $2.25$, $3.375$, $5.06$, $7.59$ olur, bu yüzden $k_1, \dots, k_5 = 1, 2, 3, 5, 7$ olur. $k_n$ değerleri $\alpha^n$ gibi büyür, bu yüzden bunlardan yalnızca yaklaşık $\log_\alpha N$ tanesi $\le N$ olur. Bu, $k_n \ge i$ üzerinden $\sum_n 1/k_n^2$ toplamını $c / i^2$ kadar küçük yapar.
3. Adım 1'de @prop:fub-tail-formula için $X_1 \ge 0$ gerekir. Adım 2'de $X_1 \mathbf{1}_{\{X_1 \le i\}}$ ancak $X_1 \ge 0$ iken $i$ ile artar. Adım 3'te $X_1^2 \cdot \frac{2}{\max(X_1, 1)} \le 2 X_1$ sınırı $X_1 \ge 0$ koşulunu kullanır. Adım 4'te $Y_i \ge 0$ olduğu için $T_m$, $m$ ile artar.
:::

## Alıştırmalar

::: solution exr:fub-disc
$|x| \le 1$ için $E_x = \big[-\sqrt{1 - x^2}, \sqrt{1 - x^2}\big]$ olur ve $|x| > 1$ için $E_x = \emptyset$ olur. Aynı biçimde $|y| \le 1$ için $E^y = \big[-\sqrt{1 - y^2}, \sqrt{1 - y^2}\big]$ olur. Böylece şu bulunur:
$$ m_2(E) = \int_{-1}^{1} 2 \sqrt{1 - x^2} \, dx = \pi , $$
çünkü $\int_{-1}^1 \sqrt{1 - x^2} \, dx$, yarım diskin alanı olan $\frac{\pi}{2}$'dir. $x = \sin \theta$ ile bu, $\int_{-\pi/2}^{\pi/2} \cos^2 \theta \, d\theta = \frac{\pi}{2}$ olur.
:::

::: solution exr:fub-xy-triangle
Kare üzerinde iki sıra da $\int_0^1 x \, dx \int_0^1 y \, dy = \frac14$ verir. Üçgen üzerinde şunlar bulunur:
$$ \int_0^1 x \Big( \int_0^x y \, dy \Big) dx = \int_0^1 \frac{x^3}{2} \, dx = \frac18, \qquad \int_0^1 y \Big( \int_y^1 x \, dx \Big) dy = \int_0^1 \frac{y - y^3}{2} \, dy = \frac12 \Big( \frac12 - \frac14 \Big) = \frac18 . $$
:::

::: solution exr:fub-dirac-product
Bir dikdörtgen için $(\delta_a \otimes \delta_b)(A \times B) = \delta_a(A) \delta_b(B)$ olur. Bu, $a \in A$ ve $b \in B$ iken $1$, aksi hâlde $0$ olur. Bu da $\delta_{(a, b)}(A \times B)$ değeridir. İki sonlu ölçü, $X \times Y$ kümesini içeren ve $\mathcal{A} \otimes \mathcal{B}$ σ-cebirini üreten dikdörtgenler π-sistemi üzerinde eşittir. Bu yüzden @thm:salg-uniqueness gereğince eşittirler.

İkinci iddia için, $\mu = \delta_a$ ile Tonelli teoremi, $g(x) = \int f(x, y) \, d\nu(y)$ olmak üzere $\int f \, d(\delta_a \otimes \nu) = \int_X g \, d\delta_a$ verir. Ölçülebilir $g \ge 0$ için $\int g \, d\delta_a = g(a)$ olur. Bu, basit $g$ için açıktır ve @thm:mct-monotone gereğince her $g \ge 0$ için de geçerlidir. Böylece integral $g(a) = \int f(a, y) \, d\nu(y)$ olur.
:::

::: solution exr:fub-rectangle-algebra
$\mathcal{E}$, ölçülebilir dikdörtgenlerin sonlu ayrık birleşimlerinin ailesi olsun. Bu aile $X \times Y$ kümesini içerir.

- İki dikdörtgenin kesişimi bir dikdörtgendir: $(A \times B) \cap (A' \times B') = (A \cap A') \times (B \cap B')$. Yani $E = \bigcup_i R_i$ ve $F = \bigcup_j S_j$ kümeleri $\mathcal{E}$ içindeyse, $E \cap F = \bigcup_{i, j} (R_i \cap S_j)$ dikdörtgenlerin sonlu ayrık birleşimidir, yani $\mathcal{E}$ içindedir.
- Bir dikdörtgenin tümleyeni $(A \times B)^c = (A^c \times Y) \cup (A \times B^c)$ olur, yani iki dikdörtgenin ayrık birleşimidir. Böylece $\mathcal{E}$ içindeki $E = \bigcup_i R_i$ için $E^c = \bigcap_i R_i^c$, $\mathcal{E}$ içindeki kümelerin sonlu bir kesişimidir. Birinci madde gereğince bu küme $\mathcal{E}$ içindedir.

$X \times Y$ kümesini içeren, tümleyenler ve sonlu kesişimler altında kapalı bir aile, $E \cup F = (E^c \cap F^c)^c$ olduğu için sonlu birleşimler altında da kapalıdır. Yani $\mathcal{E}$ bir cebirdir.
:::

::: solution exr:fub-bad-cube
Sabit $x > 0$ için
$$ \frac{\partial}{\partial y} \frac{y}{(x + y)^2} = \frac{(x + y) - 2y}{(x + y)^3} = \frac{x - y}{(x + y)^3} = f(x, y) . $$
Böylece $\int_0^1 f(x, y) \, dy = \frac{1}{(1 + x)^2}$ olur ve $\int_0^1 \frac{dx}{(1 + x)^2} = 1 - \frac12 = \frac12$ olur. $f(y, x) = -f(x, y)$ olduğu için öbür sıra $-\frac12$ verir. Fonksiyon süreklidir ve Lebesgue ölçüsü σ-sonludur. Yani sağlanmayan koşul integrallenebilirliktir: $\int |f| \, dm_2 = \infty$. $f$ integrallenebilir olsaydı @thm:fub-fubini eşit cevaplar verirdi.
:::

::: solution exr:fub-power-log
$0 < x < 1$ için $\frac{\partial}{\partial y} x^y = x^y \ln x$ olur, bu yüzden
$$ \frac{x^b - x^a}{\ln x} = \int_a^b x^y \, dy . $$
$x^y$ fonksiyonu $(0, 1) \times [a, b]$ üzerinde sürekli ve pozitiftir. Tonelli teoremi gereğince,
$$ \int_0^1 \frac{x^b - x^a}{\ln x} \, dx = \int_a^b \Big( \int_0^1 x^y \, dx \Big) dy = \int_a^b \frac{dy}{1 + y} = \ln \frac{1 + b}{1 + a} . $$
:::

::: solution exr:fub-sinc
$x > 0$ için $\int_0^\infty e^{-xy} \, dy = \frac1x$ olur. $e^{-xy} \sin x$ fonksiyonu süreklidir ve Tonelli teoremi gereğince
$$ \int_0^R \int_0^\infty e^{-xy} |\sin x| \, dy \, dx = \int_0^R \frac{|\sin x|}{x} \, dx \le R . $$
Yani fonksiyon $(0, R) \times (0, \infty)$ üzerinde integrallenebilirdir ve Fubini teoremi öbür sıraya izin verir. $-e^{-yx} \frac{y \sin x + \cos x}{1 + y^2}$ ifadesinin $x$'e göre türevi $e^{-yx} \sin x$ olduğundan,
$$ \int_0^R e^{-xy} \sin x \, dx = \frac{1 - e^{-Ry} (y \sin R + \cos R)}{1 + y^2} . $$
$y$ üzerinden integral alın ve $\int_0^\infty \frac{dy}{1 + y^2} = \frac{\pi}{2}$ kullanın, formülü elde edersiniz. Limit için $|y \sin R + \cos R| \le 1 + y$ ve $\frac{1 + y}{1 + y^2} \le 1 + y$ olur, bu yüzden son integral en çok $\int_0^\infty e^{-Ry} (1 + y) \, dy = \frac1R + \frac{1}{R^2}$ olur. Bu da $0$'a yakınsar.
:::

::: solution exr:fub-layer-exp
Sol taraf $\int_0^\infty e^{-x} \, dx = 1$ olur. $0 < t < 1$ için $\{e^{-x} > t\} = [0, -\ln t)$ olur ve ölçüsü $-\ln t$ olur. $t \ge 1$ için küme boştur. Sağ taraf $\int_0^1 (-\ln t) \, dt = \big[ t - t \ln t \big]_0^1 = 1$ olur.
:::

::: solution exr:fub-layer-powers
Her $x$ için
$$ |f(x)|^p = \int_0^{|f(x)|} p t^{p - 1} \, dt = \int_0^\infty p t^{p - 1} \mathbf{1}_{\{|f(x)| > t\}} \, dt . $$
$\{(x, t) : |f(x)| - t > 0\}$ kümesi $\mathcal{A} \otimes \mathcal{B}(\mathbb{R})$ içindedir, çünkü $|f(x)| - t$, $(x, t)$'nin iki ölçülebilir fonksiyonunun farkıdır. Yani integrant ölçülebilirdir ve $\ge 0$'dır; Tonelli teoremi şunu verir:
$$ \int |f|^p \, d\mu = \int_0^\infty p t^{p - 1} \mu\{|f| > t\} \, dt = \int_0^\infty p t^{p - 1} \lambda_f(t) \, dt . $$
$p = 1$ için bu, $|f|$ için @eq:fub-layer-cake eşitliğidir.
:::

::: solution exr:fub-uniform-pair
$X$ ve $Y$ bağımsız olduğu için $(X, Y)$ çiftinin ortak dağılımı $[0, 1]^2$ üzerinde $m \otimes m$ olur. $|x - y|$ fonksiyonu simetriktir, bu yüzden
$$ \mathbb{E}[|X - Y|] = 2 \int_0^1 \int_0^x (x - y) \, dy \, dx = 2 \int_0^1 \frac{x^2}{2} \, dx = \frac13 . $$
$X + Y$ değişkeninin yoğunluğu $(\mathbf{1}_{[0, 1]} * \mathbf{1}_{[0, 1]})(s) = m\big([0, 1] \cap [s - 1, s]\big)$ olur. Bu, $[0, 1]$ üzerinde $s$, $[1, 2]$ üzerinde $2 - s$ ve başka yerde $0$ olur: @sec:fub-uses kısmındaki çadır fonksiyonu.
:::

::: solution exr:fub-graph-null
$(x, y) \mapsto y - f(x)$ dönüşümü, $\pi_2$ ile $f \circ \pi_1$ fonksiyonlarının farkıdır. İkisi de $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$ için ölçülebilirdir ve bu σ-cebir @prop:fub-borel-plane gereğince $\mathcal{B}(\mathbb{R}^2)$'dir. $G$ grafiği bu dönüşümün sıfır kümesidir, bu yüzden bir Borel kümesidir. Her $G_x = \{f(x)\}$ kesiti tek bir noktadır ve $m(G_x) = 0$ olur. Borel kümeleri üzerinde $m_2 = m \otimes m$ olduğu için @eq:fub-cavalieri, $m_2(G) = \int m(G_x) \, dx = 0$ verir.
:::

::: solution exr:fub-complete-proof
1. Bir $\lambda$-sıfır kümesi $E$, $(\mu \otimes \nu)(N) = 0$ olan bir $N \in \mathcal{A} \otimes \mathcal{B}$ kümesi içinde yer alır. @eq:fub-cavalieri gereğince $\int \nu(N_x) \, d\mu = 0$ olur, bu yüzden hemen her $x$ için $\nu(N_x) = 0$ olur. Böyle $x$ için $E_x \subseteq N_x$ olur. $\nu$ tam olduğu için $E_x$ kümesi $\nu$-ölçülebilirdir ve $\nu(E_x) = 0$ olur.
2. Önce $g$ fonksiyonunu bulalım. $G \in \mathcal{A} \otimes \mathcal{B}$ ve $M$ bir sıfır kümesinin içinde olmak üzere $F = G \cup M$ iken $f = \mathbf{1}_F$ için $g = \mathbf{1}_G$ alın. Doğrusallık gereğince bu, basit $f$ için de işe yarar. Genel bir $f$, basit $\varphi_n$ fonksiyonlarının limitidir (@thm:mfn-simple-approx). $\varphi_n$ için, $N_n$ sıfır kümesinin dışında $\varphi_n = g_n$ olan bir $g_n$ alın ve $g = \limsup_n g_n$ olsun. Bu durumda $f = g$ eşitliği, bir sıfır kümesi olan $\bigcup_n N_n$ dışında geçerlidir.

   $E$, $f \ne g$ olan sıfır kümesi olsun. 1. madde gereğince hemen her $x$ için $E_x$ bir $\nu$-sıfır kümesidir. Böyle $x$ için $f_x = g_x$ eşitliği $E_x$ dışında geçerlidir. $g_x$ kesiti @prop:fub-sections gereğince ölçülebilirdir. $\nu$ tam olduğu için @prop:mfn-ae-change, $f_x$ fonksiyonunun $\nu$-ölçülebilir olduğunu ve $\int f_x \, d\nu = \int g_x \, d\nu$ olduğunu gösterir.

   Şimdi $g$ için @thm:fub-tonelli ya da @thm:fub-fubini kullanın. $x \mapsto \int g_x \, d\nu$ fonksiyonu $\mathcal{A}$-ölçülebilirdir ve hemen her $x$ için $\int f_x \, d\nu$ değerine eşittir. $\mu$ tam olduğu için $x \mapsto \int f_x \, d\nu$ tanımlı olduğu yerde ölçülebilirdir. Son olarak, $f = g$ eşitliği bir $\lambda$-sıfır kümesi dışında geçerli olduğu için $\int f \, d\lambda = \int g \, d(\mu \otimes \nu)$ olur. Bu, $f$ için @eq:fub-tonelli ya da @eq:fub-fubini eşitliğini verir. Öbür sıra için de aynıdır.
:::

::: solution exr:fub-lebesgue-completion
$\mathcal{L}_2$, $\mathbb{R}^2$ içindeki Lebesgue kümelerini göstersin.

1. $\mathcal{L} \otimes \mathcal{L} \subseteq \mathcal{L}_2$. $A \in \mathcal{L}$ olsun. @thm:omeas-regularity teoreminin 3. ve 5. maddeleri gereğince $A = B \cup M$ olur; burada $B$ bir Borel kümesidir, $M \subseteq Z$ ve $Z$, $m(Z) = 0$ olan bir Borel kümesidir. O zaman $A \times \mathbb{R} = (B \times \mathbb{R}) \cup (M \times \mathbb{R})$ olur. İlk küme Borel kümesidir. İkincisi, her birinin ölçüsü $(m \otimes m)(Z \times [-n, n]) = 0$ olan $Z \times [-n, n]$ Borel kümelerinin birleşimi olan $Z \times \mathbb{R}$ içindedir. Yani $m_2(Z \times \mathbb{R}) = 0$ olur. $m_2$ tam olduğu için $A \times \mathbb{R} \in \mathcal{L}_2$ olur. Aynı biçimde $\mathbb{R} \times A' \in \mathcal{L}_2$ olur, bu yüzden her $A \times A'$ dikdörtgeni $\mathcal{L}_2$ içindedir.
2. $\mathcal{L} \otimes \mathcal{L}$ üzerinde $m_2 = m \otimes m$ olur. İkisi de $A \times A'$ kümesine $m(A) m(A')$ ölçüsünü verir: $m_2$ için bu küme, $B \times B'$ Borel dikdörtgeninden yalnızca bir sıfır kümesinin içinde ayrılır. Dikdörtgenler bir π-sistemi oluşturur ve $(-n, n]^2$ karelerinin ölçüleri sonludur. Bu yüzden @prop:salg-sigma-finite-uniqueness uygulanır.
3. Tamlama. Düzlemin her Lebesgue kümesi, yine @thm:omeas-regularity gereğince, bir Borel kümesi ile bir Borel sıfır kümesinin bir parçasının birleşimidir; @sec:omeas-rn kısmında belirtildiği gibi bu teoremin ispatı $\mathbb{R}^2$ içinde de işler. Borel kümeleri $\mathcal{L} \otimes \mathcal{L}$ içindedir. Yani $\mathcal{L}_2$ içindeki her küme, $\mathcal{L} \otimes \mathcal{L}$ σ-cebirinin tamlamasındadır. Tersine, tamlamanın bir kümesi, $\mathcal{L} \otimes \mathcal{L} \subseteq \mathcal{L}_2$ içindeki bir küme ile bir sıfır kümesinin bir parçasının birleşimidir ve $m_2$ tam olduğu için $\mathcal{L}_2$ içindedir. Ölçüler 2. madde gereğince eşittir.
:::

::: solution exr:fub-parts
$\mu = \mu_F$, $\nu = \mu_G$ ve $S = (a, b]^2$ yazın. $S$ kümesini $S_1 = \{(x, y) \in S : y \le x\}$ ve $S_2 = \{(x, y) \in S : x < y\}$ olarak kesin; ikisi de Borel kümesidir. $x > a$ için $G(x) = G(a) + \nu((a, x])$ olduğundan Tonelli teoremi şunu verir:
$$ \int_{(a, b]} G \, d\mu = G(a) \big( F(b) - F(a) \big) + \int_{(a, b]} \nu\big((S_1)_x\big) \, d\mu(x) = G(a) \big( F(b) - F(a) \big) + (\mu \otimes \nu)(S_1) . $$
$(a, y - \frac1n]$ kümeleri artar ve birleşimleri $(a, y)$ olur, bu yüzden $\mu((a, y)) = F(y-) - F(a)$ olur ve aynı biçimde şu bulunur:
$$ \int_{(a, b]} F(y-) \, d\nu(y) = F(a) \big( G(b) - G(a) \big) + (\mu \otimes \nu)(S_2) . $$
İki satırı toplayın. $(\mu \otimes \nu)(S_1) + (\mu \otimes \nu)(S_2) = (\mu \otimes \nu)(S) = \big(F(b) - F(a)\big) \big(G(b) - G(a)\big)$ olduğundan toplam $F(b) G(b) - F(a) G(a)$ olur.

$F = G = \mathbf{1}_{[0, \infty)}$ için $\mu = \nu = \delta_0$ olur. Sol taraf $G(0) + F(0-) = 1 + 0 = 1$, sağ taraf $1 \cdot 1 - 0 \cdot 0 = 1$ olur. $F(y-)$ yerine $F(y)$ yazılsaydı sol taraf $2$ olurdu: köşegenin $(0, 0)$ noktası iki kez sayılırdı.
:::

::: solution exr:fub-normal
$d_k(x) = \lfloor b^k x \rfloor - b \lfloor b^{k-1} x \rfloor$ olsun. @thm:fub-binary-digits teoremindeki gibi, $\{d_1 = a_1, \dots, d_n = a_n\}$ kümesi $b^{-n}$ uzunluğunda bir aralıktır. Yani basamaklar bağımsızdır ve her biri $\{0, \dots, b - 1\}$ üzerinde düzgündür.

$j$ basamaklık bir $w$ bloğunu ve $r \in \{0, \dots, j - 1\}$ kalanını sabitleyin. $q = 0, 1, \dots$ için, $qj + r + 1$ basamağından başlayan $j$ basamak $w$ bloğunu yazıyorsa $Z_q = 1$, aksi hâlde $Z_q = 0$ olsun. $Z_q$ değişkenleri ayrık basamak kümeleri kullanır, bu yüzden bağımsızdır ve $\mathbb{P}(Z_q = 1) = b^{-j}$ olur. @thm:fub-strong-law gereğince hemen her $x$ için $\frac1Q \sum_{q < Q} Z_q \to b^{-j}$ olur. Kalanı $r$ olan $p \le n$ basamaklarının sayısı $\frac{n}{j} + O(1)$ olur. $j$ kalan üzerinden toplayın: $w$ bloğunun başladığı $p \le n$ basamaklarının sayısı, hemen her $x$ için $j \cdot \frac{n}{j} b^{-j} + o(n) = n b^{-j} + o(n)$ olur. Sayılabilir sayıda taban ve blok vardır ve sıfır ölçülü kümelerin sayılabilir birleşiminin ölçüsü de sıfırdır.
:::

::: solution exr:fub-fubini-1907
1. $[0, 1]$ üzerindeki Lebesgue ölçüsü tam ve sonludur. @exr:fub-lebesgue-completion alıştırması gereğince $m \otimes m$ ölçüsünün tamlaması $m_2$ olur. Yani @thm:fub-complete, $f$ için uygulanır ve formülü verir. İç integral hemen her $x$ için vardır.
2. $\{\frac12\} \times V$ kümesi, $m_2$-ölçüsü $0 \cdot 1 = 0$ olan $\{\frac12\} \times [0, 1]$ içindedir. $m_2$ tam olduğu için $f$ Lebesgue ölçülebilirdir ve $\int f \, dm_2 = 0$ olur. Ama $f_{1/2} = \mathbf{1}_V$ olur ve bu Lebesgue ölçülebilir değildir. Başka her $x$ için $f_x = 0$ olur. Yani formül geçerlidir, ama yalnızca hemen her $x$ için.
:::

::: solution exr:fub-tonelli-1909
$|f| \ge 0$ için Tonelli teoremi $\int |f| \, d(\mu \otimes \nu) = \int_X \big( \int_Y |f| \, d\nu \big) d\mu < \infty$ verir. Yani $f$ integrallenebilirdir ve @thm:fub-fubini, @eq:fub-fubini sonucunu verir. Bu test, $|f|$'nin iki sıradan herhangi biriyle alınan yalnızca bir ardışık integralini ister.

Örnek için $|f| \le \frac{e^{-y}}{1 + x^2}$ olur ve $\int_0^\infty \int_0^\infty \frac{e^{-y}}{1 + x^2} \, dy \, dx = \frac{\pi}{2}$ olur. Yani $f$ integrallenebilirdir. Önce $y$'ye göre integral alın: $\int_0^\infty e^{-y} \sin(xy) \, dy = \frac{x}{1 + x^2}$ olur. Sonra
$$ \int f = \int_0^\infty \frac{x}{(1 + x^2)^2} \, dx = \Big[ -\frac{1}{2 (1 + x^2)} \Big]_0^\infty = \frac12 . $$
:::

::: solution exr:fub-compute
@prop:omeas-quantile gereğince her $X_i$'nin dağılımı, ortalaması $1$ olan üstel dağılımdır. $X_0$ ve $X_1$ bağımsız olduğu için @thm:expectation-product-independent gereğince $\mathbb{E}[X_0 X_1] = 1$ olur. Standart sapmaları $1$ ve $\sqrt 3$ olduğundan, $10\,000$ örnekle ortalamalar $1$'den yaklaşık en çok $0.03$ ve $0.05$ uzakta olmalıdır. Bir çalıştırmada, her örnek için bir tohum olacak şekilde $s = 1, \dots, 10\,000$ tohumlarıyla `Digits(n, s)` basamakları ve $k = 4$, $b = 30$ ile `Split` kullanıldı.

Ortalamalar $1.004$, $1.018$, $1.020$ ve $0.985$ çıktı, $X_0 X_1$ için ise $1.020$ çıktı. $X_0$ için $10$, $100$, $1000$ ve $10\,000$ örnek sonrasındaki birikimli ortalamalar $2.12$, $1.14$, $1.000$ ve $1.004$ oldu. $b = 30$ basamakla $U_i \le 1 - 2^{-30}$ olur, bu yüzden $X_i \le 30 \ln 2 \approx 20.8$ her zaman sonludur.
:::

::: solution exr:fub-lean
Mathlib, Tonelli teoremini, σ-sonlu ölçüleri de içeren s-sonlu ölçüler için ifade eder. `lintegral_lintegral_swap` teoremi yalnızca çiftler üzerindeki fonksiyonun hemen her yerde ölçülebilir olmasını ister.

```lean
import Mathlib

open MeasureTheory

theorem swap_order {α β : Type*} [MeasurableSpace α] [MeasurableSpace β]
    {μ : Measure α} {ν : Measure β} [SFinite μ] [SFinite ν]
    (f : α → β → ENNReal) (hf : Measurable (Function.uncurry f)) :
    ∫⁻ x, ∫⁻ y, f x y ∂ν ∂μ = ∫⁻ y, ∫⁻ x, f x y ∂μ ∂ν :=
  lintegral_lintegral_swap hf.aemeasurable
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
