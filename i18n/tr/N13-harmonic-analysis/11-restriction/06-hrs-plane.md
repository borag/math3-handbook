---
title: "Düzlem"
source: content/N13-harmonic-analysis/11-restriction/06-hrs-plane.md
source_hash: "08264ad1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Stein ve Tomas teoreminde yüzey üzerindeki üs $2$'dir. $q < 2$ için Kısım 11.3'ün iki koşulu daha büyük $p$'lere izin verir. Düzlemde bunlar yeterlidir de.

::: theorem thm:hrs-plane (Düzlemdeki eğrilere kısıtlama) {lean="none: Mathlib has no restriction estimates"}
$S$, $\mathbb{R}^2$'de pürüzsüz bir eğri olsun. $\psi \ge 0$, $S$ üzerinde kompakt destekli sürekli bir fonksiyon olsun, $S$'nin eğriliği $\operatorname{supp} \psi$'nin her noktasında $0$'dan farklı olsun ve $\mu = \psi\sigma$ olsun. $1 \le p < \frac43$ ve $1 \le q \le \frac{p'}{3}$ olsun. O zaman öyle bir $C$ sabiti vardır ki
$$ \lVert \hat f \rVert_{L^q(\mu)} \le C \, \lVert f \rVert_p \qquad (f \in \mathcal{S}(\mathbb{R}^2)) . $$ {#eq:hrs-plane}
:::

Çember ve $p = \frac43$ için, @eq:hrs-dual-bounds gereğince ve $E1 \notin L^4$ olduğundan, sınır hiçbir $q$ için geçerli değildir. $p = \frac65$ için $\frac{p'}{3} = 2$'dir ve bu, $n = 2$ için Stein-Tomas teoremidir.

İspat, dual taraftaki üslerin $4$'ten büyük olduğunu kullanır. $Eg$'nin $L^{p'}$'deki normu, $(Eg)^2$'nin bir normunun kareköküdür ve $S$ üzerindeki iki integralin çarpımı, nokta çiftleri üzerinden tek bir integraldir. Bir eğrinin nokta çiftinin, düzleminki gibi, iki parametresi vardır. Demek ki $(Eg)^2$, düzlem üzerindeki bir fonksiyonun dönüşümüdür, artık bir eğri üzerindeki bir ölçünün dönüşümü değildir (@fig:hrs-plane).

::: figure fig:hrs-plane {fig=n13-hrs-plane width=0.95}
Solda: $0 < |m| < 2$ olan bir $m$ noktası, sıra dışında, yalnız bir biçimde birim çemberin iki noktasının toplamıdır. Sağda: çemberin eşit aralıklı $40$ noktasının çiftleri için $\omega + \omega'$ toplamları. Yarıçapı $2$ olan diski doldururlar ve merkezin yakınında ve kenarın yakınında en sıktırlar.
:::

::: proof thm:hrs-plane
*İndirgeme.* $p = 1$ için sınır aşikârdır, dolayısıyla $p > 1$ olsun. $\mu$ ölçüsü sonludur, dolayısıyla Hölder eşitsizliği iddiayı $q = \frac{p'}{3}$'e indirger. @eq:hos-partition içindeki gibi, destekleri küçük olan sonlu sayıda $\eta_j$ fonksiyonu kullanırız. Dönmelerle, $S$'nin kompakt bir $I$ aralığı üzerinde, $I$ üzerinde $|h''| \ge c_0 > 0$ olan bir $\{(s, h(s)) : s \in I\}$ grafiği olduğunu varsayabiliriz. Yansımayla $h'' \ge c_0$ alabiliriz. $\mu$'nün $ds$'ye göre yoğunluğu sınırlıdır. Demek ki @eq:hrs-dual-bounds gereğince
$$ \lVert Eg \rVert_{p'} \le C \, \lVert g \rVert_{L^{q'}(I)} , \qquad Eg(x) = \int_I e^{2\pi i (x_1 s + x_2 h(s))} \, g(s) \, ds , $$ {#eq:hrs-plane-dual}
sınırını $I$ üzerindeki sınırlı $g$ Borel fonksiyonları için ispatlamak yeter. $4 < p' < \infty$ olduğuna dikkat edin.

*Kare.* $D = \{(s, t) \in I \times I : s < t\}$ ve $\Phi(s, t) = (s + t, \, h(s) + h(t))$ olsun. İki integralin çarpımı şudur:
$$ (Eg(x))^2 = 2 \iint_D e^{2\pi i x \cdot \Phi(s, t)} \, g(s) \, g(t) \, ds \, dt . $$
$\Phi$ dönüşümünün $D$ üzerindeki Jacobi determinantı $J(s, t) = h'(t) - h'(s) \ge c_0 (t - s) > 0$'dır. Dönüşüm $D$ üzerinde birebirdir: $s + t = s' + t'$ ve $s < s' < t' < t$ ise $h(s) + h(t) > h(s') + h(t')$'dür, çünkü $h$ kesin dışbükeydir. $D$'nin sınırının ölçüsü $0$'dır. Demek ki $D$'nin içinde $\xi = \Phi(s, t)$ değişken değiştirmesini yapabiliriz (@thm:cvar-change-of-variables). Şunu elde ederiz:
$$ (Eg(x))^2 = 2 \int_{\mathbb{R}^2} e^{2\pi i x \cdot \xi} \, G(\xi) \, d\xi , \qquad G(\Phi(s, t)) = \frac{g(s) \, g(t)}{J(s, t)} , $$ {#eq:hrs-square-plane}
burada $\Phi(D)$'nin dışında $G = 0$'dır.

*Hausdorff-Young.* $r$, $\frac{p'}{2}$'nin eşlenik üssü olsun. O zaman $1 < r < 2$'dir ve @cor:hip-hausdorff-young gereğince $\lVert Eg \rVert_{p'}^2 = \lVert (Eg)^2 \rVert_{p'/2} \le 2 \lVert G \rVert_r$'dir. Ters yönde değişken değiştiririz:
$$ \lVert G \rVert_r^r = \iint_D |g(s)|^r |g(t)|^r \, J(s, t)^{1 - r} \, ds \, dt \le c_0^{1-r} \int_I \int_I |g(s)|^r \, |g(t)|^r \, |s - t|^{-(r-1)} \, ds \, dt . $$ {#eq:hrs-plane-energy}

*Hardy-Littlewood-Sobolev.* Sağda, $\varphi = |g|^r$'ye uygulanmış, $1$ boyutunda $a = 2 - r$ mertebeli kesirli integral vardır. $b = \frac{2}{3 - r}$ olsun. O zaman $\frac1b - \frac{1}{b'} = \frac2b - 1 = a$'dır ve $1 < r < 2$ olduğundan $1 < b < \frac1a$'dır. Demek ki @thm:hip-hls ve Hölder eşitsizliği çift integrali $\lVert \varphi \rVert_b \lVert T_a \varphi \rVert_{b'} \le C \lVert \varphi \rVert_b^2 = C \lVert g \rVert_{rb}^{2r}$ ile sınırlar. $r = \frac{p'}{p' - 2}$ ile şunu buluruz:
$$ rb = \frac{2r}{3 - r} = \frac{p'}{p' - 3} = q' . $$
Hepsi birlikte $\lVert Eg \rVert_{p'}^2 \le C \lVert g \rVert_{q'}^2$ verir ve bu, @eq:hrs-plane-dual eşitsizliğidir.
:::

Eğrilik nerede işe karışır? Jacobi determinantını, iki noktanın uzaklığıyla alttan sınırlar. Bir doğru için $J = 0$'dır ve bütün toplamlar aynı doğru üzerindedir. $\mathbb{R}^3$'te bir yüzeyin nokta çiftlerinin dört parametresi vardır ve her toplam, çiftlerin bütün bir eğrisinden gelir. O zaman kare daha az şey söyler ve bu ispat oradaki problemi çözmez.

::: check chk:hrs-plane
1. $p = \frac54$ için @thm:hrs-plane içindeki en büyük $q$ nedir?
2. Birim çember için @eq:hrs-square-plane içindeki $J$, $|{\sin(\theta' - \theta)}|$ olur. Nerede $0$'dır ve ispat neden küçük yaylar kullanır?
3. $p = \frac43$ için hangi adım geçersizdir?
:::
