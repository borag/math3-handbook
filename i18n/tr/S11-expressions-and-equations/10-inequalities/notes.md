---
title: Notlar
source: content/S11-expressions-and-equations/10-inequalities/notes.md
source_hash: "8d3ce82b"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

## Tarihçe

$<$ ve $>$ işaretleri basılı olarak ilk kez 1631 tarihli *Artis Analyticae Praxis ad Aequationes Algebraicas Resolvendas* adlı kitapta görülür. Kitap, 1560 ile 1621 yılları arasında yaşayan İngiliz matematikçi Thomas Harriot'un cebir çalışmalarını içerir. Harriot'un ölümünden on yıl sonra basılmıştır [@oconnor2000b]. Bu nedenle bu işaretlere sıklıkla Harriot işaretleri denir.

::: note {for=history}
Biliyor musunuz? $<$ ve $>$ işaretlerini Harriot'un kendisi bulmamış olabilir. Kendi yazılarında farklı işaretler kullanıyordu. 1631 tarihli kitaptaki işaretler muhtemelen kitabın editörünün eseriydi [@oconnor2000b]. Demek ki bugün kullandığımız işaretlerin bilinen ilk kullanıcıları, kitabı baskıya hazırlayan kişilerdi.
:::

Bu işaretler hemen yaygınlaşmadı. Yıllarca yazarlar “büyük” ve “küçük” için başka işaretler kullandı, bazıları da bu sözcükleri açıkça yazdı. Cajori, matematiksel işaretlerin tarihi üzerine yazdığı eserde bu işaretlerin ve daha sonra ortaya çıkan “küçük eşittir” ile “büyük eşittir” işaretlerinin izini sürer [@cajori1928, Cilt 1]. Bugün $\le$ ve $\ge$ işaretleri yaygın olarak kullanılır. Bazı kitaplarda bu işaretler, açının altında iki çizgi olacak şekilde basılır.

## Buradan nereye

Eşitsizlikler ileriki matematiğin her yerinde karşımıza çıkar. Bölüm 12'de hiç çözümü olmayan ya da her sayının çözüm olduğu denklemlerle karşılaşacaksınız. Eşitsizlikler de aynı biçimlerde davranabilir. Sonraki ciltlerde, @sec:solving-inequalities içindeki $x^2 < 4$ örneğinde olduğu gibi $x^2$ içeren eşitsizlikler ve iki harfli eşitsizlikler çözülür. İki harfli eşitsizliklerin çözüm kümeleri düzlemdeki bölgelerdir. Eşitsizlikler ayrıca bir sayının başka bir sayıya ne kadar yakın olduğunu söyler ve limitlerin incelenmesinin başlangıcı da budur. Lean kütüphanesi Mathlib'de @prop:ine-moves içindeki işlemler, sıralı cisimlerle ilgili lemmalardır. Oradaki `linarith` adlı araç, bu bölümde yaptığınız türden doğrusal adım zincirlerini kontrol eder [@mathlib2026].

## Başka kitaplar

Rusczyk [@rusczyk2007], birinci dereceden eşitsizlikler üzerine kolaydan zora birçok problem içeren bir bölüm sunar. Wu [@wu2020] öğretmenler için yazar. Sayı doğrusu üzerinde sayıların sıralanışını tanımlar ve eşitsizliklerde yapılan işlemlerin kurallarını özenle ispatlar.
