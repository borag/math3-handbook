---
title: "Çemberin çevresinde: her büyüklükte açılar"
source: content/S19-trigonometry/05-any-angle/index.md
source_hash: "85066ba1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönme dolabın yarıçapı 10 m, merkezi $C$ ise yerden 12 m yüksekte. Bir koltuk, merkezle aynı yükseklikteki $A$ noktasından başlıyor ve dolap saat yönünün tersine dönüyor. Dolap $\theta$ açısı kadar döndükten sonra koltuk ne kadar yüksekte olur? $\theta = 30^\circ$ için hipotenüsü 10 olan bir dik üçgen cevabı verir: koltuk merkezin $10 \sin 30^\circ = 5$ m yukarısında, yani 17 m yüksektedir. $\theta = 150^\circ$ ya da $\theta = 210^\circ$ için bu açıya sahip bir dik üçgen yoktur ve Bölüm 1'deki sinüsün bir anlamı kalmaz. Yine de koltuğun bir yüksekliği vardır. @fig:uci-opening içindeki resme bakın.

::: figure fig:uci-opening {fig=s19-uci-opening width=0.65}
Yarıçapı 10 m olan, merkezi $C$ 12 m yükseklikte olan bir dönme dolap. $A$'dan başlayarak $30^\circ$ ya da $150^\circ$ döndükten sonra koltuk 17 m yüksektedir. $210^\circ$ döndükten sonra 7 m yüksektedir.
:::

Bu bölümde açı, bir dönme miktarı olur. Açı $180^\circ$'den büyük, $360^\circ$'den büyük ya da negatif olabilir. Açıyı yarıçapı 1 olan bir çemberin merkezine koyarız ve sinüsü ile kosinüsü bu çember üzerindeki bir noktanın koordinatları olarak okuruz. Dar açılar için yeni tanım eski değerleri verir. Öbür açılar için değerler, çemberin yansımalarıyla ve dönmeleriyle dar açıların değerlerinden elde edilir. Bölümün sonunda koltuğun yüksekliği her $\theta$ açısı için $12 + 10 \sin\theta$ olur.

::: note {for=teachers}
Kısım 1, bir açıyı standart konumda ele alır ve onu yönlü bir dönme olarak ele alır. Esas ölçüleri eşit açılar birbirinden tam dönüşlerle ayrılır. Kısım 2, $\cos\theta$ ve $\sin\theta$ değerlerini birim çember üzerindeki $P(\theta)$ noktasının koordinatları olarak tanımlar. Bunun, dar açılar için Bölüm 1'deki oranlarla uyuştuğunu ispatlar ve dört bölgedeki işaretleri bulur. Kısım 3, referans açıyı tanıtır ve $-\theta$, $180^\circ - \theta$, $180^\circ + \theta$ ve $90^\circ - \theta$ için kuralları S12'deki yansımalar ve yarım dönüşle ispatlar. Kısım 4, herhangi bir noktanın $(r\cos\theta, r\sin\theta)$ koordinatlarını, bir doğrunun eğiminin eğim açısının tanjantı olduğunu ve çeyrek dönüş kuralını verir. Bölüm boyunca derece kullanılır, radyan Bölüm 6'da gelir. Sinüsü “karşı bölü hipotenüs” diye ezberlemiş öğrenciler üçgensiz bir tanıma karşı çıkabilir. Yeni tanımı dar açılar için eskisiyle karşılaştırsınlar (@prop:uci-agree önermesinde olduğu gibi).
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. her büyüklükteki bir açıyı standart konumda çizmek ve bitiş kenarı aynı olan açıları bulmak;
2. herhangi bir açının sinüsünü, kosinüsünü ve tanjantını birim çemberle tanımlamak ve bunların her bölgedeki işaretlerini vermek;
3. $120^\circ$, $225^\circ$, $-30^\circ$ ve $750^\circ$ gibi açıların tam değerlerini bir referans açıdan bulmak;
4. $\sin(-\theta)$, $\sin(180^\circ - \theta)$, $\sin(180^\circ + \theta)$, $\sin(90^\circ - \theta)$ için kuralları ve kosinüs için aynı kuralları ispatlamak ve kullanmak;
5. bir noktayı $(r\cos\theta, r\sin\theta)$ olarak yazmak ve bir doğrunun eğimini eğim açısından bulmak.

## Başlamadan önce

Bölüm 1'den bir dar açının [[sine-of-angle|sinüsünü]], [[cosine-of-angle|kosinüsünü]] ve [[tangent-of-angle|tanjantını]] kenar oranları olarak bilmeniz gerekir (@def:rtt-trig). Bölüm 2'den bunların $30^\circ$, $45^\circ$ ve $60^\circ$ için tam değerlerini bilmeniz gerekir. S12'den eksenlere ve $y = x$ doğrusuna göre yansımaları (@prop:mov-flip-axes, @prop:mov-flip-diagonal), orijin etrafındaki yarım dönüşü (@prop:mov-half-turn) ve çeyrek dönüşü (@prop:mov-quarter-turn) bilmeniz gerekir. S16'dan uzaklık formülü (@eq:pyt-distance) gerekir. S14'ten bir doğrunun [[slope-of-line|eğimini]] bilmeniz gerekir.
