---
title: "Öteleme, yansıma ve dönme"
source: content/S12-geometry-and-transformations/04-slides-flips-turns/index.md
source_hash: "61e6ccec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir baskıcı, bir kumaşa kenar süsü yapmak için tek bir kalıp kullanıyor. Kalıp küçük bir bayrak basıyor. Baskıcı her baskıdan sonra kalıbı oynatıyor ve yeniden basıyor, böylece @fig:mov-opening içindeki kenar süsü uzuyor. Baskıcı kalıbı kumaşın üzerinde kaydırabilir, ters çevirebilir ya da kumaşın üzerinde döndürebilir. Her yeni kopyayı bir önceki kopyadan hangi hareket üretiyor? Her kopyanın uzunlukları ve açıları neden kalıbınkilerle aynı?

::: figure fig:mov-opening {fig=s12-mov-opening width=0.8}
Tek bir kalıpla basılmış bir kenar süsü. Her kopya, bir önceki kopyadan kalıbın tek bir hareketiyle elde edilir. 3. kopya ters yöne bakar, 4. kopya ise baş aşağı asılıdır.
:::

2\. kopya, 1. kopyanın yeni bir yerdeki hâline benziyor: kalıp sağa kaydı. 3. kopya sola bakıyor. Kumaşın üzerinde yapılan hiçbir öteleme ve hiçbir dönme bunu sağlayamaz, çünkü baskıcının kalıbı ters çevirmesi gerekti. 4. kopya baş aşağı asılıdır ve 3. kopyadan bir yarım dönüşle elde edilir. Bu bölümde bu hareketleri sözcüklerle, resimlerle ve koordinatlarla tam olarak tanımlamayı öğreneceksiniz. Sonra bunların her birinin neyi koruduğunu bulacaksınız.

::: note {for=teachers}
Bu bölüm, S7 Bölüm 4'teki katlamaları ve dönmeleri bütün düzlemin hareketleri hâline getirir. Bir hareket her $P$ noktasını bir $P'$ noktasına götürür ve bölüm üç çeşidi ele alır: öteleme, yansıma ve dönme. Bölüm bir temel bilgiyi ispatsız kabul eder: bu hareketler, bir aydınger kâğıdı gibi, uzunlukları ve açıları korur. Bölüm bu bilgiden bir hareketin bir doğruyu doğruya, paralel doğruları paralel doğrulara götürdüğünü ve arka arkaya iki yansımanın bir öteleme ya da bir dönme olduğunu ispatlar. Koordinat kuralları hareketleri S10 Bölüm 11'deki simetriklere bağlar. Sık görülen üç hata vardır. Birincisi yanlış yöndeki dönmedir: çeyrek dönüş $(-y, x)$ yerine $(y, -x)$ verir. İkincisi eğik bir aynadaki görüntünün, aynaya dik açıyla gidilmeyip düz karşıya gidilerek bulunmasıdır. Üçüncüsü $(3, -2)$ kadar ötelemenin 3 aşağı diye okunmasıdır. Bölüm 5, bu hareketlerle eş şekilleri tanımlar ve Bölüm 6 bir noktadan büyütmeyi ekler.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir noktanın ve bir şeklin bir öteleme, bir yansıma ve bir dönme altındaki görüntüsünü kâğıt üzerinde ve koordinatlarla bulmak;
- $(x, y) \mapsto (x + a, y + b)$, $(x, y) \mapsto (x, -y)$, $(x, y) \mapsto (-x, y)$, $(x, y) \mapsto (y, x)$, $(x, y) \mapsto (-x, -y)$ ve $(x, y) \mapsto (-y, x)$ kurallarını kullanmak;
- bir nokta ile görüntüsünden bir yansımanın simetri doğrusunu ve bir dönmenin merkezini bulmak;
- bir izometrinin bir doğruyu neden doğruya, paralel doğruları neden paralel doğrulara götürdüğünü açıklamak;
- bir yansımayı bir dönmeden dönüş yönüne bakarak ayırt etmek ve iki yansımayı tek bir öteleme ya da tek bir dönmeyle değiştirmek.

## Başlamadan önce

S7 Bölüm 4'ten [[line-of-symmetry|simetri doğrularını]] ve [[turn-symmetry|dönme simetrisini]] bilmeniz gerekir; orada bir katlama $A$ noktasını görüntüsü $A'$ noktasına götürüyordu. S7 Bölüm 1'den bir [[full-turn|tam dönüşün]] [[degree|derecelerini]], [[anticlockwise|saat yönünün tersini]] ve [[perpendicular|dik]] doğruları bilmeniz gerekir. S10 Bölüm 11'den [[coordinate-plane|koordinat düzlemini]], bir noktanın [[coordinates|koordinatlarını]] ve bir noktanın eksenlere göre simetriklerini bilmeniz gerekir. Bölüm 3'ten bir doğru parçasının [[perpendicular-bisector|orta dikmesini]] bilmeniz gerekir: [[midpoint|orta noktasından]] geçen ve ona dik olan doğru.
