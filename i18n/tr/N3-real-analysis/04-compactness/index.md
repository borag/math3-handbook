---
title: Kompaktlık
source: content/N3-real-analysis/04-compactness/index.md
source_hash: "781def0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de, kapalı ve sınırlı bir $[a, b]$ aralığı üzerindeki sürekli bir fonksiyonun bir en büyük değeri vardır ve fonksiyon düzgün süreklidir. Her iki ispat da $[a, b]$ içinde bir dizi alır ve Bolzano ile Weierstrass teoremi (@thm:bolzano-weierstrass) ile yakınsak bir alt diziye geçer. Açık bir aralıkta ya da bütün $\mathbb{R}$ üzerinde her iki sonuç da geçersizdir. Demek ki $[a, b]$ aralığının, $(a, b)$ ve $\mathbb{R}$ kümelerinde bulunmayan bir özelliği vardır. Bu bölüm bu özelliği adlandırır ve her metrik uzayda inceler.

::: figure fig:cpt-opening {fig=n3-cpt-opening width=1}
$[0, 1]$ aralığının bir açık örtüsü ve sonlu bir alt örtüsü. $[0, 1]$ aralığının her $x$ noktasına, onu içeren ve sağa doğru daha geniş bir açık aralık verilir. Bu aralıklardan bir örnek gri renkte çizilmiştir. Renkli çizilen on iki aralık birbiriyle örtüşür ve $[0, 1]$ aralığını zaten örter.
:::

Özelliğin üç biçimi vardır. Bir kümeyi örten her açık küme ailesinin, kümeyi yine örten sonlu bir alt ailesi varsa küme kompakttır. Bu, @fig:cpt-opening ile gösterilmiştir. Kümedeki her dizinin, küme içinde yakınsayan bir alt dizisi varsa küme dizisel kompakttır. Her $\varepsilon > 0$ için yarıçapı $\varepsilon$ olan sonlu sayıda yuvar kümeyi örtüyorsa küme tümüyle sınırlıdır. Bölümün ana teoremi, bir metrik uzayda kompakt olmanın, dizisel kompakt olmanın ve hem tam hem tümüyle sınırlı olmanın aynı anlama geldiğini söyler.

$\mathbb{R}^m$ içinde kompakt kümeler kapalı ve sınırlı kümelerdir. Bu, Heine ve Borel teoremidir ve bölüm onu iki kez ispatlar. Dizi uzaylarında ve fonksiyon uzaylarında kapalı ve sınırlı kümelerin kompakt olması gerekmez: $\ell^2$ uzayının birim vektörleri, yakınsak alt dizisi olmayan sınırlı bir dizi oluşturur. Terimleri uzaklarda küçük olan dizilerden oluşan bir küme, örneğin Hilbert küpü, yine de kompakt olabilir. Kompaktlık sonlu ve sayılabilir çarpımlara geçer. Bölüm, Cantor kümesi ile biter. Bu küme $[0, 1]$ aralığının kompakt bir alt kümesidir, sayılamazdır ve hiçbir aralık içermez.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümenin kompakt olup olmadığına açık örtülerden, dizilerden ya da sonlu $\varepsilon$-ağlarından karar vermek;
- kompakt bir kümenin kapalı ve sınırlı olduğunu ispatlamak ve kompakt olmayan kapalı sınırlı kümeler vermek;
- kompakt bir kümenin bir açık örtüsünün bir Lebesgue sayısını bulmak ve bunu dizilerden örtülere geçmek için kullanmak;
- Heine ve Borel teoremini ispatlamak ve $\ell^2$ uzayının kapalı birim yuvarının kompakt olmadığını göstermek;
- sonlu kesişim özelliğini kullanmak ve kompakt metrik uzayların sayılabilir çarpımlarının kompakt olduğunu ispatlamak;
- Cantor kümesinin noktalarını üçlü basamaklarıyla tanımlamak ve kümenin kompakt, mükemmel ve sayılamaz olduğunu ispatlamak.

## Ön koşullar

Bölüm 1'den metrik uzaylara, yuvarlara, sınırlı kümelere, çapa, dizi uzaylarına ve çarpım metriklerine ihtiyacınız var (@def:ms-metric-space, @def:ms-ball, @def:ms-bounded, @def:ms-diameter, @def:ms-sequence-spaces, @def:ms-product-metric). Bölüm 2'den açık ve kapalı kümelere, limitlere, yalıtılmış noktalara, iç kavramına ve ayrılabilir uzaylara ihtiyacınız var (@def:mtop-open-set, @def:mtop-closed-set, @def:mtop-limit, @thm:mtop-closed-sequential, @def:mtop-isolated-point, @def:mtop-interior, @def:mtop-separable). Bölüm 3'ten Cauchy dizilerine, tam uzaylara ve iç içe kapalı kümelere ihtiyacınız var (@def:cmpl-cauchy, @prop:cmpl-cauchy-bounded, @def:cmpl-complete, @thm:cmpl-closed-subspace, @thm:cmpl-cantor-intersection). N1'den alt dizilere ve Bolzano ile Weierstrass teoremine ihtiyacınız var (@def:subsequence, @thm:bolzano-weierstrass). F1'den sayılabilir ve sayılamaz kümelere ve köşegen yöntemine ihtiyacınız var (@def:countable, @def:uncountable, @thm:cantor-diagonal).
