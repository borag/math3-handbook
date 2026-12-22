---
title: "Notlar"
source: content/D4-probabilistic-method/03-second-moment/notes.md
source_hash: "5c540ff1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

G. H. Hardy ve S. Ramanujan 1917'de, hemen hemen her $n$ tam sayısının yaklaşık $\ln \ln n$ asal çarpanı olduğunu ispatladı [@hardyramanujan1917]. İspatları, asal çarpanlarının sayısı verilen tam sayıları saydı. P. Turán, @sec:smm-hardy-ramanujan kısmındaki ispatı 1934'te buldu [@turan1934]. Turán $(\omega(n) - \ln \ln N)^2$ karelerinin toplamını sınırladı. İspatın gerektirdiği $1/p$ toplamı F. Mertens'in 1874'teki çalışmasına uzanır [@mertens1874]. P. Erdős ve M. Kac, @prop:smm-erdos-kac önermesindeki normal dağılımı 1940'ta ispatladı [@erdoskac1940].

R. E. A. C. Paley ve A. Zygmund eşitsizliklerini 1932'de rastgele fonksiyon serileri için ispatladı [@paleyzygmund1932]. @sec:smm-subset-sums kısmındaki farklı alt küme toplamları sınırı P. Erdős ve L. Moser'indir (1955); Erdős, $\sqrt{k}$ çarpanının kaldırılıp kaldırılamayacağını sordu. J. H. Conway ve R. K. Guy, @sec:smm-subset-sums kısmındaki kümeleri 1968'de buldu. Chebyshev eşitsizliğiyle yaptığımız ispat, şu kaynağı izler: [@alon2016, Bölüm 4].

P. Erdős ve A. Rényi, $K_4$ ve öteki dengeli çizgelerin kopyaları için eşikleri 1960'ta buldu [@erdosrenyi1960]. B. Bollobás her sabit çizgenin eşiğini 1981'de, @sec:smm-limits kısmındaki gibi çizgenin en yoğun parçasıyla buldu. D. W. Matula 1970'lerin başında, $G(n, 1/2)$'nin klik sayısının az sayıda değer aldığını gördü. G. R. Grimmett ve C. J. H. McDiarmid 1975'te bu sayının yaklaşık $2 \log_2 n$ olduğunu, B. Bollobás ve P. Erdős de 1976'da iki noktada yoğunlaşmayı ispatladı [@bollobaserdos1976].

## Buradan nereye

Bölüm 4, her sabit $H$ çizgesinin $G(n, p)$ içindeki eşiğini, $H$'nin en yoğun parçasından (@sec:smm-limits) ve ikinci moment yönteminden bulur. Bölüm 9, Janson eşitsizliğini ve Poisson limitlerini ispatlar. Bunlar, @exr:smm-binomial-zero içindeki gibi, ikinci momentin veremediği üstel olarak küçük $\mathbb{P}(X = 0)$ sınırlarını verir. P1 varyansı, Chebyshev eşitsizliğini ve merkezî limit teoremini bütünüyle ele alır.

## Başka kitaplar

[@alon2016, Bölüm 4] ikinci moment yöntemini asal çarpanların sayısı, farklı alt küme toplamları, eşikler ve klik sayısıyla birlikte işler. [@jansonluczakrucinski2000, Bölüm 3] küçük alt çizgelerin eşiklerini, dengeli olmayan çizgelerle birlikte ele alır. [@hardy2008, Bölüm 22] $\omega(n)$ ve $\Omega(n)$'nin normal mertebesini ve Mertens teoremini verir.
