---
title: Notlar
source: content/S16-euclidean-geometry/08-circle-theorems/notes.md
source_hash: "40ab9e4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid'in *Elemanlar* adlı eserinin III. Kitabı çemberin kitabıdır ve bu bölümün çoğu onun içindedir [@heath1908, Cilt 2]. 1. önerme, verilen bir çemberin merkezini bir kirişin orta dikmesiyle bulur. 3. önerme, merkezden geçen bir doğrunun bir kirişi ancak ve ancak ona dik ise ikiye böldüğünü söyler. Bu, @thm:cir-chord-perp ile aynı şeydir. 16 ile 19 arasındaki önermeler teğet hakkındadır. Bir çapa ucunda dik olan doğru çemberin dışına düşer ve teğet, değme noktasındaki yarıçapa diktir. Öklid'de bir eğriyi bir kez kesen doğru için genel bir sözcük yoktur. Bir çembere “değen” doğru için verdiği tanım bizim kullandığımız tanımdır ve yalnızca çemberler için işe yarar, nitekim @pit:cir-touch-cross bunu gösterir.

20\. önerme çevre açı teoremidir: aynı yay üzerinde duran merkez açı, çevre açının iki katıdır. Öklid, bizim ispatımızın yaptığı gibi köşeden geçen çapı çizer ve şekilleri merkezin açının hem içinde hem dışında olduğu durumları gösterir. Heath'in yorumu, Öklid'in dışarıda bıraktığı durumları tartışır. 21. önerme @cor:cir-same-arc sonucunu, 22. önerme @thm:cir-cyclic teoremini, 31. önerme yarım çemberdeki açıyı, 32. önerme @thm:cir-tangent-chord teoremini verir. 35. ve 36. önermeler kesişen kirişleri ve bir teğetle bir keseni ele alır. Öklid bunları dikdörtgenlerle ifade eder: kenarları $PA$ ve $PB$ olan dikdörtgenin alanı, kenarları $PC$ ve $PD$ olan dikdörtgenin alanına eşittir. Bunları benzer üçgenlerle değil, Pisagor bağıntısı ve alanlarla ispatlar, çünkü orantı teorisi daha sonra, V. Kitapta gelir.

Yarım çemberdeki açının hikâyesi en eskisidir. Yazar Diogenes Laertios, MS üçüncü yüzyılda, daha önceki bir yazar olan Pamphile'den alıntı yapar. Pamphile'ye göre Miletli Tales bir çembere ilk kez dik üçgen çizen kişidir ve bunun için tanrılara bir öküz sunmuştur [@heath1908; @oconnor1999ts]. Hikâye, Tales'in yaşadığı zamandan yaklaşık sekiz yüz yıl sonra anlatılmıştır, bu yüzden iyi bir kanıt değildir. Birçok ülkede bu sonuca hâlâ Tales teoremi denir.

Noktanın kuvveti adı çok daha yenidir. Jakob Steiner, 1826 tarihli bir makalede $PA \cdot PB$ çarpımı için *Potenz* sözcüğünü kullandı ve bunu çember ailelerini incelemek için kullandı [@steiner1826b]. Fransızca kitaplar buna hâlâ noktanın *puissance*'ı der. Coxeter ve Greitzer konunun çağdaş bir anlatımını verir [@coxeter1967].

## Buradan nereye

Bölüm 9, her üçgene köşelerinden geçen bir çember vermek için @prop:cir-three-points önermesini kullanır ve üç kenara değen bir çember bulur, bu da @ex:cir-tangent-lengths içindeki çemberdir. Bu bölümdeki birçok ispat, dört noktanın bir çember üzerinde olduğunu göstermek için @thm:cir-cyclic-converse teoremini @exr:cir-altitudes ile gösterilen biçimde kullanır. Bölüm 11 iki çemberin kesiştiğini söyleyen aksiyomu ifade eder ve onunla dıştaki bir noktadan çizilen iki teğeti çizer: @cor:cir-semicircle gereğince değme noktaları çapı $OP$ olan çember üzerindedir.

Bölüm 12'de merkezi $(a, b)$ ve yarıçapı $r$ olan çemberin denklemi $(x - a)^2 + (y - b)^2 = r^2$ olur. Sol taraftan $r^2$ çıkarılınca, bir $P$ noktasında $P$'nin kuvveti elde edilir. Böylece @prop:cir-power önermesi, ikinci dereceden bir denklem ve onun iki kökü hakkında bir bilgiye dönüşür. Trigonometride çevre açı teoremi sinüs teoremini verir: yarıçapı $R$ olan bir çember içindeki kenarları $a$, $b$, $c$ olan bir üçgende $a = 2R \sin A$.

## Başka kitaplar

Kiselev [@kiselev2006], kirişleri, teğetleri ve çevre açıları kısa ve özenli bir bölümde, birçok çizim problemiyle ele alır. Hadamard [@hadamard2008] aynı teoremleri ispatlar ve noktanın kuvveti ile kuvvet ekseni üzerine çemberlerle ilgili uzun bir zor alıştırma kümesi ekler. Jacobs [@jacobs2003] çemberlere iki bölüm ayırır ve birçok sayısal problem verir. Coxeter ve Greitzer [@coxeter1967] noktanın kuvvetinden başlar, kuvvet eksenine ve inversiyona ilerler. Rusczyk'in kitabında [@rusczyk2006] yarışma problemleriyle dolu uzun bir çember bölümü vardır. Bu bölümün noktanın kuvveti kısmı, @exr:cir-power-line alıştırmasından sonra iyi bir sonraki adımdır.
