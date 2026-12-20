---
title: Lagrange çarpanları
source: content/N2-multivariable-calculus/09-lagrange/index.md
source_hash: "10177667"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 + y^2 = 2$ çemberi üzerinde $xy$ çarpımı nerede en büyüktür? Nokta çemberin üzerinde olmalıdır, bu yüzden bu, Bölüm 7'deki kritik noktalarla ilgili bir soru değildir: $xy$ fonksiyonunun gradyanı yalnızca orijinde sıfırdır ve orijin çemberin üzerinde değildir. @fig:lag-tangency içindeki resim bunun yerine ne olduğunu gösteriyor. $xy = c$ düzey eğrileri hiperbollerdir. Küçük $c$ için çemberi keserler, büyük $c$ için çemberle hiç karşılaşmazlar. Çemberin ulaştığı en büyük $c$ değeri $c = 1$'dir ve bu değere ulaşılan noktalarda $xy = 1$ hiperbolü çembere değer.

::: figure fig:lag-tangency {fig=n2-lagrange-tangency width=0.5}
$x^2 + y^2 = 2$ çemberi ve $f(x, y) = xy$ fonksiyonunun düzey eğrileri. Kesikli $xy = \pm\tfrac12$ eğrileri çemberi keser. $xy = 1$ ve $xy = -1$ eğrileri çembere $(\pm 1, \pm 1)$ noktalarında değer. Bu noktalarda $f$, çember üzerindeki en büyük değeri 1'i ve en küçük değeri $-1$'i alır.
:::

İki eğri birbirine değdiği yerde teğet doğruları aynıdır, dolayısıyla normal doğruları da aynıdır. @prop:chain-gradient-level-set gereğince bir düzey eğrisinin normali gradyanın yönündedir. Yani en iyi noktada $xy$ fonksiyonunun gradyanı ile $x^2 + y^2$ fonksiyonunun gradyanı aynı doğru üzerindedir: biri ötekinin bir $\lambda$ katıdır. Joseph-Louis Lagrange bu resmi bir yönteme dönüştürdü. $f$ fonksiyonunun $g = c$ kümesi üzerindeki uç değerlerini bulmak için $\nabla f = \lambda \nabla g$ ve $g = c$ denklemlerini noktaya ve çarpan denen $\lambda$ sayısına göre çözün. Yöntem kümenin bir parametrizasyonunu gerektirmez; her boyutta ve birkaç kısıtla da işe yarar.

Bu bölüm yöntemi Bölüm 8'deki kapalı fonksiyon teoreminden, önce tek bir kısıt için, sonra birkaç kısıt için ispatlar. Yöntemin nerede geçersiz olduğunu gösterir: kısıtın gradyanının sıfır olduğu noktalarda. Sonra yöntemi bir elipsoidin içindeki en büyük kutuyu ve bir eğrinin en yakın noktasını bulmak ve ortalamalar eşitsizliğini ispatlamak için kullanır. Simetrik bir matrisin özdeğerleri, bir kuadratik formun küre üzerindeki uç değerleri olarak ortaya çıkar. Bölüm, eşitsizlik biçimindeki $g \le c$ kısıtlarıyla ve çarpanın işaretiyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun bir eğri, bir yüzey ya da bir düzey kümesi üzerindeki uç değerlerini, bir ya da birkaç kısıtla, Lagrange yöntemiyle bulmak;
- Lagrange teoremini kapalı fonksiyon teoreminden ispatlamak ve kısıtların gradyanları üzerindeki koşulu açıklamak;
- yöntemin geçersiz olabileceği noktaları bulmak ve bunları ele almak;
- eşitsizlikleri ispatlamak ve simetrik bir matrisin özdeğerlerini bulmak için çarpanları kullanmak;
- $g \le c$ biçimindeki bir bölgede uç değerleri içten ve sınırdan, çarpanın işaretini kullanarak bulmak.

## Ön koşullar

Bu ciltten gradyanı (@def:gradient), zincir kuralını (@thm:chain-rule-rn), $C^1$ sınıfını (@def:class-c1-rn) ve $\mathbb{R}^n$ içinde kritik noktaları ve Fermat kuralını (@def:critical-point, @thm:fermat-rn) bilmeniz gerekir. Ayrıca iki değişkenli ve genel kapalı fonksiyon teoremini (@thm:implicit-function-two-variables, @thm:implicit-function) ve kompakt kümelerde uç değer teoremini (@thm:extreme-value-rn) bilmeniz gerekir. N1'den tek değişkenli Fermat kuralını (@thm:fermat-extremum) bilmeniz gerekir. A1'den satır uzayını, sıfır uzayını ve bunların ortogonalliğini (@prop:fundamental-orthogonality, @thm:complement) ve simetrik matrisleri ve kuadratik formları (@def:symmetric-matrix, @def:quadratic-form, @thm:spectral-real) bilmeniz gerekir.
