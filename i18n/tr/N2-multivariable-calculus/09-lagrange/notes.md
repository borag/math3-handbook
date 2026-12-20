---
title: Notlar
source: content/N2-multivariable-calculus/09-lagrange/notes.md
source_hash: "2680e093"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Joseph-Louis Lagrange çarpanları, mekanik üzerine yazdığı ve tek bir şekil bile içermeyen 1788 tarihli Méchanique analitique adlı kitabında ortaya koydu [@lagrange1788]. Sabit uzunlukta çubuklar ya da bir tel üzerindeki bir boncuk gibi kısıtlı bir cisimler sistemi, kuvvetler kısıtların izin verdiği her harekette iş yapmıyorsa dengededir. Lagrange her kısıtı bir $g = 0$ denklemi olarak yazdı, her $g$'yi bilinmeyen bir çarpanla çarpıp kuvvetlerin işine ekledi ve sonra bütün koordinatları serbest saydı. Bilinmeyen çarpanların, kısıtların uyguladığı kuvvetler olduğu ortaya çıktı; bu, @prop:lag-multiplier-rate önermesindeki değişim hızı yorumuyla aynı okumadır. Lagrange aynı yöntemi sonradan fonksiyonların en büyük ve en küçük değerleri için de kullandı.

Yöntem, koşulları kesinleştirilmeden önce yüz yıldan uzun süre kullanıldı. @sec:lag-theorem kısmındaki ispat, ancak on dokuzuncu yüzyılda ispatıyla birlikte bir teorem hâline gelen kapalı fonksiyon teoremine dayanır. Eşitsizlik kısıtları yirminci yüzyılın planlama problemleriyle birlikte geldi. William Karush, @rem:lag-kkt açıklamasındaki koşulları 1939'da Chicago'daki yüksek lisans tezinde ortaya koydu [@karush1939]. Fritz John, @exr:lag-degenerate alıştırmasındaki zayıf biçimi, $\nabla f$ önünde de bir çarpanla, 1948'de ispatladı; Harold Kuhn ve Albert Tucker ise koşulları 1951'de yayımladı [@kuhn1951]. Karush'un tezi tanınana kadar, yıllarca koşullar yalnızca Kuhn ve Tucker'ın adını taşıdı.

## Buradan nereye

Bölüm 10 çok değişkenli integral teorisini başlatır; Bölüm 11 ise bu bölümle aynı fikir çevresinden gelen Jacobi determinantına ihtiyaç duyar. Geometri ciltleri, gradyanları bağımsız olan $\{\mathbf{g} = \mathbf{c}\}$ kümesini bir manifold olarak tanımlar ve @thm:lagrange-several-constraints teoremindeki koşul, $df$'nin bu manifoldun teğet uzayı üzerinde sıfır olduğunu söyler. Varyasyonlar hesabı, verilen uzunlukta olup en büyük alanı çevreleyen eğri gibi problemler için sayı olmayan, fonksiyon olan çarpanlar kullanır. C4 Optimizasyon cildi Karush, Kuhn ve Tucker koşullarını ispatlar, çarpanların ikinci bir problemin bilinmeyenlerine dönüştüğü dualiteyi inceler ve bu bölümdeki denklemleri algoritmalara çevirir.

## Başka kitaplar

[@spivak1965, Bölüm 5], birkaç kısıtlı teoremi manifoldlar üzerine bir alıştırma olarak ispatlar. [@lebl2023, Bölüm 8], ispatımızın dayandığı kapalı fonksiyon teoremini ispatlar. Mathlib teoremi @exr:lag-degenerate alıştırmasındaki biçimde, `IsLocalExtrOn.exists_multipliers_of_hasStrictFDerivAt` adıyla ifade eder: bir düzey kümesi üzerindeki yerel ekstremumda, $f$'nin ve kısıtların türevlerinin sıfır olmayan bir bileşimi sıfırdır [@mathlib2026].
