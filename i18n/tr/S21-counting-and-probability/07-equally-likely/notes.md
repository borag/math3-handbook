---
title: Notlar
source: content/S21-counting-and-probability/07-equally-likely/notes.md
source_hash: "18e1974b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Girolamo Cardano (1501 ile 1576 arası) kart oyunları, zar ve satranç oynayarak para kazandı ve şans oyunları üzerine *Liber de ludo aleae* adlı bir kitap yazdı. Kitabı büyük olasılıkla 1563'e kadar bitirdi ama kitap ölümünden çok sonra, ancak 1663'te yayımlandı. Bu kitap, zar atmayı matematiksel ilkelere dayanarak inceleyen bilinen ilk çalışmadır [@oconnor1998].

Matematiğin bir dalı olarak olasılık teorisi genellikle 1654 yılına tarihlenir. O yaz Blaise Pascal ile Pierre de Fermat, şansa ilişkin iki soru üzerine beş mektup yazıştı [@oconnor1996p; @oconnor2002f]. Birincisi zarlarla çift altı gelmesi üzerine bir bahisti. İkincisi yarım kalmış bir oyunun bahis paralarının adil biçimde bölüşülmesiydi. Bölüm 9, çift altı bahsine geri döner.

Pierre-Simon Laplace, $P(A) = \frac{|A|}{|\Omega|}$ kuralını sözcüklerle yazdı: bir olayın olasılığı, olumlu durumların sayısının, bütün olanaklı durumların sayısına bölümüdür. Bunun için durumların eşit olanaklı olması gerekir. Kuralı 1812 tarihli *Théorie analytique des probabilités* adlı kitabında, genel okur için ise 1814 tarihli *Essai philosophique sur les probabilités* adlı kitabında verdi [@laplace1812; @laplace1814]. “Eşit olanaklı” sözleri kuralın zayıf noktasını gösterir. Bu nokta @sec:eql-model içindeki sorudur: durumların eşit olanaklı olduğunu nereden bileceğiz?

1933'te Andrey Kolmogorov, @thm:eql-model-rules içindeki kuralları çıkış noktası olarak aldı [@kolmogorov1933]. Olasılık, olaylara bu kurallara uyan sayılar atayan herhangi bir atamadır ve eş olasılıklı çıktılar yalnızca bir örnektir. Bugün teorinin temeli budur.

Doğum günü problemi, ilk derslerde standart bir örnektir. Feller, ortak bir doğum günü olasılığını @thm:eql-birthday içindeki gibi tümleyenle hesaplar [@feller1968]. Mosteller doğum günü problemini ve ayrıca cevabı 253 olan @exr:eql-your-birthday sorusunu verir [@mosteller1965].

## Buradan nereye

Bölüm 8, bir olayın gerçekleştiğini öğrendiğimizde olasılığın nasıl değiştiğini sorar. Bölüm 9, bağımsız olayları tanımlar. Bu, bu bölümdeki iki zarın “birbirini etkilemediği” fikrini kesin hâle getirir. Bölüm 10, koşullu olasılıkları Bayes kuralıyla tersine çevirir. Bölüm 11, çıktılara rastgele değişkenler olarak sayılar bağlar. Bölüm 12 ise tekrarlanan denemelerdeki başarıları sayar. P1 Olasılık, sonsuz sayıda çıktısı olan örnek uzaylara izin verir. Orada $\frac{|A|}{|\Omega|}$ sayma kuralı artık işlemez ve @thm:eql-model-rules içindeki kurallar aksiyom olarak korunur.

## Başka kitaplar

Patrick [@patrick2007], bu bölümün düzeyinde, sayarak olasılık bulmaya dair birçok yarışma problemi içerir. Grinstead ve Snell [@grinstead1997], simülasyonlar ve tarihçeyle birlikte ücretsiz bir ilk derstir. Blitzstein ve Hwang [@blitzstein2019], bu bölümün sayma kuralı ve doğum günü problemiyle başlar ve örnek uzayın seçiminin neden önemli olduğunu açıklar.
