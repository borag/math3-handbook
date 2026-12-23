---
title: "Aritmetik fonksiyonlar ve Dirichlet serileri"
source: content/T3-analytic-number-theory/01-dirichlet-series/index.md
source_hash: "4a5cd779"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

180 sayısının 18 böleni, komşusu 181'in ise iki böleni vardır. Bölenlerin $\tau(n)$ sayısı sonsuza kadar böyle sıçrar ve hiçbir basit eğri onu izlemez. Ama $\tau(1)$'den $\tau(200)$'e kadar olan değerleri toplayın ve 200'e bölün. $5.49$ bulursunuz; $\log 200$ ise $5.30$'dur. İlk bir milyon tam sayı için ortalama $13.970$, logaritma $13.816$'dır. @fig:ands-opening içindeki noktalar kuralsızdır, ortalamaları ise sakindir.

::: figure fig:ands-opening {fig=t3-ands-opening width=1}
$n \le 200$ için bölenlerin $\tau(n)$ sayısı, noktalar olarak. Düz çizgi $n$'de, $\tau(n - 20)$'den $\tau(n + 20)$'ye kadar olan 41 değerin ortalamasıdır. Kesikli eğri $\log x + 2\gamma$'dır; burada $\gamma = 0.5772\ldots$ Euler sabitidir.
:::

Logaritma nereden gelir ve $0.154$ farkı nedir? $\tau$ için cevabı bir hiperbolün altındaki noktaları sayarak bulabilirsiniz. Bu bölümde, birçok fonksiyon için işe yarayan bir yöntem de vardır. Bir aritmetik fonksiyonun değerlerini bir $\sum a_n n^{-s}$ serisine, yani $s$ değişkeninin bir fonksiyonuna koyarız. Böyle fonksiyonların bir çarpımı bölenler üzerinden bir toplamdır ve asallar üzerinden bir çarpım, her tam sayının yalnız bir çarpanlara ayrılışı olduğunu söyler. Serinin yakınsamayı bıraktığı yer, katsayılarının toplamlarının ne kadar hızlı büyüdüğünü söyler.

Bölümün ilk yarısı bu sözlüğü kurar, ikinci yarısı ise her biri için bir hata terimiyle ortalamalar bulur. Son sonuçlar, $x$'e kadar olan asallar üzerine Mertens teoremleridir; asal sayı teoreminden önce ispatlanabilenlerin en iyisi bunlardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- tam sayılar üzerinden bir toplamı kısmi toplama ile bir integrale çevirmek ve hatayı sınırlamak;
- bir Dirichlet serisinin nerede yakınsadığını bulmak ve nerede düzgün yakınsadığını söylemek;
- iki Dirichlet serisini çarpmak ve çarpımsal bir fonksiyonun serisini $\zeta(s)$ ile yazmak;
- katsayıları $\ge 0$ olan bir serinin gerçek eksen üzerinde bir tekilliği olduğunu ispatlamak;
- ortalama değerleri hiperbol yöntemiyle, büyüklüğü $\sqrt x$ olan bir hatayla bulmak;
- Mertens teoremlerini $e^{-\gamma}$ sabitiyle birlikte ispatlamak ve onları $\varphi(n)$'nin büyüklüğü için kullanmak;
- $\mu$, $\Lambda$ ve $\tau$'yu bloklar hâlinde, Mertens sabitini ise on basamağa kadar hesaplamak.

## Ön koşullar

T1'den Bölüm 5'in fonksiyonlarına Dirichlet evrişimiyle (@def:arf-convolution) birlikte, Chebyshev sınırlarına (@thm:cheb-bounds) ve iki karenin toplamlarının sayısına (@prop:sqs-r2) ihtiyacınız var. N5'ten holomorf fonksiyonların limitleri (@thm:cif-weierstrass), özdeşlik teoremi (@thm:cif-identity) ve $\zeta(s)$ üzerine ilk olgular (@thm:gz-euler-product, @thm:gz-zeta-continuation) gelir. $p$ harfi her zaman bir asaldır.
