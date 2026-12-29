---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/notes.md
source_hash: "d31db611"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Leonhard Euler serinin iki dönüşümünü buldu; Pfaff, Jacobi ve Gudermann başka ispatlar verdi. Kummer bunu 1836 tarihli makalesinin başında anlatır [@kummer1836].

Carl Friedrich Gauss, Ocak 1812'de sunduğu incelemede seriyi dört niceliğin bir fonksiyonu yaptı [@gauss1813b]. Beşinci maddesinde $F$'nin özel durumları olan 23 bilinen fonksiyonu listeler. Sonra 15 bitişik fonksiyonlar bağıntısını verir. 1'deki yakınsaklık için, eski geometricilerin yöntemlerini seven okurlara “tam bir kesinlikle” ispatlar vaat eder. $F(a, b; c; 1)$ için bulduğu değer, @thm:hygf-gauss içindeki gibi $c$'den $c + 1$'e geçilen adımdan gelir. Oradaki çarpımın limiti onun için yeni bir fonksiyondur ve bu çarpımı gama fonksiyonunun tanımı olarak alır.

İnceleme yalnızca bir birinci bölümdür ve Gauss ikincisini hiçbir zaman yayımlamadı. İkincisi onun kâğıtları arasında bulundu ve 1866'da basıldı [@gauss1866b]. Elyazmasının tarihi Kasım 1811'dir. Diferansiyel denklemden başlar. $z$ ile $1 - z$ arasındaki bağlantıyı içerir ve Gauss onu neden istediğini söyler: seri 0.5 ile 1 arasında yavaştır. Logaritmalı durum da oradadır. 101. denklem bizim @thm:hygf-quadratic teoremimizdir.

Ernst Eduard Kummer bu ikinci bölümü bilmiyordu, ama eksik olduğunu biliyordu. Gauss'un farklı argümanlı serileri karşılaştırmadığını ve kendi ana konusunun bu olacağını yazdı [@kummer1836]. Denklemin 24 çözümünü buldu. @sec:hygf-ode ve @sec:hygf-connection kısımlarındaki altı çözümün her birinin, Pfaff ve Euler dönüşümleriyle elde edilen dört biçimi vardır.

Ernest William Barnes 1908'de teoriyi, gama fonksiyonlarının integrallerinden yeniden kurdu [@barnes1908]. Hjalmar Mellin böyle integralleri ondan önce incelemişti ve integraller ikisinin adını taşır.

Roger Apéry, $\zeta(3)$'ün irrasyonel olduğuna ilişkin ispatını Haziran 1978'de Marsilya'daki bir konferansta duyurdu. Makalesi 1979 tarihlidir [@apery1979]. @exr:hygf-apery içindeki sayılar onun yaklaşımlarının paydalarıdır ve her biri 1'de bir ${}_4F_3$'tür. $\zeta(5)$ için 27 Aralık 2026'da hakemli bir ispat bilinmiyor. 2026 tarihli üç ön baskı bir ispat öne sürüyor: Eylül 2026'da Fauzan [@fauzan2026], 4 Aralık 2026'da Davidson [@davidson2026] ve 9 Aralık 2026'da OpenAI [@openai2026q]. Sonuncusu daha fazlasını, yani $\pi, \zeta(3), \zeta(5), \zeta(7), \dots$ sayılarının cebirsel bağımsız olduğunu öne sürüyor. Bu bölüm bunların hiçbirini kullanmaz.

## Buradan nereye

Bölüm 8 ortogonal polinomları inceler. Jacobi, Legendre, Laguerre ve Hermite polinomları, $F$ ve $M$'nin sonlu durumlarıdır. Bölüm 9'da $U$ fonksiyonu, Bessel fonksiyonlarının sonsuzdaki açılımına ikinci bir yol verir. Bölüm 11 Mellin dönüşümünü ele alır. Orada bir dönüşümün kutupları 0'daki ve sonsuzdaki açılımları verir; @sec:hygf-barnes kısmında $\Phi$'nin kutupları da böyle yapar.

@eq:hygf-ode denkleminin iki çözümünün oranı, üst yarı düzlemi kenarları çember yayları olan bir üçgenin üzerine götürür (@exr:hygf-triangle). Özel açılar için ters fonksiyon tek değerlidir ve bu, modüler fonksiyonlara götürür. @prop:hygf-theta içindeki özdeşlikler ilk bir örnektir.

Bir bilgisayar @thm:hygf-saalschutz gibi özdeşlikleri bulabilir ve ispatlayabilir. @exr:hygf-apery çözümündeki sertifika, böyle programların verdiği türdendir.

## Başka kitaplar

Sonraki en iyi kitap [@andrewsaskeyroy1999] kitabıdır. Onun Bölüm 2 ve 3'ü hipergeometrik seriyi, integrallerini ve toplamlarını ele alır. Bölüm 4 Bessel fonksiyonlarını ve konfluent fonksiyonları ele alır. [@olver1974, Bölüm 5] teoriyi diferansiyel denklemden türetir ve oradaki Bölüm 7, hata sınırlarıyla konfluent denklemi içerir. Formüller [@olver2026] içindedir: $M$ ve $U$ için Bölüm 13, $F$ için Bölüm 15 ve ${}_pF_q$ için Bölüm 16. Aritmetik-geometrik ortalama için bkz. [@cox1984].

Mathlib'de [@mathlib2026] $F$ fonksiyonu `ordinaryHypergeometric`'tir. `ordinaryHypergeometric_eq_tsum` teoremi seriyi, `ordinaryHypergeometricSeries_radius_eq_one` yakınsaklık yarıçapını verir. Alttaki parametrelerinin gama çarpanlarına bölünmüş ${}_pF_q$ serisi `Complex.regularizedHGFun`'dır. Beta integrali `Complex.betaIntegral`, aritmetik-geometrik ortalama ise `NNReal.agm`'dir. Mathlib'de $F$ için 1'deki değer, dönüşüm, diferansiyel denklem ve bağlantı formülü yoktur. @exr:hygf-lean alıştırmasının çözümü, $F'$ formülünü bir polinom durumunda ispatlar.
