---
title: "Fourier dönüşümü yöntemleri ve temel çözümler"
source: content/N9-partial-differential-equations/11-fourier-fundamental/index.md
source_hash: "38b81411"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğru üzerinde $u - u'' = f$'yi çözmek için dönüşümü alın ve $1 + 4\pi^2\xi^2$'ye bölün. N8 bunu yaptı ve bölen hiçbir zaman $0$ değildir. $-u'' = f$ için bölen $\xi = 0$'da, $-u'' - u = f$ için ise $\xi = \pm\frac{1}{2\pi}$ gibi iki noktada sıfırdır (@fig:pfs-opening). Yöntem durur.

::: figure fig:pfs-opening {fig=n9-pfs-opening width=0.95}
(a) $q = 1$, $0$ ve $-1$ için $-\frac{d^2}{dx^2} + q$ operatörlerinin $4\pi^2\xi^2 + q$ sembolleri. (b) Bunların çarpmaya göre tersleri. $q = 1$ için ters sınırlıdır. $q = 0$ için $0$ yakınında, $q = -1$ için $\pm\frac{1}{2\pi} = \pm 0.159$ yakınında integrallenebilir değildir.
:::

Yine de üç denklemin de çözümleri vardır. Daha fazlası doğrudur: her $P \ne 0$ polinomu ve bir yuvarın dışında $0$ olan her pürüzsüz $f$ için $P(\partial)u = f$ denkleminin bir çözümü vardır. $P(\partial)E = \delta$ olan bir $E$ distribüsyonu, $u = E * f$ ile bunların hepsini verir. Bu bölüm $E$'yi ısı, dalgalar, durağan durumlar ve bir tek frekanslı titreşimler için hesaplar, sonra her $P \ne 0$ için $E$'nin var olduğunu ispatlar.

$E$'nin biçimi denklemin ne yaptığını söyler. $E$'nin pürüzsüz olmadığı yerde çözümlerin sıçramaları olabilir. $0$ olduğu yerde bir kaynak hissedilmez.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ısı denkleminin ve $1$, $2$ ve $3$ boyutta dalga denkleminin temel çözümlerini dönüşümle bulmak ve dalga denkleminin geçmişi olmayan yalnızca bir temel çözümünün olduğunu ispatlamak;
- $\mathbb{R}^3$'te Helmholtz denklemini çözmek ve dışa giden dalgayı sonsuzdaki bir koşulla seçmek;
- her $P(\partial) \ne 0$'ın bir temel çözümünün olduğunu, açık bir formülle ispatlamak;
- bir temel çözümden, bütün çözümlerin pürüzsüz olup olmadığına karar vermek;
- dalga tepelerinin ve paketlerin hızını frekans ile dalga sayısı arasındaki bağıntıdan hesaplamak ve periyodik problemleri hızlı Fourier dönüşümüyle çözmek.

## Ön koşullar

N7'den, türevleri ve destekleriyle birlikte distribüsyonları, temel çözümleri (@def:lcvx-fundamental) ve $E * f$ evrişimini (@prop:lcvx-solve) bilmeniz gerekir. N8'den, dönüşümleriyle birlikte ılımlı distribüsyonları (@prop:tdis-rules, @thm:tdis-isomorphism), bir Gauss fonksiyonunun dönüşümünü (@thm:ftr-gaussian) ve dalga denkleminin çarpanlarını (@eq:fpde-wave-factors) bilmeniz gerekir. Bölüm 4, 5 ve 6'dan $\Phi$ fonksiyonunu (@def:pgn-phi), ısı çekirdeğini (@prop:pht-kernel) ve Kirchhoff ile Poisson formüllerini (@thm:pwv-kirchhoff, @thm:pwv-poisson) bilmeniz gerekir.

$u$ distribüsyonunun $\varphi \in C_c^\infty(\mathbb{R}^n)$ test fonksiyonundaki değeri için $\langle u, \varphi \rangle$ yazarız. Karmaşık fonksiyonlar için de iki yerde de doğrusaldır. N8 $u(\varphi)$ yazar. Dönüşüm, önünde bir çarpan olmadan, $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$'tir. Zamanı olan denklemler için $\mathbb{R}^n \times \mathbb{R}$'nin noktaları $(x, t)$'dir ve $\Delta$ yalnızca $x$'e etki eder.
