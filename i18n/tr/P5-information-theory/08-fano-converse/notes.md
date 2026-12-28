---
title: Notlar
source: content/P5-information-theory/08-fano-converse/notes.md
source_hash: "3a10c473"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Robert Fano, eşitsizliğinin nereden geldiğini kendisi anlatır [@fano2008]. Eşitsizlik ilk olarak 1953'te, MIT'deki lisansüstü dersinin notlarında, daha sonra da 1961 tarihli ders kitabında yer aldı. Thomas Cover ve Joy Thomas, kitaplarının 1991 tarihli birinci baskısında, Fano'nun Shannon teoreminin karşıtını bununla ispatladığını yazar.

Jacob Wolfowitz güçlü karşıtı 1957 tarihli bir makalede ispatladı [@wolfowitz1957]. Suguru Arimoto 1973'te üslü bir sınır verdi [@arimoto1973].

Shannon 1956'da geri beslemenin belleksiz bir kanalın kapasitesini artırmadığını gösterdi [@shannon1956]. Sergio Verdú'nun derleme makalesi bunun ardından gelenleri anlatır [@verdu1998]. Peter Elias ve Shannon, sıfır hata kapasitesinin geri beslemeyle büyüyebildiğini gördü. Shannon geri beslemenin belleği olan kanallara yardımcı olmasını da bekliyordu ve bu, 1960'ların sonlarında incelendi.

İstatistikte Yuhong Yang ve Andrew Barron, bir yoğunluklar kümesinin metrik entropisinden yakınsama hızlarını bulmak için Fano eşitsizliğini kullandı [@yangbarron1999]. Bin Yu'nun 1997 tarihli bir makalesinin adı, alt sınırlar için üç yönteme gönderme yapan “Assouad, Fano, and Le Cam”dır [@yu1997].

## Buradan nereye

Bölüm 9 öteki yarıyı ispatlar: kapasitenin altındaki her oran ulaşılabilirdir. Bölüm 10 karşıtı, gücü sınırlanmış gerçek girdiler için kullanır. Fano eşitsizliği, bir kaynağın bir kanaldan gönderildiği Bölüm 9'da ve birkaç gönderici ve alıcı için Bölüm 12'de geri döner. P7 (Matematiksel İstatistik), @sec:cnvs-minimax kısmındaki alt sınırları daha ileri götürür.

## Başka kitaplar

Cover ve Thomas'ta Fano eşitsizliği Kısım 2.10'da, karşıt, geri beslemeyle birlikte, Kısım 7.9, 7.10 ve 7.12'dedir [@coverthomas2006]. Yury Polyanskiy ve Yihong Wu Fano eşitsizliğini Kısım 3.6'da, zayıf karşıtı Bölüm 17'de, güçlü karşıtı Bölüm 22'de, geri beslemeyi Bölüm 23'te ve Fano yöntemini Bölüm 31'de ele alır [@polyanskiywu2025]. Imre Csiszár ve János Körner kanalları tipler yöntemiyle ele alır [@csiszarkorner2011].

## Lean

Mathlib'de doğal logaritmalı $\varphi_k$ fonksiyonu `Real.qaryEntropy` adıyla vardır [@mathlib2026]. `Real.strictConcaveOn_qaryEntropy` teoremi onun kesin içbükey olduğunu, `Real.qaryEntropy_strictMonoOn` ise $1 - \frac1k$'ye kadar arttığını söyler. Fano eşitsizliği, kanallar için kodlar ve karşıt orada bulunamadı. @exr:cnvs-lean-converse zayıf karşıtın son adımını ispatlar.
