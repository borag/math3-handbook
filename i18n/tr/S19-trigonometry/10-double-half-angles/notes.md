---
title: Notlar
source: content/S19-trigonometry/10-double-half-angles/notes.md
source_hash: "78744ca7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Batlamyus, kiriş tablosunu doldurmak için bir açının yarısının kirişine ihtiyaç duydu ve bunun için bir kural ispatladı. Bugünün diliyle söylersek, onun kuralı @thm:dha-half içindeki yarım açı formülüdür. Düzgün beşgenin ve düzgün altıgenin kenarları olan $72^\circ$ ve $60^\circ$ açılarının kirişlerinden yola çıktı. Toplam, fark ve yarım kuralları ile $1\frac12^\circ$ ve $\frac34^\circ$ açılarının kirişlerine ulaştı ve tabloyu bunlarla doldurdu [@maor1998].

Öklid, *Elemanlar*'ın IV.11 numaralı önermesinde düzgün beşgeni Bölüm 2'deki altın üçgenle çizdi (@fig:spa-golden) [@joyce1996iv11]. Yani $\cos 36^\circ$ değeri, kosinüs diye bir kavram ortaya çıkmadan çok önce bir çizim biçiminde biliniyordu.

François Viète 1593'te @exr:dha-viete içindeki çarpımı yayımladı. Bu, $\pi$ için sonsuz adımlı ilk tam formüldü [@oconnor2000a]. Viète bu formülü, alıştırmadaki gibi, bir çemberin içindeki $4, 8, 16, \ldots$ kenarlı çokgenlerden buldu [@maor1998].

Bir çarpan farkıyla $m^2 - n^2$, $2mn$, $m^2 + n^2$ üçlüsüne denk olan Pisagor üçlüleri kuralı, *Elemanlar*'ın X. Kitabındadır [@joyce1996x29]. Diofantos, büyük olasılıkla üçüncü yüzyılda, bir kareyi iki kareye bölerken bir yerine koyma kullandı. Bu yerine koymayı bugün bilinen bir noktadan geçen bir doğru olarak okuyoruz, @fig:dha-rational içindeki gibi [@bashmakova1997].

@ex:dha-cubic örneğinin uzun bir tarihi vardır. Pierre Wantzel 1837'de $8x^3 - 6x - 1 = 0$ denkleminin köklerinin cetvel ve pergelle çizilemeyeceğini ispatladı. Bu yüzden $60^\circ$ açı cetvel ve pergelle üç eşit parçaya bölünemez ve açıyı üç eşit parçaya bölme sorunu denen eski problemin çözümü yoktur [@wantzel1837; @oconnor1997wa]. S16, cetvel ve pergelle çizilebilen uzunlukları anlatır (@thm:cns-field).

## Buradan nereye

Bölüm 11, $\pi = 16\arctan\frac15 - 4\arctan\frac{1}{239}$ eşitliğini göstermek için @exr:dha-double-tan alıştırmasını kullanır. Bu formül, $\pi$'nin birçok basamağını hesaplamak için kullanılmıştır. Bölüm 12, $\cos 2x = \sin x$ gibi denklemleri $\cos 2x = 1 - 2\sin^2 x$ yazarak çözer. Bu, $\sin x$ cinsinden ikinci dereceden bir denklem verir.

N1'de kuvvet indirgeme, $\sin^2 x$ grafiğinin altındaki alanı bulmanın standart yoludur. @thm:dha-t içindeki formüller, $\sin x$ ve $\cos x$ ile kurulan birçok grafiğin altındaki alanı, polinomların bir kesrinin grafiği altındaki alana dönüştürür. T1'de @prop:dha-rational-points içindeki yöntem, başka çemberlerin ve konik kesitlerin rasyonel noktalarını bulur (@prop:dio-rational-circle). T1 ayrıca bütün ilkel Pisagor üçlülerini de bulur (@thm:dio-pythagorean).

## Başka kitaplar

Gelfand ve Saul [@gelfand2001], iki kat, yarım ve üç kat açı formüllerini toplam formüllerinden çıkarır ve @exr:dha-cos-product gibi birçok problem içerir. Axler [@axler2012], iki kat ve yarım açı formüllerini işaretin seçimi üzerine birçok alıştırmayla verir. Maor [@maor1998], Viète çarpımının ve düzgün beşgenin hikâyesini daha ayrıntılı anlatır.
