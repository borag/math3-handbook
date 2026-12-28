---
title: Notlar
source: content/S19-trigonometry/09-addition-formulas/notes.md
source_hash: "7e1ed3a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Trigonometrinin ilk tabloları sinüs tabloları değil, kiriş tablolarıydı. İskenderiyeli Batlamyus, yaklaşık MS 150 tarihli Almagest adlı kitabında, $\frac12^\circ$ ile $180^\circ$ arasındaki her açı için, $\frac12^\circ$ adımlarla, bir çemberin kirişinin uzunluğunu verdi. Tabloyu doldurmak için bir çemberin üzerindeki dört nokta hakkında bir teorem ispatladı. Bu teorem bugün Batlamyus teoremi diye anılır. Günümüz diliyle, iki açının toplamının ve farkının kirişini, açıların kirişlerinden verir. Yani Batlamyus toplam formüllerini kirişlerin diliyle kullandı [@maor1998].

@exr:afm-products ile verilen çarpım formülleri, on altıncı yüzyılda yeni bir kullanım alanı buldu. Gökbilimcilerin çok basamaklı sayıları çarpması gerekiyordu. Bir kosinüs tablosu varsa, $\cos a \cos b = \frac12\left(\cos(a - b) + \cos(a + b)\right)$ formülü, bir çarpımı bir toplama ve tabloda birkaç aramaya dönüştürür. Prostaferez denen bu yöntem, 1580'den itibaren Tycho Brahe'nin gözlemevinde kullanıldı [@thoren1988]. John Napier logaritmalarını 1614'te yayımladı [@oconnor1998na]. Logaritmalar, S18'in gösterdiği gibi aynı işi görür ve bu yöntemin yerini aldı.

Regiomontanus, @exr:afm-regiomontanus ile verilen en büyük değer problemini 1471'de Erfurt'ta profesör olan Christian Roder'e sordu. Dörrie bunu, antik çağdan beri matematik tarihindeki ilk en büyük değer problemi olarak adlandırır [@dorrie1965].

## Buradan nereye

Bölüm 10, toplam formüllerinde $b = a$ koyar ve $\sin 2a$ ile $\cos 2a$ için formülleri, onlardan da yarım açılar için formülleri elde eder. Bölüm 12, $3\sin x + 4\cos x = 2$ gibi denklemleri çözmek için Kısım 4'teki harmonik biçimi kullanır.

S23'te $(\cos a, \sin a)$ noktası $\cos a + i\sin a$ karmaşık sayısı olur. Böyle iki sayının çarpımı şudur:
$$ (\cos a + i\sin a)(\cos b + i\sin b) = \cos(a + b) + i\sin(a + b) , $$
bunun ispatı iki toplam formülüdür. Böylece modülü 1 olan karmaşık sayıları çarpınca açıları toplanır ve @exr:afm-turn-formula ile verilen dönmeler çarpmaya dönüşür. N1'de sinüs ve kosinüs kuvvet serileriyle tanımlanır ve toplam formülleri serilerden yeniden ispatlanır.

## Başka kitaplar

Lang [@lang1971], Kısım 1'in yaptığı gibi, kosinüs için toplam formülünü çemberin iki noktası arasındaki uzaklıktan ispatlar. Axler [@axler2012], toplam formüllerini iki kat ve yarım açı formülleriyle birlikte, birçok alıştırmayla verir. Gelfand ve Saul [@gelfand2001], bu kitabın Bölüm 5'ten itibaren yaptığı gibi trigonometriyi çember üzerine kurar ve toplam formüllerinden birçok özdeşlik türetir. Maor [@maor1998], Batlamyus tablolarının ve prostaferezin tarihini daha ayrıntılı anlatır.
