---
title: "Çok değişkenli holomorf fonksiyonlar ve polidiskler üzerinde Cauchy formülü"
source: content/N15-several-complex-variables/01-holomorphic-functions/index.md
source_hash: "bb77c9c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde $\frac{xy}{x^2 + y^2}$ gerçek fonksiyonunu alın ve ona orijinde 0 değerini verin. $y$'yi sabitleyip $x$'i değiştirin: $x$'in pürüzsüz bir fonksiyonunu görürsünüz. $x$'i sabitleyip $y$'yi değiştirin: $y$'nin pürüzsüz bir fonksiyonunu görürsünüz. Şimdi $y = x$ doğrusu üzerinde orijine yürüyün. Fonksiyon bütün yol boyunca $\frac12$ değerini alır, sonra 0'a sıçrar.

@fig:hsev-real sıçramanın nereden geldiğini gösterir. Fonksiyon, orijinden başlayan her yarı doğru üzerinde sabittir ve farklı yarı doğrularda farklı değerler alabilir. Demek ki iki gerçek değişkenli bir fonksiyon, her değişkene göre pürüzsüz olduğu hâlde sürekli bile olmayabilir.

::: figure fig:hsev-real {fig=n15-hsev-real width=0.8}
$\frac{xy}{x^2 + y^2}$ fonksiyonunun seviye çizgileri, orijinde biten yarı doğrulardır. Kenardaki sayılar, fonksiyonun bunların üzerindeki değerleridir. İki eksen üzerinde değer 0'dır. Orijindeki değer de 0'dır, ama $-\frac12$ ile $\frac12$ arasındaki her sayı, uçlar dahil, orijine istediğiniz kadar yakın noktalarda değer olarak alınır.
:::

Şimdi iki karmaşık değişkenli bir $f(z, w)$ fonksiyonu alın. Her sabit $w$ için $z$'ye göre, her sabit $z$ için de $w$'ye göre holomorf olsun. Aynı şeyi yapabilir mi? Bu bölüm, $f$ her noktanın yakınında sınırlıysa yapamayacağını ispatlar. Genel durum Kısım 4.3'ü bekler.

Araç Cauchy formülüdür. İki değişken için onu iki kez kullanırız. O zaman iki çemberin çarpımı üzerindeki değerler, iki diskin çarpımı üzerindeki değerleri verir. Çemberlerin bu çarpımı sınırın küçük bir parçasıdır: boyutu 2'dir, bütün sınırın boyutu ise 3'tür. Formülden, neredeyse tek değişkendeki gibi, kuvvet serilerini, kestirimleri ve limitleri elde ederiz.

Ama sıfırlar artık yalıtılmış değildir: $zw$'nin sıfırları iki karmaşık doğruyu doldurur. $\bar\partial u = f$ denkleminde bilinmeyen fonksiyondan çok denklem vardır. Son kısım da yuvar ile iki diskin çarpımının farklı olduğunu ispatlar: holomorf hiçbir değişken değiştirmesi birini ötekine dönüştürmez.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $n$ değişkenli holomorf bir fonksiyonun ne olduğunu dört biçimde söylemek ve her birinden ötekilere geçmek;
- bir polidisk üzerindeki holomorf bir fonksiyonu bir simit üzerinde integral olarak yazmak ve bu integrali bir ızgarada hesaplamak;
- bir fonksiyonun kuvvet serisini ve bu serinin yakınsadığı polidiskleri bulmak;
- tek değişkenin hangi teoremlerinin $\mathbb{C}^n$'de geçerli olduğuna karar vermek;
- holomorf dönüşümler için ters fonksiyon teoremini ve kapalı fonksiyon teoremini kullanmak;
- bir diferansiyel formu tiplerine ayırmak ve $\bar\partial u = f$ için koşulu test etmek;
- yuvarın otomorfizmalarını yazmak ve yuvar ile polidiskin biholomorf olmadığını ispatlamak.

## Ön koşullar

N5 tek değişkenli teoriyi verir:

- türev: @def:hol-complex-differentiable, @prop:hol-rules, @def:hol-wirtinger;
- Cauchy'nin teoremleri: @thm:cint-cauchy-disc, @thm:cif-integral-formula, @prop:cif-mean-value, @def:cif-locally-uniform, @thm:cif-weierstrass, @prop:cif-trapezoid-error;
- sıfırlar ve değerler: @thm:cif-identity, @thm:cif-maximum-modulus, @thm:argp-hurwitz, @thm:argp-open-mapping;
- dönüşümler: @thm:conf-schwarz-lemma, @thm:conf-disc-automorphisms, @prop:argp-univalent-derivative.

N2'den @def:multi-index, @thm:c1-implies-differentiable, @thm:chain-rule-rn, @thm:inverse-function, @thm:volume-ball sonuçlarını ve açık kümeler üzerindeki formları @prop:df-wedge-rules, @prop:df-d-product, @thm:d-squared-zero, @thm:pullback-commutes-d ile birlikte kullanırız. N3'ten @thm:mcont-heine-cantor, @prop:nsp-derivative-limit, @thm:asc-arzela-ascoli, @cor:mcont-nearest-point kullanırız. N6'dan @thm:fub-tonelli, @thm:fub-fubini, @prop:cvar-rotation, @thm:cvar-change-of-variables, @thm:cvar-polar, @thm:lsp-holder ve @thm:mct-parameter-derivative kullanırız.

Bir kısımda N7'nin Fréchet uzayları gerekir, @def:lcvx-frechet. $\mathbb{R}^m$'nin altmanifoldları G4'ten gelir, @def:sie-slice-chart. A2'den @lem:inv-block-det, @thm:cip-cauchy-schwarz ve @thm:cip-unitary-equivalent kullanırız.

*Bölge*, bağlantılı olan ve boş olmayan bir açık kümedir. $n$ harfi karmaşık değişkenlerin sayısıdır ve başka bir şey söylenmedikçe $n \ge 1$'dir. $n = 2$ için koordinatları $(z, w)$ ile yazarız. “Pürüzsüz”, $C^\infty$ sınıfından demektir. Programlar `examples/N15/torus/` içindedir.
