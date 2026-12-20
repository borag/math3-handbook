---
title: Notlar
source: content/S21-counting-and-probability/05-binomial-expansion/notes.md
source_hash: "f2e47dc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Küçük $n$ değerleri için $(a + b)^n$ açılımları eskidir. 1000 yılı civarında Bağdat'ta çalışan el-Kerecî, $(a + b)^3$ ve $(a + b)^4$ açılımlarını hesapladı ve katsayıların, Pascal üçgeninin yan yatmış hâline benzeyen bir tablosunu oluşturdu [@oconnor1999ka]. Bu çalışmayı, el-Semev'el'in sonraki yazılarından biliyoruz. El-Semev'el, el-Kerecî'nin tabloyu birlerden başlayarak nasıl doldurduğunu anlatır. El-Kerecî $n = 1$'den $n = 2$'ye, böyle devam ederek yaklaşık $n = 5$'e kadar akıl yürüttü, sonra bu sürecin sonsuza kadar sürebileceğini söyledi. Bu henüz tümevarımla ispat değildir ama ona doğru atılmış bir adımdır [@oconnor1999ka].

Blaise Pascal, aritmetik üçgen üzerine incelemesini 1654'te yazdı. Üçgendeki sayıların bazı özelliklerini, bugün tümevarım dediğimiz bir akıl yürütmeyle ispatladı [@edwards2002]. Edwards'ın kitabı, üçgenin Pascal'dan önceki ve sonraki tarihini anlatır.

Isaac Newton daha da ileri gitti. Haziran 1676'da Henry Oldenburg'a bir mektup yazdı ve on iki yıl önce bulduğu genel binom teoremini anlattı. Bu mektupta kesirli ve negatif üsleri modern gösterimle yazdı [@miller2026o]. Binom teoremi üzerindeki çalışması, John Wallis'in 1656 tarihli *Arithmetica infinitorum* adlı kitabında yayımladığı interpolasyon yöntemlerini kullandı [@oconnor2002w; @wallis1656].

## Buradan nereye

Bölüm 12, binom teoremini $a = 1 - p$ ve $b = p$ ile kullanır: $n$ denemede 0, 1, ..., $n$ başarı olasılıkları $\left((1 - p) + p\right)^n = 1$ açılımının terimleridir, bu yüzden toplamları 1 eder. @prop:bnt-chair içindeki toplam, başarı sayısının ortalamasını verir. S24'te $y = x^n$ eğrisinin eğimi için $(x + h)^n = x^n + n x^{n-1} h + \dots$ açılımı gerekir; bu, teoremin ilk iki terimidir. N1 Analiz, teoremi her gerçek sayı $r$ için $(1 + x)^r$ ifadesine genişletir ve $|x| < 1$ iken bunu sonsuz bir toplam olarak yazar. Newton'un bulduğu genel teorem budur. D1 Ayrık Matematik, $(1 + x)^n$ ifadesini üreteç fonksiyonun ilk örneği olarak kullanır. Üreteç fonksiyon, bir sayım satırının tamamını tutan bir polinomdur.

## Başka kitaplar

Patrick [@patrick2007], binom teoremini bu bölümün sırasıyla ve yarışmalardan alınmış birçok kısa problemle verir. Graham, Knuth ve Patashnik [@graham1994, Bölüm 5], binom katsayılarının çok sayıda özdeşliğini bir araya getirir ve bunları cebirle ispatlar. Benjamin ve Quinn [@benjamin2003], @prop:bnt-chair içindeki gibi, bu tür özdeşlikleri sayarak ispatlar ve bu türden çok daha fazla ispat verir.
