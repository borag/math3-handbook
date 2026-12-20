---
title: Normal aileler ve Riemann dönüşüm teoremi
source: content/N5-complex-analysis/10-riemann-mapping/index.md
source_hash: "6668b252"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim diski $-1$ noktasından $0$ noktasına giden yarıçap boyunca kesin. Geriye kalan yarıklı disk, diske benzemez: iki yandan değdiği bir sınır doğru parçası vardır. Buna rağmen, bir karekök ve birkaç Möbius dönüşümüyle kurulan, yarıklı diskten diske bire bir ve örten bir holomorf dönüşüm vardır. @fig:rmt-opening içindeki resim, bu dönüşümün bir kutupsal ızgarayı nasıl taşıdığını gösteriyor. Riemann dönüşüm teoremi, aynı durumun $\mathbb{C}$ dışındaki her basit bağlantılı bölge için geçerli olduğunu söyler. Bölgenin sınırı bir fraktal kadar pürüzlü olabilir ve yine de bir konform dönüşüm onu diskin üzerine götürür.

::: figure fig:rmt-opening {fig=n5-rmt-opening width=1}
(a) $U = \mathbb{D} \setminus (-1, 0]$ yarıklı diski; $U$'nun $f(1/2) = 0$ ve $f'(1/2) > 0$ koşullarını sağlayan Riemann dönüşümü $f$ altında $|w| = 0.25, 0.5, 0.75, 0.9$ çemberlerinin ve on altı yarıçapın ters görüntüleri. (b) Çemberler ve yarıçaplarla birlikte disk.
:::

Genel olarak dönüşümü veren bir formül yoktur, bu yüzden ispat onu başka bir yolla bulmalıdır. İspat, diske giden bire bir dönüşümler arasında bir noktadaki türevi en büyük olanı arar. Bu en büyük değerin var olmasını, holomorf fonksiyonlar için bir kompaktlık teoremi sağlar: N3'teki Arzelà-Ascoli teoreminden gelen, normal aileler üzerine Montel teoremi. Bölüm önce yerel düzgün yakınsaklıkla holomorf fonksiyonlar uzayını kurar, sonra Montel teoremini ve dönüşüm teoremini ispatlar. Bölüm, sınırda olup bitenlerle, Koebe fonksiyonuyla ve dönüşümü hesaplayan bir Koebe yinelemesiyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir açık kümenin holomorf fonksiyonları üzerinde yerel düzgün yakınsaklık metriğini ve onun tamlığını kullanmak;
- holomorf fonksiyonlardan oluşan bir ailenin yerel sınırlı ya da normal olup olmadığına karar vermek ve Montel teoremini uygulamak;
- Riemann dönüşüm teoremini ve normalleştirilmiş dönüşümün tekliğini ifade edip ispatlamak;
- bir bölgenin basit bağlantılı olması için olağan koşulların denk olduğunu ispatlamak;
- yarı düzlemlerin, şeritlerin, sektörlerin ve yarıklı bölgelerin Riemann dönüşümlerini bulmak ve Koebe fonksiyonunu kullanmak;
- bir Riemann dönüşümünü Koebe yinelemesiyle, taban noktadaki türev için sınırlarla birlikte hesaplamak.

## Ön koşullar

Bölüm 9'dan konform dönüşümleri, $\varphi_a$ dönüşümlerini, Schwarz lemmasını ve diskin otomorfizmalarını bilmeniz gerekir (@def:conf-equivalent, @prop:conf-phi, @thm:conf-schwarz-lemma, @thm:conf-disc-automorphisms). Bölüm 7'den Hurwitz teoremini ve onun bire bir fonksiyonlar için sonuçlarını bilmeniz gerekir (@thm:argp-hurwitz, @cor:argp-univalent-limits, @prop:argp-univalent-derivative). Bölüm 4'ten yerel düzgün yakınsaklığı, limitler üzerine Weierstrass teoremini, Cauchy kestirimlerini, Cauchy teoreminin genel biçimini ve maksimum modül ilkesini bilmeniz gerekir (@def:cif-locally-uniform, @thm:cif-weierstrass, @thm:cif-estimates, @thm:cif-general-formula, @thm:cif-maximum-modulus). Bölüm 3'ten basit bağlantılı bölgeleri, bu bölgelerde kökleri ve ilkelleri bilmeniz gerekir (@def:cint-simply-connected, @cor:cint-log-simply-connected, @thm:cint-primitive-exists). N3'ten tam metrik uzayları ve Arzelà-Ascoli teoremini bilmeniz gerekir (@def:cmpl-complete, @thm:asc-arzela-ascoli, @prop:asc-diagonal).
