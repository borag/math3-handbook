---
title: "Kürede pürüzsüz kesimler"
source: content/N13-harmonic-analysis/11-restriction/07-hrs-bochner-riesz.md
source_hash: "849a6c33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ortalamalar

$\hat f$'den $f$'yi nasıl geri alırız? $e^{2\pi i x \cdot \xi} \hat f(\xi)$'nin $|\xi| < R$ yuvarı üzerindeki integralini alıp $R \to \infty$ yapabiliriz. Küredeki keskin kesimin yavaş azalan bir çekirdeği vardır. Daha pürüzsüz bir kesimin çekirdeği daha iyidir.

::: definition def:hrs-bochner-riesz (Bochner-Riesz ortalamaları) {lean="none: Mathlib has no Bochner-Riesz means"}
$a \ge 0$ ve $R > 0$ olsun. $f \in \mathcal{S}(\mathbb{R}^n)$ için $a$ mertebeli **Bochner-Riesz ortalaması** (Bochner-Riesz mean) şudur:
$$ B_R^a f(x) = \int_{|\xi| < R} e^{2\pi i x \cdot \xi} \, \Big( 1 - \frac{|\xi|^2}{R^2} \Big)^a \, \hat f(\xi) \, d\xi . $$ {#eq:hrs-bochner-riesz}
:::

$a = 0$ için bu, keskin kesimdir. $|\xi| < 1$ için $m_a(\xi) = (1 - |\xi|^2)^a$ ve $|\xi| \ge 1$ için $m_a(\xi) = 0$ olsun. O zaman $K_a$, $m_a$'nın ters dönüşümü olmak üzere $B_1^a f = f * K_a$'dır. $x \mapsto Rx$ genleşmesi $B_R^a$'yı $B_1^a$'ya dönüştürür. Demek ki bir $\lVert B_1^a f \rVert_p \le C \lVert f \rVert_p$ sınırı, aynı $C$ ile, bütün $B_R^a$'lar için aynı sınırı verir.

Bir $p < \infty$ için böyle bir sınır olduğunu varsayalım. O zaman bütün $f \in L^p$ için $L^p$'de $B_R^a f \to f$'dir. $\hat f \in C_c^\infty(\mathbb{R}^n)$ olan $f$ fonksiyonları için bu geçerlidir, çünkü $\mathcal{S}(\mathbb{R}^n)$'de $(1 - \frac{|\xi|^2}{R^2})^a \hat f(\xi) \to \hat f(\xi)$'dir. Bu fonksiyonlar $L^p$'de yoğundur ve gerisini sınır sağlar.

::: lemma lem:hrs-kernel (Çekirdeğin büyüklüğü) {lean="none: Mathlib has no Bochner-Riesz means"}
$n \ge 2$ ve $a \ge 0$ olsun. O zaman $|K_a(x)| \le C (1 + |x|)^{-(n+1)/2 - a}$'dır.
:::

::: proof
$m_a$ fonksiyonu sınırlıdır ve kompakt desteklidir, dolayısıyla $K_a$ sınırlıdır. $|x| \ge 1$ olsun. $m_a$'yı kürenin yakınındaki ince kabuklara ayırırız. $0 < s \le 1$ için $\sum_{k \ge 0} \varphi(2^k s) = 1$ olan bir $\varphi \in C_c^\infty((\frac12, 2))$ alalım ve $\tilde\varphi(s) = s^a \varphi(s)$ olsun. O zaman
$$ m_a(\xi) = \sum_{k \ge 0} 2^{-ka} \, \varphi_k(\xi) , \qquad \varphi_k(\xi) = \tilde\varphi\big( 2^k (1 - |\xi|^2) \big) . $$ {#eq:hrs-shells}
$k = 0$ ve $k = 1$ olan terimler $C_c^\infty$'dadır, dolayısıyla ters dönüşümleri her kuvvetten daha hızlı azalır. $k \ge 2$ için $\varphi_k$ fonksiyonu, $\frac12 \le |\xi| \le 1$ içinde, kalınlığı $C 2^{-k}$ olan bir kabukta yaşar. Kutupsal koordinatlarda ters dönüşümü $\int_{1/2}^1 \tilde\varphi(2^k(1 - r^2)) \, \hat\sigma(rx) \, r^{n-1} \, dr$'dir. @thm:hos-surface-decay gereğince bu en çok $C \, 2^{-k} |x|^{-(n-1)/2}$'dir. $\Delta^N \varphi_k$ fonksiyonu da radyaldir, aynı kabukta yaşar ve en çok $C_N 2^{2Nk}$'dir. Ters dönüşümü, $\varphi_k$'ninkinin $(-4\pi^2|x|^2)^N$ katıdır. Demek ki ters dönüşüm için $\check\varphi_k$ yazılırsa
$$ |\check\varphi_k(x)| \le C_N \, 2^{-k} \, |x|^{-(n-1)/2} \, \min\Big( 1, \frac{2^{2Nk}}{|x|^{2N}} \Big) . $$ {#eq:hrs-shell-kernel}
$2N > a + 1$ alın ve $2^{-ka} |\check\varphi_k(x)|$'i $k$ üzerinden toplayın. Terimler $2^k = |x|$'e kadar bir geometrik seri gibi büyür, ondan sonra bir geometrik seri gibi azalır. Demek ki toplam en çok $C |x|^{-(n-1)/2} |x|^{-(1 + a)}$'dır.
:::

$a > \frac{n-1}{2}$ ise $K_a \in L^1$'dir ve $B_1^a$ her $L^p$ üzerinde sınırlıdır. Daha küçük $a$ için $p$ üssü $2$'ye yakın olmalıdır. Ne kadar yakın olması gerektiğini çekirdek gösterir. @exr:hrs-critical alıştırmasında, bir $p < 2$ için $\lVert B_1^a f \rVert_p \le C \lVert f \rVert_p$'nin $K_a \in L^p$'yi gerektirdiğini ve bunun $a > \frac np - \frac{n+1}{2}$ koşulu olduğunu gösteririz.
$$ a(p) = n \, \Big| \frac1p - \frac12 \Big| - \frac12 $$ {#eq:hrs-critical}
sayısı *kritik indekstir*.

## Teorem

::: theorem thm:hrs-bochner-riesz (Bochner-Riesz ortalamaları ve kısıtlama) {lean="none: Mathlib has no Bochner-Riesz means"}
$n \ge 2$ olsun ve $1 \le p \le \frac{2(n+1)}{n+3}$ ya da $\frac{2(n+1)}{n-1} \le p \le \infty$ olsun. $a > a(p)$ ise öyle bir $C$ sabiti vardır ki bütün $f \in \mathcal{S}(\mathbb{R}^n)$ ve $R > 0$ için $\lVert B_R^a f \rVert_p \le C \lVert f \rVert_p$'dir.
:::

Düşünce şudur. Çekirdeği halkalara ayırırız. Yarıçapı $2^j$ olan bir halka, kürenin çevresindeki, kalınlığı $2^{-j}$ olan bir kabuğa karşılık gelir. $L^2$'de kısıtlama teoremi $\hat f$'yi kabuktaki her küre üzerinde sınırlar. Halka kütleyi en çok $2^{j+1}$ uzaklığına taşır, dolayısıyla kenarı $2^j$ olan bir küp üzerinde Hölder eşitsizliği bizi $L^2$'den $L^p$'ye geri götürür.

::: proof thm:hrs-bochner-riesz
$R = 1$ alabiliriz. Önce $p \le \frac{2(n+1)}{n+3}$ olsun ve $K = K_a$ yazalım.

*Halkalar.* $\eta \in C_c^\infty(\{\frac12 < |x| < 2\})$ ve $\eta_0 \in C_c^\infty(\{|x| < 2\})$ radyal olsun ve $\eta_0(x) + \sum_{j \ge 1} \eta(2^{-j}x) = 1$ olsun. $\kappa_0 = \eta_0 K$ ve $\kappa_j(x) = \eta(2^{-j}x) K(x)$ olsun. $\kappa_0$ fonksiyonu sınırlıdır ve kompakt desteklidir, dolayısıyla Young eşitsizliği $\kappa_0$ ile evrişimi $L^p$ üzerinde sınırlar. $j \ge 1$ için @lem:hrs-kernel şunu verir:
$$ \lVert \kappa_j \rVert_2^2 \le C \, 2^{jn} \, 2^{-j(n + 1 + 2a)} = C \, 2^{-j(1 + 2a)} . $$ {#eq:hrs-ring-mass}

*$L^p$'den $L^2$'ye.* Sınırlı destekli $f \in L^p$ için şunu iddia ediyoruz:
$$ \lVert f * \kappa_j \rVert_2 \le C \, 2^{-j(1/2 + a)} \, \lVert f \rVert_p . $$ {#eq:hrs-ring-bound}
$f \in \mathcal{S}(\mathbb{R}^n)$ olsun. $\hat\kappa_j$ fonksiyonu radyaldir ve $|\xi| = r$ üzerindeki değeri için $\hat\kappa_j(r)$ yazarız. Plancherel teoremi ve kutupsal koordinatlar şunu verir:
$$ \lVert f * \kappa_j \rVert_2^2 = \int_0^\infty |\hat\kappa_j(r)|^2 \Big( \int_{S^{n-1}} |\hat f(r\omega)|^2 \, d\sigma(\omega) \Big) r^{n-1} \, dr . $$ {#eq:hrs-polar}
$\omega \mapsto \hat f(r\omega)$ fonksiyonu, $r^{-n} f(\frac{x}{r})$'nin dönüşümünün $S^{n-1}$'e kısıtlamasıdır. Bu fonksiyonun $L^p$'deki normu $r^{-n/p'} \lVert f \rVert_p$'dir. @thm:hrs-stein-tomas gereğince içteki integral en çok $C r^{-2n/p'} \lVert f \rVert_p^2$'dir. $r \ge \frac12$ için $r^{-2n/p'}$ çarpanı sınırlıdır. Demek ki integralin bu parçası en çok şudur:
$$ C \lVert f \rVert_p^2 \int_{1/2}^\infty |\hat\kappa_j(r)|^2 r^{n-1} \, dr \le C \lVert f \rVert_p^2 \, \lVert \kappa_j \rVert_2^2 , $$
ve @eq:hrs-ring-mass iddiayı verir.

*$r < \frac12$ olan parça.* Burada $\hat\kappa_j$ küçüktür, çünkü $m_a$, $|\xi| < 1$ üzerinde pürüzsüzdür. Şu geçerlidir:
$$ \hat\kappa_j(\xi) = \int_{\mathbb{R}^n} m_a(\xi - \zeta) \, 2^{jn} \hat\eta(2^j\zeta) \, d\zeta . $$
$\eta$ fonksiyonu orijinin yakınında $0$'dır, dolayısıyla bütün $\beta$'lar için $\int \zeta^\beta \, \hat\eta(\zeta) \, d\zeta = 0$'dır. $m_a(\xi - \zeta)$'dan, $\zeta$'ya göre derecesi $N - 1$ olan Taylor polinomunu çıkarırız. Katsayıları $|\xi| < \frac12$ için sınırlıdır. $|\zeta| \le \frac14$ için fark en çok $C|\zeta|^N$'dir. $|\zeta| \ge \frac14$ için de en çok $C |\zeta|^N$'dir, çünkü $m_a$ sınırlıdır ve polinomun derecesi $N$'den küçüktür. $|\zeta|^N 2^{jn} |\hat\eta(2^j\zeta)|$'nın integrali $C 2^{-jN}$'dir. Demek ki $r < \frac12$ için $|\hat\kappa_j(r)| \le C_N 2^{-jN}$'dir. $r^{n-1-2n/p'}$'nün $(0, \frac12)$ üzerindeki integrali, $p' > 2$ olduğundan sonludur. $N \ge \frac12 + a$ ile $f \in \mathcal{S}(\mathbb{R}^n)$ için iddia çıkar. Sınırlı destekli $f \in L^p$ için yumuşatıcıları ve Fatou lemmasını kullanırız.

*Küpler.* $\mathbb{R}^n$'yi kenarı $2^j$ olan $Q$ küplerine ayırır ve $f = \sum_Q f 1_Q$ yazarız. $(f 1_Q) * \kappa_j$'nin desteği, merkezi aynı ve kenarı $5 \cdot 2^j$ olan $Q^*$ küpünün içindedir. Her nokta $Q^*$ küplerinin en çok $C$ tanesindedir. Demek ki Hölder eşitsizliği ve @eq:hrs-ring-bound gereğince
$$ \lVert f * \kappa_j \rVert_p^p \le C \sum_Q \lVert (f1_Q) * \kappa_j \rVert_p^p \le C \sum_Q \Big( |Q^*|^{\frac1p - \frac12} \lVert (f1_Q) * \kappa_j \rVert_2 \Big)^p \le C \Big( 2^{jn(\frac1p - \frac12)} \, 2^{-j(\frac12 + a)} \Big)^p \sum_Q \lVert f1_Q \rVert_p^p . $$ {#eq:hrs-cubes}
Son toplam $\lVert f \rVert_p^p$'dir. Parantez $2^{-j(a - a(p))}$'dir. $a > a(p)$ için $j$ üzerinden toplam yakınsar ve bu, teoremi $p \le \frac{2(n+1)}{n+3}$ için ispatlar.

*Büyük üsler.* $K$ çekirdeği gerçektir ve çift fonksiyondur, dolayısıyla $f, g \in \mathcal{S}(\mathbb{R}^n)$ için $\int (f * K) \, \overline g \, dx = \int f \, \overline{g * K} \, dx$'tir. Hölder eşitsizliğinin karşıtı gereğince $p$ için sınır $p'$ için sınırı verir ve $a(p') = a(p)$'dir.
:::

::: example ex:hrs-bochner-riesz-three ($\mathbb{R}^3$'te üsler)
$n = 3$ için teorem $p \le \frac43$ ve $p \ge 4$'ü kapsar. $p = \frac43$'te kritik indeks $3 \cdot \frac14 - \frac12 = \frac14$'tür. $p = 1$'de $1$'dir. $p = 2$ için her $a \ge 0$'a izin vardır, çünkü $0 \le m_a \le 1$'dir.

$\frac43$ ile $2$ arasında her halkada interpolasyon yaparız. $0 < a \le 1$ olsun. O zaman $|m_a(\xi - \zeta) - m_a(\xi)| \le C |\zeta|^a$ ve $\int \hat\eta(\zeta) \, d\zeta = 0$'dır. Demek ki bir önceki ispattaki $\hat\kappa_j$ formülü $\sup |\hat\kappa_j| \le C 2^{-ja}$ verir ve bu, halkayı $L^2$ üzerinde sınırlar. $L^{4/3}$ üzerinde normu, @eq:hrs-cubes gereğince, en çok $C 2^{-j(a - 1/4)}$'tür. Riesz-Thorin teoremi gereğince $L^p$ üzerindeki norm en çok $C 2^{-j(a - \frac1p + \frac12)}$'dir ve $j$ üzerinden toplam $a > \frac1p - \frac12$ için yakınsar. $a > 1$ için çekirdek $L^1$'dedir. Sanıdaki $a > \max(a(p), 0)$ aralığı daha geniştir (@rem:hrs-conjectures).
:::

$a = 0$ durumu yuvarın $1_{\{|\xi| < 1\}}$ çarpanıdır. $L^p$ üzerinde sınırlı bir çarpan, $f \mapsto$ ($m \hat f$'nin ters dönüşümü) dönüşümünün $L^p$ üzerinde sınırlı olduğu bir $m$ fonksiyonudur. Yuvarın gösterge fonksiyonu bir $p \ne 2$ için böyle midir? $n \ge 2$ için değildir. Kısım 12.7 bunu, düzlemde birçok yönde ince üçgenler içeren bir kümeyle ispatlar.

::: check chk:hrs-bochner-riesz
1. $n = 1$ için $K_0$ çekirdeği $\frac{\sin(2\pi x)}{\pi x}$'tir. $B_1^0$ hangi $p$'ler için $L^p(\mathbb{R})$ üzerinde sınırlıdır?
2. $L^2(\mathbb{R}^n)$ üzerinde $\lVert B_1^a \rVert$ nedir?
3. @thm:hrs-bochner-riesz teoreminin ispatı $p \le \frac{2(n+1)}{n+3}$ olduğunu nerede kullanır?
:::
