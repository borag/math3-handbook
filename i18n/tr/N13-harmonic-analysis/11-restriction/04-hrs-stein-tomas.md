---
title: "Stein ve Tomas teoremi"
source: content/N13-harmonic-analysis/11-restriction/04-hrs-stein-tomas.md
source_hash: "72d22124"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yüzeyin eğriliği varsa Knapp koşulu $q = 2$ için yeterlidir.

::: theorem thm:hrs-stein-tomas (Stein-Tomas teoremi) {lean="none: Mathlib has no surface measures on graphs and no restriction estimates"}
$S$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'de pürüzsüz bir hiperyüzey olsun. $\psi \ge 0$, $S$ üzerinde kompakt destekli pürüzsüz bir fonksiyon olsun, $S$'nin Gauss eğriliği $\operatorname{supp} \psi$'nin her noktasında $0$'dan farklı olsun ve $\mu = \psi\sigma$ olsun. O zaman $1 \le p \le \frac{2(n+1)}{n+3}$ için öyle bir $C$ sabiti vardır ki
$$ \lVert \hat f \rVert_{L^2(\mu)} \le C \, \lVert f \rVert_p \qquad (f \in \mathcal{S}(\mathbb{R}^n)) . $$ {#eq:hrs-stein-tomas}
:::

Bu, **Stein-Tomas teoremi**dir (Stein-Tomas theorem). Birim küre için $\psi = 1$ alırız. @lem:hrs-tt-star gereğince teorem, $s \ge \frac{2(n+1)}{n-1}$ için $\lVert Eg \rVert_{s} \le C \lVert g \rVert_{L^2(\mu)}$ olduğunu da söyler.

::: example ex:hrs-exponents (Küçük $n$ için üsler)
En büyük $p$, $n = 2$ için $\frac65$, $n = 3$ için $\frac43$ ve $n = 4$ için $\frac{10}{7}$'dir. Eşlenik üsler $6$, $4$ ve $\frac{10}{3}$'tür. $n \to \infty$ için ikisi de $2$'ye yakınsar.
:::

## Üs nereden gelir

Bu paragraf ispatın bir parçası değildir. Çekirdeği halkalara ayırırız: $\check\mu = \sum_j K_j$; burada $K_j$, $\check\mu$'nün $|x| = 2^j$ yakınındaki parçasıdır (@fig:hrs-pieces). $f \mapsto f * K_j$ için iki sınır hazırdır. $L^1$'den $L^\infty$'a normu en çok $\sup |K_j| \le C 2^{-j(n-1)/2}$'dir. $L^2$'den $L^2$'ye normu $\sup |\hat K_j|$'dir. $\hat K_j$ fonksiyonu, kalınlığı $2^{-j}$ olan bir kabuğa yayılmış $\mu$ ölçüsüdür, dolayısıyla büyüklüğü yaklaşık $2^j$'dir. İkisi arasındaki interpolasyon $L^p$'den $L^{p'}$'ye bir $2^{j e(p)}$ kuvveti verir ve ancak ve ancak $p < \frac{2(n+1)}{n+3}$ ise $e(p) < 0$'dır. Uç noktada $e(p) = 0$'dır ve bütün halkaların sınırları aynı büyüklüktedir. Bunları toplayamayız.

::: figure fig:hrs-pieces {fig=n13-hrs-pieces width=0.95}
Solda: düzlemde $j = 0, 1, 2$ için $2^j \le |x| < 2^{j+1}$ halkaları. Sağda: $n = 2$ ve $n = 3$ için, $j$ halkasının sınırındaki $e(p) = 1 - \frac{n+1}{2} (\frac{2}{p} - 1)$ üssü, $\frac1p$'ye göre. Üs $\frac1p = \frac{n+3}{2(n+1)}$'de, yani $\frac56$'da ve $\frac34$'te $0$'dır.
:::

Demek ki uç nokta başka bir kesim gerektirir. Yalnızca tek bir değişken boyunca keseriz. O zaman öteki değişkenlerde $L^2$'deki sınırın kaybı yoktur ve parçaları Hardy-Littlewood-Sobolev eşitsizliği toplar.

## İspat

