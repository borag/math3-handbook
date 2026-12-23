---
title: "Grothendieck spektral dizisi"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/index.md
source_hash: "3a42e1f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok problem iki adımda çözülür. Bir grubun sabit bıraktığı elemanları bulmak için önce bir normal alt grubun sabit bıraktığı elemanlar alınabilir, sonra bölüm grubu bunların üzerinde etki ettirilebilir (@fig:grss-opening). $X$ üzerindeki bir demetin global kesitlerini bulmak için demet önce bir $X \to Y$ dönüşümü boyunca ileri itilebilir, sonra $Y$ üzerinde global kesitler alınabilir. Her durumda soldan tam bir funktör, başka iki funktörün bileşkesidir. İki adımın türetilmiş funktörleri, bileşkenin türetilmiş funktörleri hakkında ne söyler?

::: figure fig:grss-opening {fig=a10-grss-opening width=0.95}
$S_3$'ün serbest ve geçişli olarak etki ettiği altı nokta üzerindeki fonksiyonlar. Sol: herhangi bir fonksiyonun altı değeri vardır. Orta: $C_3$ alt grubu her üçgeni döndürür, dolayısıyla değişmez bir fonksiyonun her üçgende tek bir değeri vardır. Sağ: $C_2$ bölüm grubu iki üçgenin yerini değiştirir ve değişmez bir fonksiyon sabittir.
:::

Cevap bir spektral dizidir. İkinci sayfasında, birinci adımın türetilmiş funktörlerine uygulanmış olarak ikinci adımın türetilmiş funktörleri vardır ve limitinde bileşkenin türetilmiş funktörleri vardır. Grothendieck onu 1957'de buldu ve o, bu ciltte türetilmiş funktörlerle hesap yapmanın ana aracıdır. Farklı adlarla daha önce gruplar için ve uzayların dönüşümleri için biliniyordu. Bu bölüm teoremi bir kez ispatlar, sonra durumlarını ondan okur. Bunlar bir normal alt gruptan grup kohomolojisi, bir grubun ikinci homolojisi için Hopf formülü, sürekli bir dönüşüm için Leray'in spektral dizisi ve Čech kohomolojisinin demet kohomolojisiyle karşılaştırılmasıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kompleksi injektif nesnelerden bir çift kompleksle çözmek ve ona ait iki spektral diziyi yazmak;
- bir bileşkenin türetilmiş funktörleri üzerine teoremi ifade etmek ve ispatlamak, kenarlarını ve beş terimini kullanmak;
- bir grubun kohomolojisini bir normal alt gruptan ve bölüm grubundan hesaplamak ve bir genişleme için ilk diferansiyeli betimlemek;
- Hopf formülünü çıkarmak ve $H_2(G, \mathbb{Z})$'yi $G$'nin bir sunumundan bulmak;
- bir demetin kohomolojisini bir açık örtüden ya da sürekli bir dönüşümden hesaplamak.

## Ön koşullar

Bölüm 3'ten at nalı lemması ve bir kompleksin injektif çözülümü, Bölüm 4'ten asiklik nesneler ve demet kohomolojisi, Bölüm 6'dan grup kohomolojisi ve Bölüm 8'in sözcükleri gerekir. Bölüm 9'dan bir çift kompleksin iki spektral dizisi gerekir. Son kısım, Bölüm 6'nın yaptığı gibi, Galois genişlemelerini ve Brauer grubunu kullanır.
