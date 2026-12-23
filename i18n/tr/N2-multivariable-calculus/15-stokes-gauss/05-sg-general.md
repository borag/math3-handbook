---
title: Genel teoremler ve varsayımları
source: content/N2-multivariable-calculus/15-stokes-gauss/05-sg-general.md
source_hash: "6f2eeb51"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss teoremini temel cisimler için ispatladık. Karşılaştığımız cisimlerin çoğu sonlu sayıda temel cisme kesilebilir, tıpkı Bölüm 13'te düzlem bölgelerini temel bölgelere kestiğimiz gibi (@prop:green-pieces). O zaman teorem bütün cisim için geçerlidir. Her iç yüz iki parçaya aittir ve orada iki dış normal birbirinin tersidir, bu yüzden iç yüzlerden geçen akılar birbirini götürür. Geriye bütün cismin sınırından geçen akı kalır.

::: theorem thm:gauss-general (Gauss teoremi ya da diverjans teoremi) {lean="none: the statement uses closed surfaces made of several patches with the outward normal, which this library has not defined yet"}
$E \subseteq \mathbb{R}^3$, sınırı $\partial E$ her biri sonlu sayıda regüler yüzey yamasından oluşan sonlu sayıda kapalı yüzeyin birleşimi olan kompakt bir küme olsun ve $\partial E$ üzerinde $\mathbf{n}$ dış normali alınsın. $\mathbf{F}$, $E$'yi içeren bir açık küme üzerinde $C^1$ sınıfından bir vektör alanı olsun. O zaman şu eşitlik geçerlidir:
$$ \iint_{\partial E} \mathbf{F} \cdot \mathbf{n} \, dS = \iiint_E \operatorname{div} \mathbf{F} \, dV . $$ {#eq:sg-gauss-general}
:::

@eq:sg-gauss-general formülüne **diverjans teoremi** (divergence theorem) ya da Gauss teoremi denir. Bunu bu genellikte ispatlamıyoruz. $E$, yüzler boyunca buluşan temel cisimlere kesilirse ispat, @thm:gauss-elementary eşitliğinin parçalar üzerinden toplanmasıdır. Teoremdeki her $E$ için bir ispat, ya bulunması zor olabilen böyle bir kesimi ya da G4 Manifoldlar cildinin araçlarını gerektirir. Teorem $\mathbb{R}^n$ içinde de, boyutu $n - 1$ olan bir sınırla geçerlidir.

## Varsayımlar

Teoremin her varsayımı önemlidir. Her birinin yokluğunda neyin bozulduğuna bakalım.

Birincisi, vektör alanı $E$'nin tamamında $C^1$ sınıfından olmalıdır. $\mathbf{E} = \mathbf{x}/\lVert \mathbf{x} \rVert^3$ ters kare alanının diverjansı, @ex:sg-radial gereğince orijin dışında 0'dır. Yarıçapı $a$ olan yuvardan dışarı akısı ise @ex:surf-inverse-square gereğince 0 değil, $4\pi$'dir. Teorem uygulanmaz, çünkü $\mathbf{E}$ yuvarın içinde kalan orijinde tanımlı değildir. Aynısı düzlemde @prop:green-angle-field içindeki açı alanıyla olur.

İkincisi, normal $E$'nin dışına bakmalıdır. İçinde delik olan bir cisimde dış normal, iç sınırda deliğin içine bakar. Orijin çevresinde yarıçapları $a < b$ olan küreler arasındaki [küresel kabuk]{.idx} $E$ için dış normal, dış kürede $\mathbf{x}/b$, iç kürede $-\mathbf{x}/a$'dır. Burada ters kare alanı, $E$'yi içeren bir açık küme üzerinde $C^1$ sınıfındandır ve şu eşitlik geçerlidir:
$$ \iint_{\partial E} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi - 4\pi = 0 = \iiint_E 0 \, dV . $$
Teorem geçerlidir ve dış küreden geçen akı, iç küreden geçen akıya eşittir.

Üçüncüsü, sınır yamalardan oluşmalıdır. Hemen her yerde bir normali olmalı ve akının tanımlı olması için yönlendirilebilir olmalıdır. Bir cismin sınırı dış normalle her zaman yönlendirilebilirdir. Kutuda ya da silindirde olduğu gibi ayrıtlara ve köşelere izin vardır: bunlar yamaların kenarlarında yer alır ve içerikleri sıfırdır.

::: example ex:sg-shell (Bir kabuk)
$E$, $1 \le \lVert \mathbf{x} \rVert \le 2$ kabuğu ve $\mathbf{F} = \lVert \mathbf{x} \rVert^2 \mathbf{x}$ olsun. O zaman @exr:sg-product-rules alıştırmasındaki çarpım kuralı gereğince $\operatorname{div} \mathbf{F} = 3\lVert \mathbf{x} \rVert^2 + \nabla(\lVert \mathbf{x} \rVert^2) \cdot \mathbf{x} = 5 \lVert \mathbf{x} \rVert^2$ olur. Küresel koordinatlarda (@thm:spherical-integral) şu bulunur:
$$ \iiint_E 5 \rho^2 \, dV = \int_0^{2\pi} \int_0^\pi \int_1^2 5 \rho^4 \sin\varphi \, d\rho \, d\varphi \, d\theta = 4\pi (2^5 - 1) = 124\pi . $$
Dış kürede $\mathbf{F} \cdot \mathbf{n} = 2^3 = 8$, iç kürede $\mathbf{F} \cdot \mathbf{n} = -1$'dir. Akılar $8 \cdot 16\pi = 128\pi$ ve $-4\pi$'dir, toplamları $124\pi$'dir.
:::

## Aynı açıdan Stokes teoremi

@thm:stokes-surface aynı yapıya sahiptir: yamalara kesilen bir yüzey ve iç kenarlar üzerindeki eğrisel integrallerin birbirini götürmesi. Varsayımları da aynı türdendir. Vektör alanı yüzey üzerinde $C^1$ sınıfından olmalıdır. $z$ ekseni çevresindeki $(-y, x, 0)/(x^2 + y^2)$ açı alanının birim diskin kenarı boyunca dolaşımı $2\pi$'dir, ama rotasyoneli eksenin dışında $\mathbf{0}$'dır. Teorem uygulanmaz, çünkü alan diskin merkezinde tanımlı değildir. Yüzey yönlendirilebilir olmalı ve kenarı indüklenmiş yönlendirmeyi taşımalıdır.

İki teoremin ve Green teoreminin ortak bir biçimi daha vardır. Her biri, bir türevin bir küme üzerindeki integralinin, kümenin sınırı üzerindeki bir integrale eşit olduğunu söyler; analizin temel teoremi de bir aralık için bunu söyler:
$$ \int_a^b f'(t) \, dt = f(b) - f(a) . $$
Bölüm 16 hepsini tek bir formül olarak yazar: $\int_M d\omega = \int_{\partial M} \omega$.

::: check chk:sg-general
1. $E$, orijin çevresinde yarıçapları 1 ve 3 olan küreler arasındaki cisim olsun. $\mathbf{F} = (x, y, z)$ alanının $E$'den dışarı akısını iki yolla hesaplayın.
2. $\mathbf{E} = \mathbf{x}/\lVert \mathbf{x} \rVert^3$ alanının $[1, 2] \times [-1, 1] \times [-1, 1]$ kutusundan dışarı akısı 0'a eşit midir? Neden?
:::
