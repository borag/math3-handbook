---
title: "Bergman çekirdeği ve CR geometrisi"
source: content/N15-several-complex-variables/11-bergman-kernel/index.md
source_hash: "4743aa8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $\Omega$ bölgesi üzerinde $\int_\Omega \lvert f \rvert^2 \, d\lambda \le 1$ olan bütün holomorf $f$ fonksiyonlarını alın ve bir $a \in \Omega$ noktasını sabit tutun. $\lvert f(a) \rvert$ ne kadar büyük olabilir? Birim disk üzerinde ve gerçek $a$ için en iyi fonksiyon şudur:
$$ f_a(z) = \frac{1 - a^2}{\sqrt\pi \, (1 - a z)^2} , \qquad f_a(a) = \frac{1}{\sqrt\pi \, (1 - a^2)} . $$ {#eq:berg-disc-best}
@fig:berg-extremal bu fonksiyonlardan ikisini gösteriyor. İntegrali en çok 1 olan hiçbir fonksiyon kesikli eğrinin üstüne çıkamaz ve her $f_a$ bu eğriye $a$ noktasında değer.

::: figure fig:berg-extremal {fig=n15-berg-extremal width=0.75}
Gerçek eksen üzerinde birim disk: $a = 0$ için en iyi fonksiyon, $a = \frac12$ için en iyi fonksiyon ve her $x$ noktasındaki olabilecek en büyük değer (kesikli).
:::

En büyük değerin karesi, $K_\Omega(a, a)$ *Bergman çekirdeğidir*. Biholomorf bir dönüşüm onu yalnızca bir çarpanla, Jacobi determinantının mutlak değerinin karesiyle değiştirir. Demek ki çekirdek $\Omega$'nın geometrisini taşır: bütün otomorfizmaların koruduğu bir metrik verir ve sınırda, Levi formunun belirlediği bir hızla büyür.

Bölümün ikinci yarısı sınırın kendisi üzerinedir. $\mathbb{C}^n$'deki bir gerçek hiperyüzey, Cauchy-Riemann denklemlerinin bir kısmını korur. Bunların çözümleri CR fonksiyonlarıdır ve uygun varsayımlar altında bunlar holomorf fonksiyonların sınır değerleridir. Bu denklemlerden birinin, sağ tarafı pürüzsüz olduğu hâlde, hiç çözümü yoktur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- karesi integrallenebilen holomorf fonksiyonların uzayının neden yeniden üreten bir çekirdeği olduğunu açıklamak ve çekirdeği ortogonal bir tabandan hesaplamak;
- iki bölgenin biholomorf olmadığını dönüşüm kuralıyla göstermek;
- Bergman metriğini tanımlamak ve onun değişmez, uygun bölgeler üzerinde de tam olduğunu ispatlamak;
- çekirdeğin güçlü sözde dışbükey bir sınır noktasındaki büyümesini bulmak;
- bir hiperyüzeyin teğetsel Cauchy-Riemann denklemlerini yazmak ve bir fonksiyonun CR fonksiyonu olup olmadığını test etmek;
- CR fonksiyonlarını bütün bir sınırdan ve Levi formu pozitif olan bir parçadan genişletmek;
- Lewy denkleminin bazı pürüzsüz sağ taraflar için çözümü olmadığını ispatlamak.

## Ön koşullar

Bölüm 1'den şunları kullanıyoruz:

- ortalama değerler ve kestirimler: @eq:hsev-mean, @eq:hsev-l2-mean, @eq:hsev-l2-bound, @prop:hsev-estimates;
- limitler ve teklik: @thm:hsev-weierstrass, @thm:hsev-montel, @thm:hsev-identity, @thm:hsev-maximum, @prop:hsev-osgood;
- dönüşümler: @prop:hsev-jacobian, @thm:hsev-inverse, @prop:hsev-automorphisms, @thm:hsev-cartan, @thm:hsev-poincare.

Bölüm 2'den @thm:hart-laurent, @prop:hart-transform, @eq:hart-pompeiu-compact ve @thm:hart-compact sonuçlarını kullanıyoruz. Bölüm 4'ten şunları kullanıyoruz:

- Levi formu, @prop:plsh-levi-form, bununla birlikte @eq:plsh-levi-map, @lem:plsh-change ve @eq:plsh-ball örneği;
- @prop:plsh-calculus, güçlü sözde dışbükey noktalar, @def:plsh-strong, bununla birlikte @lem:plsh-strong ve @eq:plsh-second-order.

Bölüm 5, $\bar\partial$-denkleminin, bir üst sınırı sağlayan pürüzsüz çözümlerini, @thm:dbar-smooth, ayrıca @lem:dbar-vanish ve @def:dbar-minimal sonuçlarını verir.

N7'den Hilbert uzaylarını kullanıyoruz: @thm:hilb-riesz-frechet, @thm:hilb-parseval, @thm:hilb-decomposition. N6'dan @thm:lsp-riesz-fischer, @thm:mct-fatou, @thm:fub-fubini ve @thm:cvar-change-of-variables sonuçlarını kullanıyoruz. N5'ten @prop:cint-green, @thm:harm-schwarz-reflection, @prop:gz-beta-gamma ve @thm:rmt-riemann-mapping sonuçlarını kullanıyoruz. G4, pürüzsüz kesme fonksiyonlarını verir, @prop:pou-cutoff.

Önceki gibi $\Delta$ birim disk, $B_n$ $\mathbb{C}^n$'deki birim yuvar, $\langle z, w \rangle = \sum z_j \bar w_j$ ve $\lambda$ Lebesgue ölçüsüdür. Fonksiyonların $(g, f)$ iç çarpımı $f$'ye göre doğrusaldır. Programlar `examples/N15/bergman/` içindedir.