::: proof thm:hrs-stein-tomas
*Bir grafiğe indirgeme.* $\operatorname{supp} \psi$'yi, içlerinde $S$'nin bir dönmeden sonra bir @eq:hos-graph grafiği olduğu sonlu çoklukta açık kümeyle örter ve @eq:hos-partition içindeki gibi $\eta_j$ fonksiyonlarını alırız. O zaman $\lVert \hat f \rVert_{L^2(\mu)}^2$, $\lVert \hat f \rVert_{L^2(\eta_j \mu)}^2$ sayılarının toplamıdır. $f$'nin bir dönmesi $\hat f$'yi döndürür ve $\lVert f \rVert_p$'yi değiştirmez. Demek ki $S$'nin tek bir $\{(y, h(y)) : y \in V\}$ grafiği olduğunu varsayabiliriz. Son eksenin yönü her parça için farklı olabilir. $w(y) = \psi(y, h(y)) \, (1 + |\nabla h(y)|^2)^{1/2}$ olsun. Bu, $C_c^\infty(V)$'de bir fonksiyondur ve
$$ \check\mu(x', t) = \int_V e^{2\pi i x' \cdot y} \, e^{2\pi i t h(y)} \, w(y) \, dy \qquad (x' \in \mathbb{R}^{n-1}, \ t \in \mathbb{R}) . $$ {#eq:hrs-slice}

*Tek bir dilim.* Sabit tutulan $t$ için $K_t(x') = \check\mu(x', t)$ olsun ve $\mathbb{R}^{n-1}$ üzerindeki $F$ fonksiyonları için $T_t F = F * K_t$ olsun. @eq:hrs-slice gereğince $K_t$ fonksiyonu $\mathcal{S}(\mathbb{R}^{n-1})$'dedir ve dönüşümü $e^{2\pi i t h} \, w$'dir. Bu, sınırlı bir yoğunluk ile modülü $1$ olan bir çarpanın çarpımıdır. Demek ki Plancherel teoremi şunu verir:
$$ \lVert T_t F \rVert_2 \le \max |w| \, \lVert F \rVert_2 , \qquad \lVert T_t F \rVert_\infty \le \sup |K_t| \, \lVert F \rVert_1 \le C \, |t|^{-(n-1)/2} \, \lVert F \rVert_1 . $$ {#eq:hrs-slice-bounds}
Birinci sınır $t$'ye bağlı değildir. İkincisi @thm:hos-surface-decay teoremidir, çünkü $\check\mu(x) = \hat\mu(-x)$ ve $|(x', t)| \ge |t|$'dir.

*İnterpolasyon.* $p = \frac{2(n+1)}{n+3}$ ve $a = \frac{2}{n+1}$ olsun. O zaman $\frac1p = \frac{1 - a}{2} + a$ ve $\frac{1}{p'} = \frac{1-a}{2}$'dir. $\theta = a$ ile @thm:hip-riesz-thorin gereğince
$$ \lVert T_t F \rVert_{p'} \le C \, |t|^{-a(n-1)/2} \, \lVert F \rVert_p = C \, |t|^{-(1 - a)} \, \lVert F \rVert_p \qquad (t \ne 0) . $$ {#eq:hrs-slice-p}

*Dilimler üzerinden toplam.* $f \in \mathcal{S}(\mathbb{R}^n)$, $f_s(x') = f(x', s)$ ve $\varphi(s) = \lVert f_s \rVert_p$ olsun. O zaman $(f * \check\mu)(\cdot, t) = \int_{\mathbb{R}} T_{t-s} f_s \, ds$'dir. Minkowski eşitsizliği ve @eq:hrs-slice-p gereğince
$$ \lVert (f * \check\mu)(\cdot, t) \rVert_{L^{p'}(\mathbb{R}^{n-1})} \le C \int_{\mathbb{R}} |t - s|^{-(1-a)} \, \varphi(s) \, ds . $$
Sağda $1$ boyutunda $a$ mertebeli kesirli integrali görüyoruz. Üsler @thm:hip-hls teoremine uyar: $\frac1p - \frac{1}{p'} = a$'dır ve $\frac{2}{n+3} < \frac12$ olduğundan $1 < p < \frac1a$'dır. Demek ki
$$ \lVert f * \check\mu \rVert_{p'} \le C \, \lVert \varphi \rVert_{L^p(\mathbb{R})} = C \, \lVert f \rVert_p , $$
ve @lem:hrs-tt-star, uç noktada @eq:hrs-stein-tomas eşitsizliğini verir.

*Daha küçük üsler.* $p = 1$ için sınır $C = \mu(\mathbb{R}^n)^{1/2}$ ile geçerlidir. $f \mapsto \hat f$ dönüşümü $L^1$ üzerinde tanımlıdır ve uç nokta olan $p$ için $L^p$'ye genişler; Kısım 11.1 gereğince iki dönüşüm kesişim üzerinde aynıdır. Riesz-Thorin teoremi aralarındaki bütün $p$'leri verir.
:::

İspat eğriliği yalnızca azalmanın üssü aracılığıyla kullanır. Azalması daha yavaş olan bir yüzey için daha küçük bir $p$ ile bir teorem vardır ve bunu bir koni için @exr:hrs-cone alıştırmasında çıkarırız.

::: check chk:hrs-stein-tomas
1. İspat @eq:hrs-slice-bounds içindeki birinci sınırı $\mathbb{R}^{n-1}$'de Plancherel teoremiyle verir. Orada neden $p = 2$ alıp $s$ üzerinden integral alamayız?
2. Bir hiperdüzlemin bir parçası için hangi adım geçersizdir?
3. $S^2 \subset \mathbb{R}^3$ üzerinde $\hat f = 1$ olsun. Teorem $\lVert f \rVert_{4/3}$ hakkında ne söyler?
:::
