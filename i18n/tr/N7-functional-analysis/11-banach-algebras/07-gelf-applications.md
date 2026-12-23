---
title: "Kullanımlar"
source: content/N7-functional-analysis/11-banach-algebras/07-gelf-applications.md
source_hash: "340e2515"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım teoriyi çarpma operatörlerine ve $L^1(\mathbb{R})$ cebirine uygular. Son alt kısım Wiener lemmasını N5'in asal sayı teoremine bağlar.

## Çarpma operatörleri

$K$ kompakt bir Hausdorff uzayı ve $g \in C(K)$ olsun. $C(K)$ Banach uzayı üzerinde $T_g f = g f$ operatörünün spektrumu $g(K)$'dir. $z \notin g(K)$ ise $1/(z - g)$ süreklidir ve $T_{1/(z - g)}$, $z - T_g$'nin tersidir. $z = g(s)$ ise her $(z - T_g) f$, $s$'de sıfırdır, dolayısıyla $1$ sabiti $z - T_g$'nin görüntü kümesinde değildir.

Aynısı $L^2[0, 1]$ üzerinde de geçerlidir ve fonksiyonel hesap bunu açıklar. $M$, $L^2[0, 1]$ üzerinde $x$ ile çarpma olsun (@def:bop-multiplication). $M$ öz-eşleniktir ve @prop:sptr-multiplication gereğince $\sigma(M) = [0, 1]$'dir.

::: corollary cor:gelf-multiplication (Sürekli bir fonksiyonla çarpma)
$g \in C[0, 1]$ olsun ve $L^2[0, 1]$ üzerinde $M_g f = g f$ olsun. O zaman $M_g = g(M)$ ve $\sigma(M_g) = g([0, 1])$ olur.
:::

::: proof
$C[0, 1]$'den $B(L^2[0, 1])$'e $h \mapsto M_h$ dönüşümü doğrusal ve çarpımsaldır; $M_1 = I$ ve $u(x) = x$ için $M_u = M$'dir. $\langle M_h f, k \rangle = \int_0^1 \overline{h f} \, k \, dx = \langle f, M_{\overline{h}} k \rangle$ olduğundan $M_h^* = M_{\overline{h}}$ eşitliğini sağlar. @prop:bop-mult-norm gereğince $\lVert M_h \rVert$, $|h|$'nin esas supremumudur. Sürekli bir $h$ için bu $\max |h|$'dir, çünkü uzunluğu pozitif olan bir aralıkta $|h| > \max |h| - \varepsilon$'dur. @thm:gelf-functional-calculus teoremindeki teklik gereğince her $h \in C[0, 1]$ için $M_h = h(M)$ olur. O zaman @prop:gelf-spectral-mapping, $\sigma(M_g) = g(\sigma(M)) = g([0, 1])$ verir.
:::

::: lean cor:gelf-multiplication
:::

Bu, @exr:sptr-multiplication-continuous alıştırmasının 1. maddesidir, ama şimdi genel teorinin bir sonucu olarak. $M$'nin fonksiyonel hesabı çarpmadır: $\sqrt{M} = M_{\sqrt{x}}$'tir ve $|e^{i t x}| = 1$ olduğundan gerçek $t$ için $e^{i t M} = M_{e^{i t x}}$ üniterdir.

## Doğrunun cebiri

$L^1(\mathbb{R})$ Banach uzayı şu çarpımla bir cebirdir:
$$ (f * g)(x) = \int_{\mathbb{R}} f(x - y) \, g(y) \, dy . $$
Fubini teoremi, integralin hemen hemen her $x$ için yakınsadığını, $f * g = g * f$ olduğunu ve $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$ olduğunu gösterir. Demek ki $L^1(\mathbb{R})$, birimi olmaması dışında, @def:gelf-banach-algebra anlamında değişmeli bir Banach cebiridir. $\mathbb{Z}$ yerine $\mathbb{R}$ ile, $\ell^1(\mathbb{Z})$'nin rolünü oynar.

Her $\xi \in \mathbb{R}$ için $\xi$'deki Fourier dönüşümü, yani
$$ \varphi_\xi(f) = \int_{\mathbb{R}} f(x) \, e^{-i \xi x} \, dx , $$
$|\varphi_\xi(f)| \le \lVert f \rVert_1$ olan sıfırdan farklı doğrusal bir dönüşümdür. Fubini teoremi ve $e^{-i \xi x} = e^{-i \xi (x - y)} e^{-i \xi y}$ eşitliği $\varphi_\xi(f * g) = \varphi_\xi(f) \, \varphi_\xi(g)$ verir. $L^1(\mathbb{R})$ üzerinde sıfırdan farklı her çarpımsal doğrusal dönüşümün bir $\varphi_\xi$ olduğu gösterilebilir. Demek ki karakterler, yerel kompakt olan ve kompakt olmayan $\mathbb{R}$'nin bir kopyasını oluşturur; bu, birimin yokluğunu yansıtır. Gelfand dönüşümü Fourier dönüşümüdür.

Aynısı çember için de geçerlidir. $(f * g)(t) = \frac{1}{2 \pi} \int_0^{2 \pi} f(t - s) g(s) \, ds$ çarpımıyla $L^1(\mathbb{T})$ üzerinde karakterler, $n \in \mathbb{Z}$ için $f \mapsto c_n(f)$ Fourier katsayılarıdır. Demek ki $\mathbb{Z}$ grubunun karakterleri $\mathbb{T}$'yi, $\mathbb{T}$'ninkiler $\mathbb{Z}$'yi ve $\mathbb{R}$'ninkiler $\mathbb{R}$'yi oluşturur. Bu, N8'in bütün yerel kompakt değişmeli gruplar için kurduğu Pontryagin dualitesinin başlangıcıdır.

