---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/03-area-coarea/exercises.md
source_hash: "20cd9c90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{H}^s$ ölçüsünün sabiti @def:hcov-hausdorff içindeki sabittir ve başka bir şey söylenmedikçe $f$ ve $u$ Lipschitz'dir.

::: exercise exr:arco-three-jacobians {level=1}
Her matrisin Jacobi determinantını hem matris ile devriğinin bir çarpımından hem de minörlerden bulun:
$$ \begin{pmatrix} 3 & 4 \end{pmatrix} , \qquad \begin{pmatrix} 1 & 2 \\ 2 & 1 \\ 2 & -2 \end{pmatrix} , \qquad \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix} . $$
:::

::: exercise exr:arco-helix {level=1}
$a > 0$ olmak üzere $\gamma(t) = (a \cos t, a \sin t, bt)$, $0 \le t \le 4\pi$ sarmalının uzunluğunu bulun. Bu uzunluk hangi $b$ değerleri için görüntünün $\mathcal{H}^1$ ölçüsüne eşittir?
:::

::: exercise exr:arco-cone {level=1}
$\{ (x, \frac{h}{r} |x|) : x \in \mathbb{R}^2 , |x| \le r \}$ konisinin alanını $r, h > 0$ için bulun. Koninin tepesi neden bir sorun çıkarmaz?
:::

::: exercise exr:arco-cylinder {level=1}
Yarıçapı $r$ ve yüksekliği $h$ olan dolu bir silindirin ortalama gölgesini @thm:arco-cauchy yardımıyla bulun. Sonra eksenle $\varphi$ açısı yapan bir yöndeki gölgeyi @eq:arco-shadow yardımıyla bulun ve ortalamayı kontrol edin.
:::

