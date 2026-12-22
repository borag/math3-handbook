---
title: "Riemann-Roch teoremi"
source: content/G6-riemann-surfaces/06-riemann-roch/index.md
source_hash: "45521ff3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kutupları bir $D$ böleninin izin verdiklerinden fazla olmayan meromorf fonksiyonlar, sonlu $l(D)$ boyutlu bir $L(D)$ vektör uzayı oluşturur. $\mathbb{P}^1$, bir simit ve $y^2 = x^5 - 1$ için $l(D)$'yi Bölüm 5'te bulduk. @fig:rroc-opening sonucu gösterir: noktalar küçük derecelerde $\deg D + 1 - g$ doğrusundan ayrılır, büyük derecelerde ise onun üzerinde kalır. Riemann-Roch teoremi, doğruya olan uzaklığın aynı türden başka bir uzayın boyutu, yani $l(K - D)$ olduğunu söyler; burada $K$ bir kanonik bölendir. Bu tek formülle cinsi $0$ olan bütün yüzeyleri, cinsi $1$ olan bütün yüzeyler için denklemleri ve cinsi en az $2$ olan her yüzey üzerinde özel noktaları buluruz.

::: figure fig:rroc-opening {fig=g6-rroc-opening width=1}
$n$ derecesinin fonksiyonu olarak $l(n p)$ boyutu (noktalar) ve $n + 1 - g$ doğrusu (kesikli). (a) $\mathbb{P}^1$, $g = 0$. (b) Bir simit, $g = 1$. (c) $p = \infty$ ile $y^2 = x^5 - 1$ yüzeyi, $g = 2$. Düşey çubuklar doğruya olan uzaklığı gösterir; bu uzaklık $l(K - n p)$'dir.
:::

Kısım 6.1 problemi tablolarla ortaya koyar. Kısım 6.2, Riemann eşitsizliğini diferansiyelleri sayarak ispatlar. Kısım 6.3, verilen Laurent kuyrukları olan bir fonksiyon bulmanın önündeki engeli bir $H^1(D)$ uzayıyla ölçer ve teoremin birinci biçimini ispatlar. Kısım 6.4, rezidüler aracılığıyla bu uzayı bir diferansiyeller uzayıyla özdeşleştirir ve bu, teoremi verir. Kısım 6.5, cins $0$ ve $1$ için, düzlem eğrileri için ve özel bölenler için sonuçlar çıkarır. Kısım 6.6, tek bir noktada mümkün olan kutup mertebelerini inceler. Kısım 6.7, eliptik eğrilere bir bağlantıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $l(D)$'yi $\deg D$ ve $l(K - D)$'den hesaplamak ve ikinci terimin ne zaman $0$ olduğuna karar vermek;
- verilen esas kısımları olan bir meromorf fonksiyonun var olup olmadığına rezidülerle karar vermek;
- ispatın her adımını açıklamak: $H^1(D)$ birinci kohomolojisi, $D$'den $D + p$'ye geçen adım, $h^1(0) = g$ ve Serre dualitesi;
- cinsi $0$ olan bir yüzeyin $\mathbb{P}^1$ olduğunu göstermek ve cinsi $1$ olan bir yüzeyin kübik denklemini bulmak;
- pürüzsüz bir düzlem eğrisinin holomorf diferansiyellerini bulmak ve özel bölenler için Clifford sınırını kullanmak;
- bir noktadaki boşlukları ve ağırlığı elle ve Go paketi `riemannroch` ile bulmak ve hipereliptik yüzeylerin ve iki kuartiğin Weierstrass noktalarının yerini belirlemek.

## Ön koşullar

Bölüm 1'den @thm:rsurf-compact-constant, @prop:rsurf-onto ve pürüzsüz projektif düzlem eğrilerine (@def:rsurf-projective-curve) ihtiyacınız var. Bölüm 2'den bir dönüşümün derecesine, @cor:brc-simple-pole ile birlikte, Riemann-Hurwitz formülüne (@thm:brc-riemann-hurwitz), bir düzlem eğrisinin cinsine (@prop:brc-plane-curve-genus), hipereliptik yüzeylere (@def:brc-hyperelliptic) ve Klein kuartiğine (@prop:brc-klein-automorphisms) ihtiyacınız var. Bölüm 3'ten $\partial$ ve $\bar\partial$ operatörlerine, Stokes teoremine (@eq:sdf-stokes), rezidülere ve rezidü teoremine (@def:sdf-residue, @thm:sdf-residue-theorem), bir diferansiyelin derecesine (@thm:sdf-degree) ve düzlem eğrileri üzerindeki diferansiyellere (@thm:sdf-plane-curve-differentials) ihtiyacınız var. Bölüm 4'ten $\dim \Omega(X) = g$ eşitliğine (@thm:hodg-dimension), $\eta = \bar\partial f$ için ölçüte (@cor:hodg-dbar), kutupları verilen diferansiyellere (@thm:hodg-singularities) ve @thm:hodg-functions-exist teoreminin ispatına ihtiyacınız var. Bölüm 5'ten bölenlere ve doğrusal denkliğe (@def:divl-divisor, @def:divl-linear-equivalence), kanonik bölenlere (@def:divl-canonical), @thm:divl-dimension-bound ile birlikte $L(D)$ uzaylarına, taban noktalarına ve bir doğrusal sistemin dönüşümüne (@thm:divl-linear-system-map) ihtiyacınız var. N5'ten, Bölüm 5'teki gibi, $\wp$ fonksiyonuna ihtiyacınız var.