## Bağlantı: Wiener'in Tauber türü teoremi {#sec:gelf-tauberian link=N5}

Bu alt kısım N5'i kullanır ve kitabın geri kalanı ona bağlı değildir.

Tauber türü bir teorem, bir fonksiyonun bir ortalamasının limitinden başka ortalamalarının limitine geçer. Wiener'in $L^1(\mathbb{R})$ için verdiği biçim şöyledir [@wiener1932]. $k \in L^1(\mathbb{R})$ ve her $\xi \in \mathbb{R}$ için $\varphi_\xi(k) \ne 0$ olsun.

1. $y \in \mathbb{R}$ olmak üzere $x \mapsto k(x - y)$ ötelemeleri, $L^1(\mathbb{R})$'nin yoğun bir alt uzayını gerer.
2. $h$, $\mathbb{R}$ üzerinde sınırlı ve ölçülebilir olsun ve $x \to \infty$ iken $(k * h)(x) \to c \, \varphi_0(k)$ olduğunu varsayalım. O zaman her $g \in L^1(\mathbb{R})$ için $(g * h)(x) \to c \, \varphi_0(g)$ olur.

$L^1(\mathbb{R})$'nin, elemanlarının bütün ötelemelerini içeren kapalı bir alt uzayı kapalı bir idealdir ve bunun karşıtı da doğrudur. Demek ki madde 1, $k$'nin hiçbir kapalı has idealde olmadığını söyler. Varsayım, @thm:gelf-wiener teoreminde olduğu gibi, hiçbir karakterin $k$'de sıfır olmadığını söyler. $L^1(\mathbb{R})$'nin birimi olmadığından ispat Wiener lemmasının yerel bir biçimini de gerektirir ve onu burada vermiyoruz.

Madde 2, 1. maddeden çıkar. $E$, $(g * h)(x) \to c \, \varphi_0(g)$ olan $g \in L^1(\mathbb{R})$ fonksiyonlarının kümesi olsun. Bu bir alt uzaydır ve elemanlarının bütün ötelemelerini içerir. $|(g * h)(x)| \le \lVert g \rVert_1 \lVert h \rVert_\infty$ ve $|\varphi_0(g)| \le \lVert g \rVert_1$ olduğundan kapalıdır. $k$'yi içerir, dolayısıyla 1. madde gereğince $E = L^1(\mathbb{R})$ olur.

Wiener bu teoremi @thm:gz-prime-number teoremini ispatlamak için kullandı. $\psi(x) = \sum_{p^m \le x} \ln p$, asal kuvvetler üzerinden alınan toplam olsun. Asal sayı teoremi $\psi(x) / x \to 1$'den çıkar. $\operatorname{Re} s > 1$ için Euler çarpımı ve bir kısmi toplama şunu verir:
$$ - \frac{\zeta'(s)}{\zeta(s)} = \sum_{p, m} \frac{\ln p}{p^{m s}} = s \int_1^\infty \psi(x) \, x^{-s - 1} \, dx . $$
Wiener 2. maddeyi, $\zeta$'dan kurulan bir $k$ çekirdeğiyle, $h(u) = e^{-u} \psi(e^u)$ fonksiyonuna uyguladı. $\varphi_\xi(k) \ne 0$ koşulu o zaman, gerçek $t \ne 0$ için $\zeta(1 + i t) \ne 0$ önermesine dönüşür; bu da @thm:gz-no-zeros-line teoremidir. @fig:gelf-tauberian içindeki resim, $\operatorname{Re} s = 1$ doğrusu üzerindeki $|\zeta|$'yı kritik doğru üzerindeki $|\zeta|$ ile karşılaştırıyor.

::: figure fig:gelf-tauberian {fig=n7-gelf-tauberian width=0.95}
$2 \le t \le 30$ için $|\zeta(1 + i t)|$ modülü ve aynı aralıkta gri renkle $|\zeta(\frac12 + i t)|$, Euler-Maclaurin toplama yöntemiyle hesaplanmış.
:::

$\operatorname{Re} s = 1$ doğrusu üzerinde modül bu aralıkta $0.3$'ün üstünde kalır, kritik doğru üzerinde ise $t \approx 14.1347$, $21.0220$ ve $25.0109$'da $0$'a ulaşır. @thm:gelf-wiener teoreminin, bir fonksiyonun bir doğru üzerinde sıfırı olmaması koşulu, Wiener'in asal sayılar için gerek duyduğu koşuldur.

::: check chk:gelf-applications
1. $g(s) = s (1 - s)$ için $C[0, 1]$ üzerindeki $T_g$'nin spektrumunu bulun.
2. $[0, 1]$ üzerinde $g(x) = e^{i \pi x}$ olsun. $M_g$'nin üniter olduğunu gösterin ve $\sigma(M_g)$'yi bulun.
3. $f$, $[0, 1]$'in gösterge fonksiyonu olsun. $f * f$'yi bulun ve $\xi \ne 0$ için $\varphi_\xi(f * f) = \varphi_\xi(f)^2$ olduğunu kontrol edin.
:::
