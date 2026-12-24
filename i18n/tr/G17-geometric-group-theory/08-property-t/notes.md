---
title: Notlar
source: content/G17-geometric-group-theory/08-property-t/notes.md
source_hash: "83580c1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kazhdan bu özelliği 1967'de tanımladı ve onu, birçok kafesin sonlu üreteçli olduğunu ve sonlu bir değişmelileştirmesi bulunduğunu göstermek için kullandı [@kazhdan1967]. Makalesi göreli özellik fikrini de içerir. 1973'te Margulis bu özellikle ilk açık genişleticileri buldu [@margulis1973]. Delorme, (T) özelliğinin Hilbert uzayları üzerinde sabit noktalar verdiğini ispatladı [@delorme1977], Guichardet ise karşıtını daha önce ispatlamıştı [@guichardet1972]. Ağaçlarla olan bağlantıyı Watatani buldu [@watatani1982].

Carter ve Keller, $SL(n, \mathbb{Z})$ için $n \geq 3$ olduğunda sınırlı üretilmeyi ispatladı [@carterkeller1983]. Burger, $SL(2, \mathbb{Z})$ ile $\mathbb{Z}^2$ kafesinin oluşturduğu çift için açık sabitler buldu [@burger1991], Shalom da bu iki sonucu birleştirerek $SL(n, \mathbb{Z})$ için doğrudan bir ispat elde etti [@shalom1999]. Link çizgesini kullanan ölçüt Żuk'un makalesindedir [@zuk2003].

Ozawa'nın denklemi Aralık 2013'te ön baskı olarak yayımlandı [@ozawa2016] ve kısa süre sonra Netzer ile Thom onu $SL(3, \mathbb{Z})$ için bilgisayarla çözdü [@netzerthom2015]. Hikâyenin 2026'ya kadarki devamını Kısım 8.8 anlatır.

## Buradan nereye

G30, (T) özelliğini yüksek ranklı Lie gruplarındaki kafesler için kullanır, N51 ise yerel kompakt grupları ele alır; bu gruplarda $S$ kompakt bir kümedir. Kompakt grupların üniter temsilleri için A8'e bakın. D1 çizgelerin özdeğerlerini ele alır. Bölüm 9, $L(X, R)$ çizgesini bu kez üçgenlerden oluşan bir kompleksin köşesinde, üzerinde başka bir koşulla yeniden bulur.

## Başka kitaplar

Standart kitap Bekka, de la Harpe ve Valette'in kitabıdır [@bekka2008]. Yerel kompakt grupları ele alır ve çok daha fazla örnek içerir. Druţu ve Kapovich'in kitabında, gruplara metrik uzaylar olarak bakan bir bölüm vardır [@drutukapovich2018, Bölüm 19]. [@hoory2006] derlemesi genişleticilerin ne işe yaradığını gösterir.

Mathlib'de üniter operatörler, pozitif operatörler ve `MonoidAlgebra` adıyla grup halkası vardır [@mathlib2026]. Orada ne (T) özelliğini ne de genişletici ailelerini bulduk.
