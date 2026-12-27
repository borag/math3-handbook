---
title: "Büyük elek"
source: content/T3-analytic-number-theory/10-large-sieve/index.md
source_hash: "79a97d45"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

100 terimli bir $S(\alpha) = \sum_{n \le 100} a_n \, e(n\alpha)$ toplamı alın; burada $e(x) = e^{2\pi i x}$'tir. @fig:anls-opening, $a_n = \Lambda(n)$ için bunun mutlak değerini gösterir. Tepeler, paydaları küçük kesirlerdedir; $q \le 10$ ve $\gcd(a, q) = 1$ olan 32 tane $\frac aq$ noktasını işaretledik.

::: figure fig:anls-opening {fig=t3-anls-opening width=0.98}
$0 \le \alpha \le 1$ için $\sum_{n \le 100} \Lambda(n) e(n\alpha)$'nın mutlak değeri. Noktalar, paydaları en çok 10 olan 32 kesri gösterir. Bir tepedeki sayı onun kesridir.
:::

Tek bir noktada $N$ terimli bir toplam, aşikâr sınırın izin verdiği kadar büyük olabilir. Bu bölüm, toplamın birçok noktada birlikte ne kadar büyük olabileceğini sorar. Cevap tek bir eşitsizliktir. $a_n$ katsayıları keyfîdir ve yalnız noktalar arasındaki uzaklık rol oynar. Bundan, kısa bir aralıktaki asalları ve ikiz asalları sınırlarız. Eşitsizlik ayrıca bütün $q \le Q$ modüllerinin bütün ilkel karakterlerini aynı anda denetler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- büyük elek eşitsizliğini $N + \frac1\delta$ sabitiyle ispatlamak ve bir sınırı bir matristen devriğine taşımak;
- eşitsizliği bir eleğe dönüştürmek ve bir aralıktaki asalları ve ikiz asalları sınırlamak;
- karakterler için eşitsizliği ve onun maksimumlu çift doğrusal biçimini ifade etmek ve ispatlamak;
- bir Dirichlet polinomunun ve $\zeta(\frac12 + it)$'nin kareler ortalamasını bulmak ve verilen noktalar için en iyi sabiti hesaplamak.

## Ön koşullar

Bölüm 1'den ortalama değerler üzerine teoremi (@thm:ands-mean-value) ve ikinci Mertens formülünü (@thm:ands-mertens) kullanırız. Bölüm 2, $\zeta(s)$ için sonlu bir toplam verir (@lem:anzf-approximation), Bölüm 4 ise karakterleri ve Gauss toplamlarını verir (@thm:anch-gauss-sum). Kısım 10.3, bir kuadratik formun en büyük değerine (@prop:rayleigh-quotient-extremum) ve kotanjantın serisine (@prop:ent-cotangent) gerek duyar. Kısım 10.4, Çin kalan teoremine (@thm:zn-crt-map) gerek duyar.

Önceki gibi $\lVert x \rVert$, $x$ gerçek sayısının en yakın tam sayıya uzaklığıdır. Bir $\sum^*_{a \bmod q}$ toplamı, $q$ modülünde $q$ ile aralarında asal olan sınıfları, $\sum^*_{\chi \bmod q}$ ise $q$ modülündeki ilkel karakterleri dolaşır.
