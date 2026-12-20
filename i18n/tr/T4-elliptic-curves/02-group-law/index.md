---
title: Grup işlemi ve Weierstrass denklemleri
source: content/T4-elliptic-curves/02-group-law/index.md
source_hash: "cc80caee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, bir kübiğin iki noktasından bir doğru geçirdi ve üçüncü bir nokta buldu (@thm:cubc-rational-third). $y^2 = x^3 - 2$ üzerinde $P = (3, 5)$ noktasındaki teğet, eğriyi $(129/100, 383/1000)$ noktasında yeniden keser (@prop:cubc-fermat-tangent) ve $P$ ile bu noktadan geçen doğru teğetin kendisidir. İkinci bir adım daha fazlasını verir: $x$ eksenine göre yansıtarak $2P$ bulunur ve $P$ ile $2P$ noktalarından geçen doğru yeni bir rasyonel nokta verir (@fig:glaw-opening).

::: figure fig:glaw-opening {fig=t4-glaw-opening width=0.95}
$y^2 = x^3 - 2$ üzerinde grup işlemi. Solda: $P = (3, 5)$ ve $Q = 2P$ noktalarından geçen kiriş eğriyi üçüncü kez $P * Q$ noktasında keser. Bu noktadan geçen düşey doğru $P + Q = 3P$ noktasını verir ve bu noktada $x = 164323/29241$ olur. Sağda: $P$ noktasındaki teğet eğriyi $P * P$ noktasında keser ve bunun yansıması $2P = (129/100, -383/1000)$ noktasıdır.
:::

Bu bölüm, “üçüncü noktayı bul, sonra yansıt” kuralının, eğrinin noktalarını sıfır elemanı sonsuzdaki $O$ noktası olan bir değişmeli grup yaptığını ispatlar. Birleşme özelliği işin zor kısmıdır ve iki kübiğin kesiştiği dokuz nokta hakkındaki Cayley ve Bacharach teoremine dayanır.

Sonra grup işlemine, bir bilgisayarın her cisim üzerinde çalıştırabileceği formüller verilir. Karakteristik 2 ve 3 için bölüm, diskriminantı $\Delta$ ve j-değişmezi ile birlikte genel Weierstrass denklemini kurar.

Nagell'in algoritması, Fermat'nın $x^3 + y^3 = z^3$ kübiğini $y^2 = x^3 - 432$ eğrisine dönüştürür. $\mathbb{R}$ üzerinde grup bir çember ya da iki çemberdir, $\mathbb{C}$ üzerinde bir simittir. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin grubu dokuz noktalı devirli bir gruptur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- noktaları resimle ve formüllerle toplamak ve iki katını almak;
- bir eliptik eğrinin noktalarının değişmeli bir grup oluşturduğunu ispatlamak;
- Cayley-Bacharach teoremini ifade etmek ve genel konumdaki dokuz nokta için ispatlamak;
- bir Weierstrass denkleminin diskriminantını ve j-değişmezini hesaplamak;
- bir Weierstrass denklemini kısa biçime getirmek ve iki eğrinin ne zaman izomorf olduğuna karar vermek;
- rasyonel bir bükümü olan bir kübiği Weierstrass biçimine getirmek;
- $E(\mathbb{R})$ ve $E(\mathbb{C})$ gruplarını betimlemek ve küçük bir $p$ asalı için $E(\mathbb{F}_p)$ grubunu hesaplamak.

## Ön koşullar

Bölüm 1'den projektif düzlemi (@def:cubc-projective-plane), tekil olmayan kübikleri (@prop:cubc-weierstrass-smooth), bir doğrunun bir kübiği üç noktada kestiği bilgisini (@thm:cubc-line-cubic) ve kiriş-teğet kuralını (@def:cubc-chord-tangent) bilmeniz gerekir. A3'ten [[abelian-group|değişmeli grupları]], [[cyclic-group|devirli grupları]] ve @thm:fab-structure sonucunu bilmeniz gerekir. A5'ten [[finite-field|sonlu cisimleri]] (@thm:ffld-existence) ve [[polynomial-discriminant|polinomun diskriminantını]] (@def:cgal-discriminant) bilmeniz gerekir. N5'ten $\mathbb{C}$ üzerindeki [[elliptic-curve|eliptik eğri]] $y^2 = 4x^3 - g_2x - g_3$ denklemini (@def:ell-elliptic-curve), onun toplama teoremini (@thm:ell-addition) ve [[complex-torus|karmaşık tor]] $\mathbb{C}/\Lambda$ yapısını bilmeniz gerekir.
