---
title: Notlar
source: content/S14-linear-functions/07-substitution-method/notes.md
source_hash: "290cd6ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Birinci dereceden denklem sistemlerinin çözüm yöntemleri eskidir. Avrupa'da determinantlarla ilgili ilk yayımlanmış sonuçlar, Colin Maclaurin'in ölümünden iki yıl sonra, 1748'de yayımlanan *Treatise of Algebra* adlı kitabındadır [@oconnor1996]. Kitap, iki ve üç birinci dereceden denklemden oluşan sistemler için bir kuralı ispatlar [@oconnor1996]. Gabriel Cramer, 1750'de herhangi bir sayıda denklem için genel kuralı ispatsız olarak verdi [@oconnor1996]. Bugün bu kurala Cramer kuralı denir.

İki denklem için Cramer kuralı, $px + qy = r$, $sx + ty = u$ sisteminin çözümü için bir formüldür. $pt - qs \neq 0$ olduğunda birinci koordinat $x = \frac{rt - qu}{pt - qs}$ olur. @exr:sub-formula ile bu formülü yerine koyma yöntemiyle ispatlarsınız. $pt - qs$ sayısı, @thm:sub-cases içindeki $p + qm$ sayısının rolünü oynar: bu sayı 0 olduğunda sistemin ya çözümü yoktur ya da sonsuz sayıda çözümü vardır.

::: note {for=history}
Biliyor musunuz? Japonya'da Seki Takakazu, 1683'te Çinlilerin *Dokuz Bölüm* kitabının yaptığı gibi sistemleri sayı tablolarıyla çözen bir kitap yazdı [@oconnor1996]. Avrupa'daki ilk determinant on yıl sonra, Leibniz'in 1693 tarihli bir mektubunda ortaya çıktı [@oconnor1996].
:::

## Buradan nereye

Bölüm 8 sistemleri, denklemlerin tamamını toplayan ya da çıkaran yok etme yöntemiyle çözer. Bir denklem bilinmeyenlerden birini zaten veriyorsa yerine koyma yöntemi daha kolaydır. Hiçbir katsayı 1 değilse yok etme yöntemi çoğu zaman daha kolaydır. Bölüm 10, iki tarifenin aynı tuttuğu noktayı bulmak için yerine koyma yöntemini kullanır. S15, Bölüm 12'de bir doğruyu parabolün denkleminde yerine koymak ikinci dereceden bir denklem verir ve sistemin o zaman iki çözümü olabilir. A1'de Cramer kuralı, her boyuttaki sistemler için determinantlarla geri döner.

## Başka kitaplar

Gelfand, Glagoleva ve Kirillov [@gelfand1990] sistemleri yerine koyma yöntemiyle çözer ve yöntemin neden tek bir çözüm vermeyebileceğini gösterir. Rusczyk [@rusczyk2007], yaş ve rakam problemleri dahil birçok hikâye problemini yerine koyma yöntemiyle çözer. Wu [@wu2020], @thm:sub-works içindeki gibi, yerine koymanın bir sistemin çözümlerini koruduğunu ispatlar. Japonya'daki 8. sınıf kitabı [@kodaira1992c] yerine koymayı yok etme yöntemiyle yan yana öğretir ve iki yöntemi karşılaştırır.
