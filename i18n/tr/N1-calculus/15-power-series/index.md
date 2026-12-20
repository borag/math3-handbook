---
title: Kuvvet serileri
source: content/N1-calculus/15-power-series/index.md
source_hash: "f30caf0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$|x| < 1$ için geometrik seri $1 + x + x^2 + \cdots = \frac{1}{1 - x}$ eşitliğini verir ve $|x| \ge 1$ için ıraksar. Bu doğaldır, çünkü $1/(1 - x)$ ifadesi $x = 1$ noktasında tanımlı değildir. Şimdi $x$ yerine $-x^2$ koyun:
$$ 1 - x^2 + x^4 - x^6 + \cdots = \frac{1}{1 + x^2} \qquad\text{şu değerler için: } |x| < 1 . $$
$1/(1 + x^2)$ fonksiyonu $\mathbb{R}$'nin tamamında tanımlı ve pürüzsüzdür, ama seri aynı biçimde $|x| = 1$ noktasında durur. @fig:ps-opening ikisini birden gösterir. İkinci seri, fonksiyonda hiçbir kusur yokken neden durur?

::: figure fig:ps-opening {fig=n1-geometric-partial-sums width=1}
İki geometrik serinin kısmi toplamları. (a) $1/(1 - x)$ ve $\sum x^n$ serisinin $s_2$, $s_5$ ve $s_{10}$ kısmi toplamları. Bunlar $(-1, 1)$ içinde fonksiyonla uyuşur ve fonksiyon $x = 1$ noktasında sınırsız büyür. (b) $1/(1 + x^2)$ ve $\sum (-1)^n x^{2n}$ serisinin 4, 10 ve 20. dereceden kısmi toplamları. Fonksiyonda orada hiçbir kusur olmamasına rağmen, bunlar $|x| = 1$ noktasında fonksiyondan ayrılır.
:::

Bir $\sum c_n x^n$ kuvvet serisi, sonsuz dereceli bir polinomdur. Bu bölüm, bir kuvvet serisinin 0 etrafında simetrik bir aralıkta yakınsadığını ve bu aralığın yarıçapını katsayıların belirlediğini gösterir. Aralığın içinde seri bir polinom gibi davranır: daha küçük aralıklarda düzgün yakınsar ve onun terim terim türevini ve integralini alabilirsiniz. Bu, $\ln(1 + x)$ ve $\arctan x$ serilerini, binom serisini, uç noktalar için Abel teoremini ve $\pi$ sayısının 1000 basamağını verir. Notlar, @fig:ps-opening içindeki soruyu karmaşık sayılarla yanıtlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kuvvet serisinin yakınsaklık yarıçapını bulmak ve iki uç noktayı test etmek;
- bir kuvvet serisinin aralığının içinde terim terim türevini ve integralini almak;
- bir fonksiyonun Taylor serisini bulmak ve serinin fonksiyona yakınsadığını ispatlamak;
- kökleri hesaplamak için binom serisini kullanmak;
- bir serinin bir uç noktadaki toplamını bulmak için Abel teoremini kullanmak;
- kuvvet serilerini çarpmak ve $\pi$ sayısını ispatlanmış bir hata sınırıyla hesaplamak.

## Ön koşullar

Bölüm 4'ten serilere ve testlerine (@def:series-converges, @prop:ser-geometric, @thm:comparison-test, @thm:ratio-test, @thm:alternating-series-test, @def:absolute-convergence) ve Cauchy çarpımına (@thm:cauchy-product) ihtiyacınız var. Bölüm 2 ve 3'ten $\sqrt[n]{n} \to 1$ sonucuna (@prop:seq-nth-root-n) ve üst limite (@def:limsup, @prop:limsup-characterization) ihtiyacınız var. Bölüm 7 ile 11 arasından türevlere (@def:derivative, @thm:derivative-rules, @thm:chain-rule, @def:higher-derivative, @def:class-ck, @prop:zero-derivative-constant), Taylor teoremine (@thm:taylor-lagrange) ve temel teoreme (@thm:ftc-second) ihtiyacınız var. Bölüm 14'ten düzgün yakınsaklığa ve teoremlerine (@def:uniform-convergence, @thm:weierstrass-m-test, @thm:uniform-limit-continuous, @thm:uniform-limit-integral, @thm:uniform-limit-derivative) ihtiyacınız var. $\exp$, $\ln$, $\sin$, $\cos$ ve $\arctan$ fonksiyonları yalnızca örneklerde ve alıştırmalarda görünür. Bunları Bölüm 16 tanımlar ve buradaki hiçbir teorem onlara dayanmaz.
