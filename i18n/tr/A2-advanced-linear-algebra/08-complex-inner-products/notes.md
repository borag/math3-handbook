---
title: Notlar
source: content/A2-advanced-linear-algebra/08-complex-inner-products/notes.md
source_hash: "a48a5d1a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Charles Hermite, eşlenik simetrik matrislerle 1855'te, Cauchy'nin simetrik matrisler hakkındaki bir teoremine dair kısa bir notta karşılaştı [@hermite1855]. Bu matrislerin özdeğerlerinin gerçek olduğunu ispatladı ve adı onlarla birlikte kaldı. 1907'de Frigyes Riesz [@riesz1907] ve Maurice Fréchet [@frechet1907], Comptes rendus dergisinin aynı sayısında iki not yayımladı. @thm:cip-riesz sonucunu, karesinin integrali sonlu olan fonksiyonların uzayı için ispatladılar.

Otto Toeplitz [@toeplitz1918] 1918'de sayısal değer kümesini tanımladı ve sınırının dışbükey olduğunu ispatladı. Felix Hausdorff [@hausdorff1919] bir yıl sonra dışbükeylik ispatını tamamladı. John von Neumann, kuantum mekaniği üzerine 1932 tarihli kitabında karmaşık iç çarpım uzayının aksiyomlarını verdi [@vonneumann1932] ve doğrusal yuvayı ilk sıraya koydu. Paul Dirac iç çarpımı, bir “bra” ile bir “ket”ten oluşan bir ayraç olarak $\langle u | v \rangle$ biçiminde yazdı [@dirac1939] ve eşleniği sola koydu. Fizik bu sırayı korudu. Mathlib fiziği izler.

Joseph Fourier, 1822'de bir çubuktaki ısıyı sinüs ve kosinüs serilerine açtı [@fourier1822]. Carl Friedrich Gauss, ayrık dönüşüm için hızlı yöntemi 1805 dolaylarında, asteroit yörüngelerini gözlemlere uydurmak için buldu, ama yayımlamadı. James Cooley ve John Tukey onu 1965'te yeniden buldu [@cooley1965]. Heideman, Johnson ve Burrus tarihçesini Gauss'a kadar götürdü [@heideman1984].

## Buradan nereye

Bölüm 9 spektral teoremi ispatlar: bir operatörün özvektörlerden oluşan bir ortonormal tabanı ancak ve ancak operatör normal ise, yani $T^*T = TT^*$ ise vardır. Sonra kutupsal ayrışımı ve tekil değer ayrışımını kurar. Bölüm 10, tanımın 3. maddesindeki pozitiflik koşulunu bırakır ve geriye kalan çift doğrusal ve kuadratik formları inceler.

N2'de bir fonksiyonun gradyanı, @sec:cip-riesz kısmında söylendiği gibi, türevinin Riesz vektörüdür. P3'te bir dağılımın karakteristik fonksiyonu bir Fourier dönüşümüdür. C1'de @exr:cip-fft ile gelen hızlı Fourier dönüşümü, polinomların ve büyük tam sayıların çarpımı için bir araç olur.

## Başka kitaplar

Axler [@axler2024] konuları aynı sırayla işler ve doğrusal yuvayı ilk sıraya koyar (bkz. @pit:cip-order). Halmos [@halmos1958], eşlenik operatöre ve dual uzaya koordinatsız bir bakış sunar. Roman [@roman2008], Riesz temsilini ve gerçek ile karmaşık durumları yan yana ele alır. Horn ve Johnson [@hornjohnson2013] ise matris olguları için başvuru kaynağıdır.
