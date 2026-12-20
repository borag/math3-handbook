---
title: Karmaşık düzlem
source: content/S23-vectors-and-complex-numbers/07-complex-plane/index.md
source_hash: "49c04643"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayı doğrusunda $-1$ ile çarpma 2'yi $-2$'ye, 3'ü $-3$'e, her sayıyı da 0'daki ayna görüntüsüne götürür. Bunu doğrunun 0 etrafında yarım dönüşü olarak da görebiliriz (@fig:plane-opening (a)). Şimdi $i \cdot i = -1$ olacak biçimde bir $i$ sayısı arayın. $i$ ile çarpma iki kez yapılınca yarım dönüş olmalıdır. Yarım dönüşün yarısı çeyrek dönüştür ve çeyrek dönüş, 2'yi doğrunun dışına, 0'ın üstündeki bir noktaya götürür (@fig:plane-opening (b)). Demek ki $i$'nin yeri sayı doğrusunda değil, düzlemdedir.

::: figure fig:plane-opening {fig=s23-plane-opening width=0.8}
(a) $-1$ ile çarpma 2'yi $-2$'ye götürür: 0 etrafında bir yarım dönüş. (b) $i$ ile çarpma bir çeyrek dönüş ise iki çeyrek dönüş yarım dönüşü verir ve $i \cdot i = -1$ olur. $2i$ sayısı doğrunun dışında yer alır.
:::

Bu bölümde her $a + bi$ karmaşık sayısını $(a, b)$ noktası olarak çizeceksiniz. Böylece iki karmaşık sayının toplamı iki vektörün toplamı olur, $|z|$ modülü bir uzaklık olur, eşlenik de bir ayna görüntüsü olur. Çemberler ve başka nokta kümeleri, $z$ cinsinden kısa denklemler alır. Sonunda yukarıdaki resmin fikrini ispatlayacağız: $i$ ile çarpma bir çeyrek dönüştür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. karmaşık sayıları nokta ve ok olarak çizmek, paralelkenar kuralıyla toplamak ve çıkarmak;
2. bir karmaşık sayının modülünü ve iki nokta arasındaki uzaklığı hesaplamak, $|zw| = |z|\,|w|$ ve $|z + w| \le |z| + |w|$ kurallarını kullanmak;
3. çemberleri, daireleri ve başka bölgeleri $z$ cinsinden denklemler ve eşitsizliklerle anlatmak;
4. eşleniği ve ters işaretli sayıyı yansıma ve yarım dönüş olarak, $i$ ile çarpmayı da çeyrek dönüş olarak okumak.

## Başlamadan önce

Bölüm 6'yı bilmeniz gerekir: karmaşık sayılar, aritmetikleri ve eşlenik. Bölüm 1 ile 3 arasından paralelkenar kuralını, bileşenleriyle vektörleri, uzaklık formülünü ve $90^\circ$'lik $(a, b) \mapsto (-b, a)$ dönmesini bilmeniz gerekir. Önceki ciltlerden çemberin denklemini bilmeniz gerekir: $(x - p)^2 + (y - q)^2 = r^2$.

::: note {for=teachers}
Bu bölüm cildin iki yarısını birleştirir. Büyük bölümü bir çeviridir: karmaşık sayıların toplamı vektörlerin toplamıdır ve modül bir vektörün uzunluğudur. Bunu erken gören öğrenciler daha az yeni işle karşılaşır. Sık görülen hatalar şunlardır: $|3 + 4i| = \sqrt{9 - 16}$ (@pit:plane-modulus-i), $|z + 1 - 2i| = 1$ gibi bir çemberin merkezinin işaretinin yanlış alınması (@pit:plane-centre-sign) ve karmaşık sayıların çarpımının kısımları ayrı ayrı çarpılarak hesaplanması (@pit:plane-product). Kısım 4'teki $i$ ile çarpma önermesi, her çarpmanın bir dönme ve bir uzatma olduğu Bölüm 8'e hazırlık yapar.
:::
