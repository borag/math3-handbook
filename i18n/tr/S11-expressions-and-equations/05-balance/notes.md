---
title: Notlar
source: content/S11-expressions-and-equations/05-balance/notes.md
source_hash: "fec7d146"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

## Tarihçe

İnsanlar uzun süre denklemleri sözcüklerle yazdı. “Cebir” sözcüğü, 800'lerin başlarında Bağdat'taki Bilgelik Evi'nde çalışan Muhammed bin Musa el-Harezmi'nin bir kitabından gelir. Denklem çözme üzerine kitabının adı *Hisâbü'l-cebr ve'l-mukabele*'dir ve bu addaki el-cebr sözcüğü bize cebir sözcüğünü verir [@oconnor1999a]. El-cebr, “tamamlama” demektir: bir denklemde çıkarılan bir terimi ortadan kaldırır. El-mukabele ise iki tarafta da yer alan aynı türden terimleri kaldırır [@oconnor1999a]. Bu bölümün diliyle söylersek, ikisi de çözüm kümesini değiştirmeyen hamlelerdir. El-cebr, $2x - 3 = x + 5$ denkleminin iki tarafına da $3$ ekler ve $2x = x + 8$ verir. Sonra el-mukabele iki taraftan da $x$ çıkarır ve $x = 8$ verir.

Galli hekim ve matematikçi Robert Recorde, 1557 tarihli *The Whetstone of Witte* adlı kitabında “$=$” işaretini tanıttı [@oconnor2002]. Aynı uzunlukta iki paralel çizgi seçti, “çünkü hiçbir iki şey birbirine bundan daha eşit olamaz” [@oconnor2002].

::: note {for=history}
Biliyor musunuz? Recorde, daha çok okuyucu yararlanabilsin diye bütün kitaplarını Latince ya da Yunanca değil, İngilizce yazdı. Bu kitaplarla cebiri İngiltere'ye taşıdı. *The Whetstone of Witte*, onun cebir kitabıdır [@oconnor2002].
:::

“$=$” işareti hemen yaygınlaşmadı. Bazı yazarlar $\|$ işaretini, pek çokları ise 1700'lere kadar Latince aequalis sözcüğünden gelen ae harflerini kullandı [@oconnor2002]. Cajori, eşitlik işaretinin ve onun rakiplerinin tarihini anlatır [@cajori1928, Cilt 1].

## Buradan nereye

Bölüm 6'da bir ya da iki hamleyle çözülen denklemleri, Bölüm 7'de ise pazar satıcısının bulmacasındaki gibi bilinmeyeni iki tarafta da bulunan denklemleri çözersiniz. Bölüm 8 kesirleri ve parantezleri ekler. Her bölümde hamleler @thm:bal-moves içindeki iki hamledir, bu yüzden oradaki her çözüm bir denk denklemler zinciridir. Bölüm 10 aynı soruyu eşitsizlikler için sorar. Orada negatif bir sayıyla yapılan hamle dikkat ister. Bölüm 12 üç tür çözüm kümesine geri döner: tek bir sayı, hiçbir sayı ve her sayı.

Lean kütüphanesi Mathlib'te teoremin iki maddesinin de adı vardır. $b + a = c + a$ eşitliğinin tam olarak $b = c$ olduğunda sağlandığı gerçeğine `add_left_inj` denir. $a \cdot c = b \cdot c$ eşitliğinin, $c \ne 0$ için, tam olarak $a = b$ olduğunda sağlandığı gerçeğine de `mul_left_inj'` denir [@mathlib2026].

## Başka kitaplar

Wu [@wu2020] öğretmenler için yazar. Bir denklemi, hangi sayıların bir cümleyi doğru yaptığına dair bir soru olarak tanımlar ve bir çözümdeki her hamlenin neden yapılabildiğini açıklar. Gelfand ve Shen [@gelfand1993], cebiri birçok kısa problemle öğretir. Denklemlerle ilgili problemleri, bu bölümden sonra atılacak iyi bir adımdır.
