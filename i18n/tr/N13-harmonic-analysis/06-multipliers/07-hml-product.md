---
title: "Birden çok parametre"
source: content/N13-harmonic-analysis/06-multipliers/07-hml-product.md
source_hash: "428e03fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n \times \mathbb{R}$ üzerinde $\partial_t u - \Delta u = f$ ısı denkleminin çözümünün kendine özgü bir ölçeği vardır: $t$, $x$'in karesi gibi davranır. Sembolüne düzlemde bakalım.

::: example ex:hml-heat ($\partial_1^2 (\partial_t - \Delta)^{-1}$'in sembolü)
$n = 1$ olsun ve $\xi_1$ ile $\tau$, $x$ ile $t$'nin frekansları olsun. $\partial_1^2 (\partial_t - \partial_1^2)^{-1}$ operatörünün sembolü şudur:
$$ \frac{-4\pi^2 \xi_1^2}{2\pi i \tau + 4\pi^2 \xi_1^2} = - m(\xi_1, \xi_2) , \qquad m(\xi) = \frac{\xi_1^2}{\xi_1^2 + i \xi_2} , \quad \xi_2 = \frac{\tau}{2\pi} . $$ {#eq:hml-heat}
Kural 4 gereğince $\tau$'daki ölçek değişikliği normu korur. $m$ fonksiyonu $0$'ın dışında pürüzsüzdür, $|m| \le 1$'dir ve $\lambda > 0$ için $m(\lambda \xi_1, \lambda^2 \xi_2) = m(\xi)$'dir (@fig:hml-heat). Demek ki $\partial_1 m(\lambda, \lambda^2) = \lambda^{-1} \partial_1 m(1, 1)$ ve $|\partial_1 m(1, 1)| = \big| \frac{2i}{(1 + i)^2} \big| = 1$'dir. Bu noktada $|\xi| = \lambda \sqrt{1 + \lambda^2}$'dir. Bu yüzden $|\xi| \, |\partial_1 m| = \sqrt{1 + \lambda^2}$'dir ve bunun bir sınırı yoktur. Mikhlin'in @eq:hml-mikhlin koşulu bozulur.
:::

::: figure fig:hml-heat {fig=n13-hml-heat width=0.62}
$m = \xi_1^2 / (\xi_1^2 + i\xi_2)$'nin modülü: beyaz $0$'a yakındır, en koyu ton $1$'e yakındır. Düzey eğrileri parabollerdir. Kesikli $\xi_2 = \xi_1^2$ parabolü üzerinde modül $\frac{1}{\sqrt2}$'dir ve $\partial_1 m$ türevinin modülü $\frac{1}{|\xi_1|}$'dir; bu, büyük $|\xi_1|$ için $\frac{1}{|\xi|}$'den çok daha büyüktür.
:::

Ama $\xi_1 \partial_1 m$ sınırlıdır, çünkü $0$'ın dışında süreklidir ve $m$ ile aynı değişmezliği taşır. Demek ki $\xi_1$'in $2$ katına çıkması $m$'de sınırlı bir değişme verir ve aynısı $\xi_2$ için de doğrudur. Her değişkeni kendi ölçeğinde ele alan bir teoreme ihtiyacımız vardır. $|\xi|$'nin oktavları yerini dyadik dikdörtgenlere bırakır (@fig:hml-octaves).

::: figure fig:hml-octaves {fig=n13-hml-octaves width=0.92}
Solda: düzlemin oktavları, $1 \le |\xi| < 2$ gölgeli. Sağda: dyadik dikdörtgenler. Gölgeli iki dikdörtgen, birinci çeyrek düzlemde $2 \le \xi_1 < 4$, $1 \le \xi_2 < 2$ ve üçüncü çeyrek düzlemde $\frac14 \le |\xi_1| < \frac12$, $2 \le |\xi_2| < 4$'tür.
:::

Burada bir dyadik aralık, $j \in \mathbb{Z}$ olmak üzere bir $[2^j, 2^{j+1})$ ya da $(-2^{j+1}, -2^j]$ kümesidir ve bir dyadik dikdörtgen, dyadik aralıkların bir $I_1 \times \dots \times I_n$ çarpımıdır. $\beta \in \{0, 1\}^n$ için $\partial^\beta$ türevinin her değişkendeki mertebesi en çok birdir. $\beta_i = 1$ olan $d\xi_i$'lerin çarpımı için $d\xi_\beta$, $\beta_i = 1$ olan $I_i$'lerin çarpımı için $I_\beta$ yazarız.

::: theorem thm:hml-product ($\mathbb{R}^n$'de Marcinkiewicz) {lean="none: new; Mathlib has no Littlewood-Paley theory"}
$1 < p < \infty$ olsun. $m$, $\mathbb{R}^n$ üzerinde $|m| \le A$ olan bir fonksiyon olsun. Bütün $\xi_i \ne 0$ olan küme üzerinde, bütün $\beta \in \{0, 1\}^n$'ler için $\partial^\beta m$ türevlerinin var ve sürekli olduğunu varsayalım. Ayrıca $\{0, 1\}^n$'deki bütün $\beta \ne 0$'lar ve bütün dyadik dikdörtgenler için şunu varsayalım:
$$ \int_{I_\beta} |\partial^\beta m(\xi)| \, d\xi_\beta \le A \qquad \text{şunların hepsi için: } \xi_i \in I_i \text{, burada } \beta_i = 0 . $$ {#eq:hml-product-condition}
O zaman $\lVert m \rVert_{\mathcal{M}_p} \le C_{p,n} A$ ile $m \in \mathcal{M}_p(\mathbb{R}^n)$'dir. Bütün $\beta \in \{0, 1\}^n$'ler ve bütün $\xi_i \ne 0$ olan bütün $\xi$'ler için $|\xi^\beta \partial^\beta m(\xi)| \le A$ ise bu, başka bir $C_{p,n}$ ile geçerlidir.
:::

Son cümle, $\int_{I_i} |\xi_i|^{-1} d\xi_i = \log 2$ olduğundan çıkar. İspat, iki değişiklikle, @thm:hml-marcinkiewicz teoreminin ispatıdır. Kare fonksiyonunun her dikdörtgen için bir parçası olmalıdır ve basamaklar karışık türevlerin bir integralinden gelir. Birinci değişiklik için bir boyutlu parçaları her değişkende uygular ve rastgele işaretlerin çarpımlarını kullanırız.

$j \in \mathbb{Z}^n$ için $D_j$, sembolü $2^{j_i} \le |\xi_i| < 2^{j_i + 1}$, $i = 1, \dots, n$, kümesi üzerinde $1$, başka yerde $0$ olan operatör olsun. Bu küme $2^n$ dyadik dikdörtgenden oluşur.

::: lemma lem:hml-rectangles (Dikdörtgenler için kare fonksiyonları) {lean="none: new; Mathlib has no Littlewood-Paley theory"}
$1 < p < \infty$ olsun. Yalnızca $p$ ve $n$'ye bağlı, şunu sağlayan $c, C > 0$ vardır:
$$ c \lVert f \rVert_p \le \Big\lVert \Big( \sum_{j \in \mathbb{Z}^n} |D_j f|^2 \Big)^{1/2} \Big\rVert_p \le C \lVert f \rVert_p \qquad (f \in L^2 \cap L^p) . $$ {#eq:hml-rectangles}
:::

::: proof
*Rastgele işaretler.* @def:hlp-rademacher tanımındaki Rademacher fonksiyonlarını $\mathbb{Z}$ ile numaralandırırız. $j \in \mathbb{Z}^n$ ve $t \in [0, 1)^n$ için $r_j(t) = r_{j_1}(t_1) \cdots r_{j_n}(t_n)$ olsun. Bu fonksiyonlar $L^2([0, 1)^n)$'de ortonormaldir. $F = \sum_j a_j r_j$ sonlu bir toplam olsun. Şunu ileri sürüyoruz:
$$ \Big( \sum_j |a_j|^2 \Big)^{1/2} = \lVert F \rVert_2 \le B \lVert F \rVert_1 , \qquad B = B_4^{2n} , $$ {#eq:hml-signs}
burada $B_4$, @thm:hlp-khinchin teoremindeki sabittir. Önce, $\lVert F \rVert_4 \le B_4^n \lVert F \rVert_2$'dir. $n = 1$ için bu, Khinchin eşitsizliğidir. $n > 1$ için $F = \sum_l r_l(t_1) G_l(t_2, \dots, t_n)$ yazın. $t_1$'e göre Khinchin eşitsizliği ve $L^2([0, 1)^{n-1})$'deki üçgen eşitsizliği şunu verir:
$$ \lVert F \rVert_4^4 \le B_4^4 \int \Big( \sum_l |G_l|^2 \Big)^2 \le B_4^4 \Big( \sum_l \lVert G_l \rVert_4^2 \Big)^2 , $$
ve $G_l$'ler için tümevarım kullanırız. Şimdi Hölder eşitsizliği $\lVert F \rVert_2 \le \lVert F \rVert_1^{1/3} \lVert F \rVert_4^{2/3} \le B_4^{2n/3} \lVert F \rVert_1^{1/3} \lVert F \rVert_2^{2/3}$ verir ve bu @eq:hml-signs ifadesidir.

*Üst sınır.* $J$'yi sabit tutalım. $1 \le i \le n$ ve $s \in [0, 1)$ için $R^{(i)}_s$, sembolü $2^l \le |\xi_i| < 2^{l+1}$, $|l| \le J$, için $r_l(s)$, bütün öteki $\xi_i$'ler için $0$ olan operatör olsun. Doğru üzerinde @thm:hlp-sharp şunu verir:
$$ c_p \lVert R_s h \rVert_p \le \Big\lVert \Big( \sum_{|l| \le J} |r_l(s) D_l h|^2 \Big)^{1/2} \Big\rVert_p \le C_p \lVert h \rVert_p . $$
Demek ki kural 4 gereğince $R^{(i)}_s$ operatörünün $L^p(\mathbb{R}^n)$ üzerindeki normu en çok $E = C_p / c_p$'dir. $R^{(1)}_{t_1} \cdots R^{(n)}_{t_n}$ çarpımı $\sum_j r_j(t) D_j$'dir; burada toplam, her $i$ için $|j_i| \le J$ olan bütün $j$'ler üzerindendir. @eq:hml-signs ve $t$'ye göre Hölder eşitsizliği gereğince
$$ \int_{\mathbb{R}^n} \Big( \sum_j |D_j f|^2 \Big)^{p/2} dx \le B^p \int_{[0, 1)^n} \int_{\mathbb{R}^n} \Big| \sum_j r_j(t) D_j f(x) \Big|^p dx \, dt \le B^p E^{np} \lVert f \rVert_p^p . $$
$J \to \infty$ alın ve monoton yakınsaklığı kullanın.

*Alt sınır.* $f \in L^2 \cap L^p$ olsun ve $h$, sonlu ölçülü bir kümenin dışında $0$ olan bir basit fonksiyon olsun. $D_j$'lerin sembolleri, $\mathbb{R}^n$'nin hemen hemen tümünü örten ayrık kümelerin gösterge fonksiyonlarıdır. Demek ki
$$ \Big| \int f \, \overline h \, dx \Big| = \Big| \sum_j \int D_j f \, \overline{D_j h} \, dx \Big| \le \int \Big( \sum_j |D_j f|^2 \Big)^{1/2} \Big( \sum_j |D_j h|^2 \Big)^{1/2} dx . $$
Hölder eşitsizliği ve $p'$ ile $h$ için üst sınır bunu $C \lVert (\sum_j |D_j f|^2)^{1/2} \rVert_p \lVert h \rVert_{p'}$ ile sınırlar. @lem:hip-converse iddiayı verir.
:::

::: proof (@thm:hml-product teoreminin ispatı)
*Hazırlık.* Hemen her yerde $m$, $2^n$ oktanta kısıtlamalarının toplamıdır. Tek tek koordinatların yansımaları normu ve varsayımları korur. Demek ki $(0, \infty)^n$'nin dışında $m = 0$ olduğunu varsayabiliriz. Bir $R$ dikdörtgeni için $S_R$, sembolü $1_R$ olan operatör olsun. Kenarları eksenlere paralel, sınırlı $R_1, \dots, R_N$ dikdörtgenleri için @lem:hlp-intervals gerekir:
$$ \Big\lVert \Big( \sum_l |S_{R_l} f_l|^2 \Big)^{1/2} \Big\rVert_p \le C \, \Big\lVert \Big( \sum_l |f_l|^2 \Big)^{1/2} \Big\rVert_p , $$ {#eq:hml-rectangle-list}
burada $C$ yalnızca $p$ ve $n$'ye bağlıdır. Bu, lemmanın, öteki değişkenler sabit tutularak, değişkenlerde birbiri ardına kullanılmasından ve Tonelli teoreminden çıkar.

*Tek bir dikdörtgen.* $I_i = [a_i, b_i)$, $a_i = 2^{j_i}$ ve $b_i = 2a_i$ ile $R = I_1 \times \dots \times I_n$ olsun. $R$'nin kapanışı üzerinde $\partial^\beta m$'ler süreklidir. Her değişkende analizin temel teoremi $\xi \in R$ için şunu verir:
$$ m(\xi) = \sum_{\beta \in \{0, 1\}^n} \int_{\{\eta_\beta : \, a_i \le \eta_i \le \xi_i\}} \partial^\beta m(\eta_\beta, a) \, d\eta_\beta . $$ {#eq:hml-mixed}
Burada $(\eta_\beta, a)$'nın koordinatları, $\beta_i = 1$ olan yerlerde $\eta_i$, $\beta_i = 0$ olan yerlerde $a_i$'dir ve $\beta = 0$ için terim $m(a)$'dır. $\xi_i$ sayısı yalnızca $\eta_i \le \xi_i$ kesimiyle işe karışır. Demek ki $\xi \in R$'nin bir fonksiyonu olarak $\beta$ için olan terim, $\partial^\beta m(\eta_\beta, a)$ ile şu kümenin gösterge fonksiyonunun çarpımının $\eta_\beta$ üzerinden bir integralidir:
$$ R(\beta, \eta_\beta) = \{\xi \in R : \xi_i \ge \eta_i \text{, eğer } \beta_i = 1\} . $$

*Basit semboller.* $k \ge 1$ olsun. $I_\beta$'nın kapanışını $2^{k|\beta|}$ eşit $Q$ kutusuna böler ve her birinde $|\partial^\beta m(\cdot, a)|$'nın en küçük olduğu bir $\eta_Q$ noktası seçeriz. $\xi \in R$ için şöyle olsun:
$$ m_k(\xi) = \sum_\beta \sum_Q \partial^\beta m(\eta_Q, a) \, |Q| \, 1_{R(\beta, \eta_Q)}(\xi) , \qquad \sum_\beta \sum_Q |\partial^\beta m(\eta_Q, a)| \, |Q| \le 2^n A . $$ {#eq:hml-mixed-steps}
İkinci formül, $\eta_Q$'nun seçimi ve @eq:hml-product-condition nedeniyle geçerlidir. Bunu bütün $i$'ler için $|j_i| \le k$ olan dikdörtgenlerde yapar, başka yerde $m_k = 0$ alırız. $m_k(\xi)$ toplamları @eq:hml-mixed ifadesinin Riemann toplamlarıdır, dolayısıyla $(0, \infty)^n$'nin her noktasında $m_k \to m$'dir. Kural 5 gereğince $\lVert m_k \rVert_{\mathcal{M}_p}$'yi $CA$ ile sınırlamak yeter.

*Bütün dikdörtgenler.* Her $R$ üzerinde, $R_l \subset R$ ve $\sum_l |\delta_{R,l}| \le 2^n A$ ile $m_k = \sum_l \delta_{R,l} 1_{R_l}$'dir. Bu, $2A$ yerine $2^n A$ ile @eq:hml-steps ifadesidir. $f_R = S_R f$ ve $g_R = S_R T_{m_k} f$ olsun. @eq:hml-weights içindeki gibi, Cauchy-Schwarz eşitsizliği ve @eq:hml-rectangle-list şunu verir:
$$ \Big\lVert \Big( \sum_R |g_R|^2 \Big)^{1/2} \Big\rVert_p \le 2^n A C \, \Big\lVert \Big( \sum_R |f_R|^2 \Big)^{1/2} \Big\rVert_p . $$
$F$'nin dönüşümü $1_{(0, \infty)^n} \hat f$ olsun. $m_k$ sembolü kesimlerin sonlu bir toplamıdır, dolayısıyla @prop:hml-polygon gereğince $T_{m_k} f \in L^2 \cap L^p$'dir. Numaraları $j$ olan $R$ için $D_j F = f_R$ ve $D_j T_{m_k} f = g_R$'dir. Demek ki $T_{m_k} f$ ve $F$ için @lem:hml-rectangles, aynı önermeden gelen $\lVert F \rVert_p \le C \lVert f \rVert_p$ ile birlikte, $\lVert T_{m_k} f \rVert_p \le CA \lVert f \rVert_p$ verir.
:::

$n \le 2$ için @eq:hml-mikhlin koşulu @thm:hml-product teoreminin son koşulunu gerektirir, çünkü $|\xi_i| \le |\xi|$ ve $[\frac n2] + 1 = n$'dir. $n \ge 3$ için teoremlerin hiçbiri ötekini içermez. Mikhlin teoremi yalnızca $[\frac n2] + 1$ türev gerektirir, ama her biri en çok $|\xi|^{-|\beta|}$'nın bir sabit katı olmalıdır. @thm:hml-product, her değişkende bir tane olmak üzere $n$ türev gerektirir, ama yalnızca $|\xi^\beta \partial^\beta m|$ sınırlı olmalıdır.

@ex:hml-heat örneğinin $m$ sembolü için $\xi_1 \partial_1 m$, $\xi_2 \partial_2 m$ ve $\xi_1 \xi_2 \partial_1 \partial_2 m$ fonksiyonları $(\xi_1, \xi_2) \mapsto (\lambda \xi_1, \lambda^2 \xi_2)$ altında değişmez ve $0$'ın dışında süreklidir. Demek ki kompakt $\xi_1^4 + \xi_2^2 = 1$ eğrisi üzerindeki değerleriyle sınırlıdırlar. @thm:hml-product gereğince $m$, $1 < p < \infty$ için bir çarpandır ve $u \in \mathcal{S}(\mathbb{R}^2)$ için şunlar geçerlidir:
$$ \lVert \partial_1^2 u \rVert_p \le C_p \lVert \partial_t u - \partial_1^2 u \rVert_p , \qquad \lVert \partial_t u \rVert_p \le (1 + C_p) \lVert \partial_t u - \partial_1^2 u \rVert_p $$ {#eq:hml-heat-estimate}
@exr:hml-heat, $\mathbb{R}^n \times \mathbb{R}$'yi ele alır.

::: check chk:hml-product
1. $m(\xi) = \operatorname{sgn}(\xi_1) \operatorname{sgn}(\xi_2)$, @thm:hml-product teoreminin kapsamında mıdır? @thm:hml-mikhlin teoreminin kapsamında mıdır?
2. $m(\xi) = \operatorname{sgn}(\xi_1 - \xi_2)$, @thm:hml-product teoreminin varsayımlarını sağlar mı? Bir çarpan mıdır?
3. $\xi = (1, 0)$ için ve $\xi = (0, 4)$ için, $(\lambda \xi_1, \lambda^2 \xi_2)$ noktası $\xi_1^4 + \xi_2^2 = 1$ eğrisi üzerinde olacak biçimde $\lambda$'yı bulun.
:::
