---
title: "Bağlantı: R^n içinde türevler"
source: content/N3-real-analysis/11-banach-derivatives/09-bder-link-n2.md
source_hash: "b548e1a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bölümün sonuçlarını $\mathbb{R}^n$ uzayları arasındaki dönüşümler için yeniden ifade eder. Bu sonuçları ilk olarak N2 ispatlamıştı. Sonraki bölümler bu kısma dayanmaz.

## R^n içinde Jacobi matrisleri ve ters fonksiyon teoremi {#sec:bder-jacobian link=N2}

N2, $U \subseteq \mathbb{R}^n$ açık olmak üzere $f \colon U \to \mathbb{R}^m$ dönüşümünün [[total-derivative]] kavramını tanımlar (@def:total-derivative), bunun tek olduğunu ispatlar (@thm:total-derivative-unique) ve onu kısmi türevlerin [[jacobian-matrix]] kavramıyla temsil eder (@def:jacobian-matrix, @thm:jacobian-represents-derivative). $\mathbb{R}^n$ üzerindeki her doğrusal dönüşüm sınırlıdır ve bütün normlar denktir. Bu yüzden tam türev, norm seçimi ne olursa olsun, @def:bder-frechet tanımındaki Fréchet türevidir. N2'nin [[directional-derivative]] kavramı (@def:directional-derivative), @sec:bder-gateaux kısmındaki kavramla aynıdır. $\mathbb{R}^n$ içinde bir Gâteaux türevi, kısmi türevlerle verilen doğrusal bir dönüşümdür. @prop:bder-gateaux-not-frechet önermesindeki fonksiyonun bir Gâteaux türevi vardır ama tam türevi yoktur.

N2, kısmi türevleri sürekli olan bir dönüşüme [[class-c1-rn]] der (@def:class-c1-rn) ve bu dönüşümün türevlenebilir olduğunu ispatlar (@thm:c1-implies-differentiable). $\mathbb{R}^n$ içinde bir matrisin operatör normu, elemanlarının maksimumuna denktir. Bu yüzden bu sınıf, @def:bder-c1 tanımındaki sınıftır. Zincir kuralı (@thm:chain-rule-rn), @thm:bder-chain-rule teoreminin matris biçimidir. Ortalama değer eşitsizliği (@thm:mean-value-inequality) ve sıfır türev testi (@prop:zero-derivative-constant-rn), sırasıyla @thm:bder-mean-value ve @prop:bder-zero-derivative sonuçlarının $X = \mathbb{R}^n$ durumlarıdır.

N2, ters fonksiyon teoremini (@thm:inverse-function) $\mathbb{R}^n$ içinde büzülme ilkesiyle (@thm:contraction-rn) ispatlar ve büzülme sabitini türev üzerindeki bir sınırdan bulur (@prop:inv-derivative-contraction). @thm:bder-inverse-function ispatı, $\mathbb{R}^n$ yerine bir Banach uzayı alınmış aynı ispattır. İki nokta değişir. Türevin sınırlı bir tersi olmalıdır; bu, tersinir bir matris için kendiliğinden sağlanır. Tersinir operatörlerin kümesinin açık olması ise Neumann serisinden gelir, çünkü determinant elimizde yoktur. $C^1$ olan ve $C^1$ yerel tersi bulunan bir dönüşüm, N2 anlamında bir yerel difeomorfizmadır (@def:local-diffeomorphism). Kapalı fonksiyon teoremi (@thm:implicit-function) ve $\mathbb{R}^n$ içinde Newton yöntemi (@thm:newton-rn), sırasıyla @thm:bder-implicit-function ve @thm:bder-newton sonuçlarının sonlu boyutlu durumlarıdır.
