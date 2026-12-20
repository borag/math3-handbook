---
title: Notlar
source: content/N2-multivariable-calculus/16-differential-forms/notes.md
source_hash: "3c756a52"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Grassmann 1844'te, genişleme nicelikleri için, iki çarpanın yeri değişince işaret değiştiren bir çarpım tanımladı [@grassmann1844]. Bu çarpım, @def:wedge-product ile verilen kama çarpımının ardındaki cebirdir. Poincaré 1887'de birkaç diferansiyel içeren ifadelerin yüzeyler üzerinden integralini aldı [@poincare1887]. Böyle bir integralin yalnızca yüzeyin sınır eğrisine bağlı olması için gereken koşulları çıkardı. Bizim dilimizle bu koşullar $d\omega = 0$ der.

Volterra, 1889'daki iki notunda Green, Gauss ve Stokes teoremlerini her boyutta geçerli tek bir formül olarak yazdı ve ispatın bir zorluk çıkarmadığını söyledi [@volterra1889]. Aynı yılın üçüncü notunda, integrallenebilirlik koşullarının bir formun daha düşük dereceli bir formdan gelmesi için yeterli olduğunu da ispatladı [@volterra1889b]. Bu, Poincaré lemması dediğimiz önermedir. Poincaré bunu on yıl sonra ispatsız olarak ifade etti [@poincare1899]. Samelson bu hikâyeyi anlatır ve lemmanın Volterra'nın adını taşıması gerektiğini savunur [@samelson2001].

Cartan 1899'da diferansiyellerin çarpımlarını $dx \, dy = -dy \, dx$ kuralıyla yazdı. Aynı makalede bir 1-formun türetilmiş ifadesini, yani $dA_1 \, dx_1 + \dots + dA_n \, dx_n$ ifadesini tanımladı [@cartan1899]. Her dereceden formların türevini 1901'de tanımladı [@cartan1901]. $\int_{\partial M} \omega = \int_M d\omega$ genel formülü Cartan'ın 1945 tarihli kitabında yer alır [@cartan1945]. Katz, klasik teoremlerden bu formüle giden yolu anlatır [@katz1979].

De Rham 1931 tarihli tezinde, kapalı bir manifold üzerinde, bütün çevrimler üzerindeki integralleri 0 olan kapalı bir formun tam olduğunu ispatladı [@derham1931]. Bağımsız çevrimler üzerindeki integrallerin verilen herhangi bir değeri alabileceğini de ispatladı. Bugün bu sonuca de Rham teoremi denir ve kohomoloji ile ifade edilir; de Rham bu sözcüğü kullanmamıştı.

## Buradan nereye

G4 Manifoldlar cildi, manifoldlar üzerinde formları tanımlar, sınırı olan manifoldlar için Stokes teoremini ispatlar ve de Rham kohomolojisini kurar. Bu teoride kapalı formlar, tam formlar modülünde, bir uzayın deliklerini ölçer. @exr:df-annulus ve @exr:df-sphere-not-exact bunu delinmiş düzlem ve delinmiş uzay için gösterir. Fizikte elektromanyetik alan, uzay-zaman üzerinde bir 2-form olan $F$'dir ve Maxwell denklemlerinden ikisi tek bir $dF = 0$ denklemi olur.

## Başka kitaplar

[@spivak1965, Bölüm 4], @sec:df-stokes-cubes kısmının kaynağıdır: tekil küpleri, zincirleri ve bunların sınırlarını tanımlar ve zincirler için Stokes teoremini aynı adımlarla ispatlar. Poincaré lemmasını da koni operatörüyle ispatlar. [@munkres1991], manifoldlara geçmeden önce $\mathbb{R}^n$ üzerinde formları alterne tensörlerle geliştirir. [@hubbard2015, Bölüm 6], formları paralelkenarların fonksiyonları olarak tanımlar ve @eq:df-grad-curl-div içindeki gibi iş, akı ve kütle ile ilişkilendirir.

Mathlib'de bir $E$ normlu uzayı üzerindeki bir $k$-form, `E → E [⋀^Fin k]→L[𝕜] F` dönüşümüdür ve dış türev `extDeriv` ile gösterilir. `extDeriv_extDeriv` lemması @thm:d-squared-zero, `extDeriv_pullback` ise @thm:pullback-commutes-d teoremidir [@mathlib2026]. Dışbükey bir küme üzerindeki 1-formlar için Poincaré lemması `Convex.exists_forall_hasFDerivAt_of_fderiv_symmetric` olarak geçer.
