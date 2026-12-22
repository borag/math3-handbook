---
title: Konform dönüşümler ve Möbius dönüşümleri
source: content/N5-complex-analysis/09-conformal/index.md
source_hash: "b06b8b1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Türevi sıfırdan farklı olan holomorf bir fonksiyon açıları korur. Bir $a$ noktasının yakınında, düzlemi döndüren ve ölçekleyen $f'(a)$ ile çarpma gibi davranır. Bu yüzden $a$ noktasında belli bir açıyla kesişen iki eğri, $f(a)$ noktasında aynı açıyla kesişen iki eğriye gider. Bu tür dönüşümlere konform denir. Bir bölgeyi başka bir bölgenin üzerine konform olarak götüren bir dönüşüm, bir problemi zor olduğu bölgeden kolay olduğu bölgeye taşımamızı sağlar.

@fig:conf-opening mühendisliği değiştiren bu türden bir dönüşümü gösteriyor. Joukowski dönüşümü $z \mapsto z + \frac1z$, $0$ merkezli çemberleri elipslere götürür. $-1$ noktasından geçen ve $1$ noktasını içeren bir çemberi, keskin bir kenarı olan kapalı bir eğriye, yani bir kanat profiline götürür. Bir çemberin çevresindeki hava akışı kapalı biçimde bilinir ve dönüşüm onu kanadın çevresindeki akışa taşır.

::: figure fig:conf-opening {fig=n5-conf-opening width=0.66 panels=2}
(a) $-1$ noktasından geçen ve $1$ noktasını içeren, merkezleri $0.1 + 0.1i$, $0.15 + 0.2i$ ve $0.05 + 0.25i$ olan çemberler ve birim çember (kesikli). (b) Bunların $J(z) = z + \frac1z$ Joukowski dönüşümü altındaki görüntüleri. Dönüşüm birim çemberi $[-2, 2]$ doğru parçasına, üç çemberi de kanat profillerine götürür. $J'(-1) = 0$ olduğundan her profilin $J(-1) = -2$ noktasında keskin bir kenarı vardır.
:::

Genişletilmiş düzlemin en basit konform dönüşümleri, $z \mapsto \frac{az + b}{cz + d}$ biçimindeki Möbius dönüşümleridir. Bunlar bileşke ve ters alma altında kapalı bir aile oluşturur ve $2 \times 2$ matrislere karşılık gelir. Çemberleri ve doğruları çemberlere ve doğrulara götürürler. Herhangi üç noktayı herhangi üç noktaya gönderen bir Möbius dönüşümü de her zaman vardır. Bunlarla diskin kendi üzerine bütün konform dönüşümlerini buluruz ve Schwarz lemması başka dönüşüm olmadığını gösterir. Lemma ayrıca disk üzerinde, diskin kendi içine giden hiçbir holomorf dönüşümün artıramayacağı bir uzaklık verir.

Bölümün ikinci yarısı bir katalogdur. Kuvvetler, üstel fonksiyon, sinüs ve Joukowski dönüşümü; dilimleri, şeritleri ve yarım şeritleri yarı düzlemlere ve disklere götürür. Schwarz-Christoffel formülü yarı düzlemi çokgenlerin üzerine götürür ve bir program dikdörtgene giden dönüşümü hesaplar. Son kısım harmonik fonksiyonları ve Dirichlet problemini bir bölgeden başka bir bölgeye taşır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün nerede konform olduğuna karar vermek ve $f'(a) \ne 0$ olan holomorf bir dönüşümün neden açıları koruduğunu açıklamak;
- Möbius dönüşümleriyle matrisler olarak hesap yapmak, üç noktayı üç noktaya gönderen dönüşümü bulmak, çapraz oranı ve simetrik noktaları kullanmak;
- diskin ve yarı düzlemin kendi üzerine konform dönüşümlerini yazmak, Schwarz lemmasını ve Schwarz-Pick lemmasını ispatlamak;
- bir Möbius dönüşümünü izine göre sınıflandırmak ve yinelemelerini betimlemek;
- dilimlerin, şeritlerin, yarım disklerin ve çokgenlerin konform dönüşümlerini kurmak ve bunları Dirichlet problemlerini çözmek için kullanmak.

## Ön koşullar

Bölüm 1'den [[extended-complex-plane]] ve [[riemann-sphere]] (@def:hol-extended-plane, @thm:hol-stereographic-circles), Cauchy-Riemann denklemleri (@thm:hol-cauchy-riemann) ve Wirtinger türevleri (@def:hol-wirtinger) gerekir. Bölüm 2'den üstel fonksiyon, logaritma ve kuvvetler gerekir (@prop:cps-exp-strip, @def:cps-principal-log, @def:cps-power). Bölüm 4'ten maksimum modül ilkesi (@thm:cif-maximum-modulus, @cor:cif-maximum-boundary) ve holomorf fonksiyonların kuvvet serileri gerekir (@thm:cif-analytic). N2'den [[jacobian-matrix]], ters fonksiyon teoremi (@thm:inverse-function) ve [[harmonic-function]] (@def:harmonic) gerekir. A1'den $2 \times 2$ matrisler, çarpımları ve [[determinant]] gerekir.
