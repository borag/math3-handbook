---
title: Notlar
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/notes.md
source_hash: "05f26200"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Tam kareye tamamlama, cebirin en eski yöntemlerinden biridir. Eski Babil dönemine ait, yaklaşık MÖ 1900 ile 1600 arasındaki kil tabletler [@oconnor2000py], bugün $x^2 + bx = c$ biçiminde yazdığımız problemleri çözer [@oconnor2000z]. Yazıcılar adımları sözcüklerle ve 60 tabanındaki sayılarla yazıyordu, harf kullanmıyorlardı. Bir problemde bir dikdörtgenin alanı 60'tır ve uzunluğu genişliğinden 7 fazladır. Yazıcı 7'yi ikiye böler, yarısının karesini alır, 60'ı ekler, karekökünü alır ve yarıyı yeniden çıkarır. Bunlar @exr:cs-babylon ile verilen alıştırmanın adımlarıdır ve sonuç, genişlik 5'tir.

Yunan geometricileri denklemler yerine kareler ve dikdörtgenler hakkında yazdı. Öklid'in yaklaşık MÖ 300 tarihli Elemanlar kitabının II. kitabı, bir doğru parçasından kesilen kare ve dikdörtgenlerin alanları hakkındaki bilgileri ispatlar [@heath1921v1]. Bugün bunlardan bazılarını $(a + b)^2 = a^2 + 2ab + b^2$ gibi özdeşlikler olarak okuruz.

Muhammed el-Harezmî, dokuzuncu yüzyılın ilk yarısında Bağdat'ta çalıştı. El-cebr ve el-mukabele üzerine yazdığı kitap cebire adını verdi [@oconnor1999a]. El-cebr sözcüğü “tamamlama” ya da “yerine koyma” anlamına gelir: çıkarılan bir terimi öbür tarafa taşıyan adımdır. Birinci ve ikinci dereceden denklemleri, yalnızca pozitif sayılarla, “kareler ve kökler sayılara eşit” gibi altı standart biçime ayırdı. Her biçim için sözcüklerle bir kural ve bir şekille bir ispat verdi. Girişteki $x^2 + 10x = 39$ problemi ve dört şeritli şekli bu kitaptan gelir.

Gösterim çok daha sonra geldi. Karekök işareti ilk kez 1525'te basıldı, Viète 1591'de sayılar için harf kullandı ve Descartes 1637'de bilinmeyen için $x$, onun küpü için $x^3$ yazdı [@cajori1928; @oconnor2000a]. Bu gösterimle el-Harezmî'nin adımları, Kısım 4'teki kısa hesaba dönüştü.

## Buradan nereye

Bölüm 8, @prop:cs-equivalent ile verilen önermedeki gibi, bütün katsayılar için harf kullanarak $ax^2 + bx + c = 0$ denkleminde tam kareye tamamlar. Sonuç, kökler için formül ve $b^2 - 4ac$ diskriminantıdır. Bölüm 9, ikinci dereceden her polinomun grafiğini, $y = ax^2$ grafiğinin ötelenmiş bir kopyası olarak, en alçak ya da en yüksek noktası $(h, k)$ olacak biçimde çizmek için tam kareye tamamlanmış $a(x - h)^2 + k$ biçimini kullanır. Bölüm 10, @prop:cs-least ile verilen önermeyi en büyük alan ve en yüksek atış problemlerine uygular.

Sonraki ciltler tam kareye tamamlamayı tekrar tekrar kullanır. $x^2 + y^2 - 4x + 6y = 3$ çember denklemi $(x - 2)^2 + (y + 3)^2 = 16$ olur. Bu, merkezi $(2, -3)$, yarıçapı 4 olan bir çemberdir. Analizde ve istatistikte aynı adım integralleri sadeleştirir. @exr:cs-cubic ile verilen alıştırma, üçüncü dereceden denklemin çözümünün ilk adımını gösterir.

## Başka kitaplar

Gelfand ve Shen [@gelfand1993], @exr:cs-positive ile verilen alıştırmadaki gibi eşitsizlikler dahil birçok problemde tam kareye tamamlar. Rusczyk [@rusczyk2007], Kısım 5'teki gibi, ikinci dereceden ifadelerin en büyük ve en küçük değerlerini bulmak için tam kareye tamamlamayı kullanır. Jacobs [@jacobs1979], genel formülü vermeden önce ikinci dereceden denklemleri tam kareye tamamlayarak çözer. Dokuzuncu sınıf için yazılmış Japon kitabı [@kodaira1992b], ikinci dereceden denklemleri önce $(x + h)^2 = k$ biçiminde, sonra tam kareye tamamlayarak çözer ve bu bölümün sırasını izler.