::: exercise exr:arco-revolution {level=2}
$\rho \colon [a, b] \to [0, \infty)$ Lipschitz olsun. $\{ (\rho(z) \cos \theta, \rho(z) \sin \theta, z) \}$ yüzeyinin alanının $2\pi \int_a^b \rho \sqrt{1 + \rho'^2} \, dz$ olduğunu gösterin. $[-1, 1]$ üzerinde $\rho(z) = |z|$ için bu alan nedir?
:::

::: exercise exr:arco-constant {level=2}
1. $f \colon \mathbb{R}^m \to \mathbb{R}^N$, $1 \le m \le N$, ölçülebilir bir $E$ kümesi üzerinde sabit olsun. Alan formülünden, $E$ üzerinde hemen her yerde $Jf = 0$ olduğu sonucunu çıkarın.
2. $u(x)$, doğru üzerinde $x$'in $[0, 1]$ aralığına uzaklığı olsun. $A = [-1, 2]$ için alan formülünün her iki tarafını hesaplayın.
:::

::: exercise exr:arco-ball {level=2}
$s_n = \mathcal{H}^{n-1}(S^{n-1})$ olsun. $\omega_n = \frac{s_n}{n}$ eşitliğini $f(x) = |x|$ ile koalan formülünden çıkarın. $f(x) = x_1$ ve $n \ge 2$ ile $\omega_n = \omega_{n-1} \int_{-1}^1 (1 - t^2)^{(n-1)/2} \, dt$ olduğunu gösterin. $\omega_3$ ve $s_3$ değerlerini $\omega_2 = \pi$ eşitliğinden bulun.
:::

::: exercise exr:arco-riesz {level=2}
$B$, $\mathbb{R}^m$'nin birim yuvarı, $u \colon B \to \mathbb{R}$, $u(0) = 0$ olan bir Lipschitz fonksiyonu ve $M$, $u$'nun grafiği olsun. $\int_M |z|^{-s} \, d\mathcal{H}^m(z)$ hangi $s \ge 0$ değerleri için sonludur? Bu integrali $m = 2$ ve $u(x) = |x|$ için hesaplayın.
:::

::: exercise exr:arco-critical {level=2}
$u \colon \mathbb{R}^2 \to \mathbb{R}$ olsun ve $Z$, $u$'nun türevlenebilir ve $Du = 0$ olduğu noktaların kümesi olsun.

1. Hemen her $t$ için $\mathcal{H}^1(Z \cap \{u = t\}) = 0$ olduğunu gösterin.
2. $u(Z)$ kümesinin ölçüsü $0$ olmak zorunda değildir. $C$, $a_k \in \{0, 1\}$ olmak üzere $\sum_{k \ge 1} a_k 3^{-k}$ sayılarının kümesi olsun ve $C \times C$'nin $\sum_k (a_k, b_k) 3^{-k}$ noktasında $v = \sum_k (2a_k + b_k) 4^{-k}$ olsun. $v$'yi @thm:lipf-whitney yardımıyla genişletin.
:::

::: exercise exr:arco-crofton {level=2}
$\Gamma$, düzlemde doğru parçalarının sonlu bir birleşimi olsun. Bunların herhangi ikisi en çok bir noktada kesişir. $\ell$ toplam uzunluk olsun. Şunu gösterin:
$$ \int_{S^1} \int_{e^\perp} \mathcal{H}^0 \big( \Gamma \cap \pi_e^{-1}(q) \big) \, d\mathcal{H}^1(q) \, d\sigma(e) = 4 \ell . $$
Bir doğru parçasıyla başlayın. Sonucu dışbükey bir çokgen için @thm:arco-cauchy ile karşılaştırın. Crofton, rastgele çizilen doğrular için böyle ortalama değerleri inceledi [@crofton1868].
:::

::: exercise exr:arco-pappus {level=2}
$H = \{ (\rho, z) : \rho > 0 \}$, $\mathbb{R}^3$'ün $z$ ekseni etrafında dönsün. $A \subset H$, $0 < |A| < \infty$ olan ölçülebilir bir küme olsun ve $\gamma \colon [a, b] \to H$, uzunluğu $\ell > 0$ olan birebir bir Lipschitz dönüşümü olsun. $\bar\rho_A$ ve $\bar\rho_\gamma$ eksene olan ortalama uzaklıklar olmak üzere, $A$'nın hacmi $2\pi \bar\rho_A |A|$ olan bir cisim, $\gamma$'nın da alanı $2\pi \bar\rho_\gamma \ell$ olan bir yüzey verdiğini gösterin. Sonucu simit için kontrol edin.
:::

::: exercise exr:arco-graph-two {level=2}
$U \subset \mathbb{R}^2$ açık ve $u = (v, w) \colon U \to \mathbb{R}^2$, $C^1$ sınıfından olsun. $\{ (x, u(x)) \} \subset \mathbb{R}^4$ grafiğinin alanını $|Dv|$, $|Dw|$ ve $\det Du$ cinsinden ifade edin. Bu alanı birim disk üzerinde $u(z) = z^2$ için hesaplayın.
:::

::: exercise exr:arco-quartic {level=2 compute=true}
$u(x, y) = (x^2 - 1)^2 + y^2$ olsun. $u = t$ çizgilerinin uzunluklarını $t = \frac14, 1, 2, 4$ için @alg:arco-level-area ile bulun. Sonra bu uzunlukları $x^2 = 1 + \sqrt{t} \cos s$, $y = \sqrt{t} \sin s$ parametrizasyonundan hesaplayın. Çizgi üzerinde $|Du| \le 4 \sqrt{t (1 + \sqrt{t})}$ olduğunu gösterin ve $\delta$'yı seçmek için bunu kullanın. Izgara hangi seviyede çok daha kötüdür ve neden?
:::

::: exercise exr:arco-eilenberg-ball {level=2}
$1 \le k < n$ ve $f(x) = (x_1, \dots, x_k)$ olsun. $\mathbb{R}^n$'nin birim yuvarı ve $s = n$ için @eq:arco-eilenberg eşitsizliğinin sol tarafının sağ tarafına oranını bulun. Bu oranı $(n, k) = (2, 1)$ ve $(3, 1)$ için hesaplayın. Oranın $1$'den küçük olduğunu ve $0 < |A| < \infty$ olan her ölçülebilir $A$ için aynı oranın elde edildiğini gösterin.
:::

::: exercise exr:arco-tube-boundary {level=3}
$F \subset \mathbb{R}^n$ kompakt ve boş olmayan bir küme, $d(x) = d(x, F)$ ve $V(r) = |\{d \le r\}|$ olsun.

1. Hemen her $r > 0$ için $V'(r) = \mathcal{H}^{n-1}(\partial \{d \le r\})$ olduğunu gösterin.
2. $F$ sonlu ve $P(r) = \mathcal{H}^{n-1}(\{d = r\})$ olsun. $r^{1-n} P(r)$'nin $r > 0$ için artmayan olduğunu gösterin.
:::

::: exercise exr:arco-superlevel {level=3}
$u \colon \mathbb{R}^n \to [0, \infty)$, $V(t) = |\{u > t\}|$ bütün $t > 0$ için sonlu olacak şekilde verilsin ve $\{u > 0\}$ üzerinde hemen her yerde $Du \ne 0$ olsun. $V$'nin $0 < a < b$ olan her $[a, b]$ aralığında mutlak sürekli olduğunu ve şu eşitliğin sağlandığını gösterin:
$$ -V'(t) = \int_{\{u = t\}} \frac{1}{|Du|} \, d\mathcal{H}^{n-1} \qquad \text{hemen her sayı için: } t > 0 . $$ {#eq:arco-superlevel}
Bunu $\mathbb{R}^3$'te $u(x) = \max(0, 1 - |x|^2)$ için kontrol edin. Pozitif ölçülü bir seviye kümesi üzerinde $Du = 0$ ise $V$ nasıl davranır?
:::

::: exercise exr:arco-lean {level=3 lean=true}
$f$, ölçülebilir bir $S \subset \mathbb{R}^n$ kümesini $\mathbb{R}^n$'nin içine götürsün, birebir olsun ve $S$'nin her noktasında birebir bir $f'(x)$ türevi bulunsun. $g \ge 0$ için $\int_{f(S)} g = \int_S |\det f'(x)| \, g(f(x)) \, dx$ olduğunu ve $f(S)$'nin ölçüsü $0$ ise $S$'nin ölçüsünün de $0$ olduğunu Lean'de Mathlib ile ispatlayın.
:::

::: exercise exr:arco-weyl {level=4 source=weyl1939b}
$M \subset \mathbb{R}^3$, pürüzsüz bir $N$ birim normal alanı olan, $C^\infty$ sınıfından kompakt gömülü bir yüzey olsun. $K(p)$, $dN_p \colon T_pM \to T_pM$ dönüşümünün determinantı ve $\varepsilon$, @thm:vbd-tubular içindeki gibi bir sayı olsun. $0 < r < \varepsilon$ için şunu gösterin:
$$ |\{ x : d(x, M) \le r \}| = 2r \, \mathcal{H}^2(M) + \frac{2 r^3}{3} \int_M K \, d\mathcal{H}^2 . $$ {#eq:arco-weyl}
Bunu yarıçapı $a$ olan küre için kontrol edin. Simit size $\int K$ hakkında ne söyler?
:::

## Konuşalım

1. Alan formülü neden noktaları sayar ve saymasaydı ne kaybederdiniz?
2. Bir somun ekmeğin yüzeyinin belli bir alanı vardır. Bu alanı gölgelerle ölçmek için ne yaparsınız ve somunda bir delik varsa ne olur?
3. Koalan formülü hangi anlamda Fubini teoremidir?

Proje: dışbükey bir taşın $20$ rastgele yönden, uzaktan fotoğraflarını çekin. Taşın alanını @thm:arco-cauchy yardımıyla tahmin edin ve sonucu kontrol etmek için ikinci bir yöntem düşünün.
