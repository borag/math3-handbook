---
title: "Notlar"
source: content/D5-coding-theory/01-codes-channel/notes.md
source_hash: "a5ca5672"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

C. E. Shannon konuyu 1948'de “A mathematical theory of communication” ile kurdu [@shannon1948]. Gürültülü bir kanalın kapasitesini tanımladı ve onun altındaki her orana, rastgele seçilmiş bir kodla, istediğimiz kadar küçük bir başarısızlıkla ulaşılabileceğini ispatladı. Aynı makale, bir hatayı düzelten 7 bitlik bir kodu örnek olarak verir ve bu kodu R. W. Hamming'e atfeder.

Hamming, Bell Telephone Laboratories'de çalışıyordu. Orada yapılan röleli bilgisayarlar kendilerini denetliyordu ve geceleyin ya da hafta sonunda başarısız olan bir denetim çoğu zaman bir hesabı durduruyordu. Hamming, yanlış biti de bulan kodlar aradı. 1950 tarihli makalesi, denetim bitleri 1, 2 ve 4. yerlerde olan, uzunluğu 7 olan kodu verir [@hamming1950]. Makale, bugün onun adını taşıyan uzaklıkla birlikte kodların küpteki görünüşünü ve @ex:chan-no-six örneğindeki ayrık yuvarların sayımını da verir.

M. J. E. Golay 1949'da bir sayfalık bir not yayımladı [@golay1949]. Not, uzunluğu 23 olan, $2^{12}$ kod kelimeli ve üç hatayı düzelten ikili kodu ve uzunluğu 11 olan, $3^6$ kod kelimeli ve iki hatayı düzelten üçlü kodu verir. $2^{12} \cdot V_2(23, 3) = 2^{23}$ eşitliğinin gösterdiği gibi, ikisi de ayrık yuvarların sayımını eşitlikle sağlar. Bölüm 3 bu kodları kurar.

Van Lint de ikili simetrik kanal için Shannon teoremini ispatlar [@vanlint1999, Bölüm 2].

## Buradan nereye

Bölüm 2 kodları doğrusal yapar; böylece bir matris onları betimler ve sendrom onları çözer. Bölüm 3, Hamming ve Golay kodlarını kurar ve yuvarlarının uzayı doldurduğunu gösterir. Bölüm 4, oran ve göreli uzaklık düzleminin sınırlarını @thm:chan-ball-entropy teoreminin entropi kestirimiyle ispatlar. Bölüm 13, $h_q$ fonksiyonuyla yeniden karşılaşır: listeyle çözücü, konumların $\rho$ kesrine kadar hatayı $1 - h_q(\rho)$'nun altındaki her oranda düzeltebilir; bu, Shannon'ın $1 - h(p)$ sayısının bir ikizidir.

## Başka kitaplar

[@vanlint1999, Bölüm 2] ikili simetrik kanal için Shannon teoremini aynı çözücüyle ispatlar. [@roth2006, Bölüm 1] kanalları, blok kodları ve en çok olabilirlikle çözmeyi işler. [@macwilliams1977] konunun klasik başvuru kitabıdır ve ilk bölümü aynı örneklerden başlar.
