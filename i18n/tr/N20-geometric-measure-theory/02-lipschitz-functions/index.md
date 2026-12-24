---
title: "Lipschitz fonksiyonları ve Rademacher teoremi"
source: content/N20-geometric-measure-theory/02-lipschitz-functions/index.md
source_hash: "da39cd3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kâğıt tabakasını buruşturup top yapın ve yeniden açın. Kâğıtta birçok kat izi vardır, yine de kâğıt hemen her noktasının yakınında düzdür. Hiçbir uzaklığı sabit bir çarpandan fazla uzatmayan bir dönüşüm bu kâğıda benzer: hemen her noktada bir doğrusal dönüşüm gibi görünür.

Bu, Rademacher teoremidir. Bu teorem Lipschitz dönüşümlerini ölçülerle yapılan geometri için doğru dönüşümler kılar: onları genişletmek kolaydır, limitler altında kararlıdırlar ve kalkülüs onlar için hemen her yerde işler. “Hemen” sözcüğü gereklidir. @fig:lipf-opening, bir noktadan geçen her doğru üzerinde doğrusal olan ama o noktada türevlenebilir olmayan bir fonksiyonu gösteriyor.

::: figure fig:lipf-opening {fig=n20-lipf-opening width=0.95}
(a) $g(x, y) = \frac{x^2 y}{x^2 + y^2}$ fonksiyonunun birim disk üzerindeki grafiği. Grafik, orijinden geçen doğrulardan oluşur. (b) $g$'nin $0$ noktasında, açısı $\theta$ olan yöndeki eğimi; bu eğim $\cos^2 \theta \sin \theta$'dır. $0$ ve $\frac{\pi}{2}$ açılarında eğimi $0$ olan bir doğrusal fonksiyon için eğri, kesikli doğru olurdu.
:::

Geriye kalan sıfır ölçülü küme hakkında ne biliniyor? Doğru üzerinde her sıfır ölçülü küme, bir Lipschitz fonksiyonunun kötü kümesinin içinde kalır. Düzlemde bu, gerçek değerli fonksiyonlar için yanlıştır.

Üç teorem daha Lipschitz dönüşümlerini birer araca dönüştürür. Bir alt küme üzerindeki bir Lipschitz dönüşümü aynı sabitle genişler. Bu dönüşüm, ölçüsü küçük bir kümenin dışında $C^1$ sınıfından bir dönüşüme eşittir. Türevinin birebir olduğu yerde ise, sizin seçtiğiniz bir $t > 1$ çarpanı farkıyla doğrusal olan sayılabilir sayıda parçaya ayrılır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- gerçek değerli bir Lipschitz fonksiyonunu bir metrik uzayın herhangi bir alt kümesinden genişletmek;
- Öklid uzayları arasındaki bir Lipschitz dönüşümünü aynı sabitle genişletmek;
- Rademacher teoremini iki yolla, Stepanov teoremini de ondan yola çıkarak ispatlamak;
- $C^1$ sınıfından bir fonksiyonu kapalı bir kümeden Whitney küpleriyle genişletmek;
- bir Lipschitz dönüşümünün yerine, ölçüsü küçük bir kümenin dışında, $C^1$ sınıfından bir dönüşüm koymak;
- türevi birebir olan bir Lipschitz dönüşümünü, bir $t$ çarpanı farkıyla doğrusal olan parçalara ayırmak;
- Rademacher teoremindeki sıfır ölçülü küme hakkında ne bilindiğini söylemek.

## Ön koşullar

N9'dan: $\mathbb{R}^m$ üzerindeki gerçek değerli fonksiyonlar için Rademacher teoremi (@prop:phj-rademacher). N11'den: zayıf türevler (@def:esb-weak-derivative) ve Morrey eşitsizliği (@thm:esm-morrey). N6'dan: Borel ölçülerinin düzenliliği (@thm:rmk-regular), Egorov teoremi (@thm:mfn-egorov), Vitali örtü lemması (@thm:ldiff-vitali-lemma), Lebesgue noktaları (@thm:ldiff-lebesgue-differentiation), yoğunluk noktaları (@thm:ldiff-density), kalkülüsün temel teoremi (@thm:ldiff-ftc), baskın yakınsaklık (@thm:mct-dominated) ve Tonelli teoremi (@thm:fub-tonelli). A2'den: pozitif bir operatörün karekökü (@thm:spec-square-root).

$\mathbb{R}^n$ ve $\mathbb{R}^N$ üzerindeki $|\cdot|$ normu Öklid normudur ve bir matris için $|M|$, $|Mv|$'nin $v$ birim vektörleri üzerindeki en büyük değeridir. $n$ ya da $m$ harfi tanım kümesinin boyutudur, $N \ge 1$ ise hedef uzayın boyutudur. Açık yuvar için $B(x, r)$, kapalı yuvar için $\overline{B}(x, r)$ yazarız ve $\overline{B}(x, 0) = \{x\}$ olur. Bir $A$ kümesinin Lebesgue ölçüsü $|A|$'dır. Ölçülebilir olmayan bir küme için $|A|$ dış ölçüdür. Bir önermenin, keyfî bir $A$ kümesinin hemen her noktasında geçerli olması, $A$'nın bu önermenin geçerli olmadığı noktalarının ölçüsü $0$ olan bir küme oluşturması demektir. Bir $x$ noktasının boş olmayan bir $F$ kümesine uzaklığı $d(x, F)$'dir.
