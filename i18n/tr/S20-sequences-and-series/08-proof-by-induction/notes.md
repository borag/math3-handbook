---
title: Notlar
source: content/S20-sequences-and-series/08-proof-by-induction/notes.md
source_hash: "4802443b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Florian Cajori, bu bölümün yöntemini Francesco Maurolico, Blaise Pascal, Pierre de Fermat ve Jakob Bernoulli'ye kadar götürdü ve bunların hiçbirinin yönteme özel bir ad vermediğini belirtti [@cajori1918, s. 197 ve 198]. Sicilya'da öğretmenlik yapan Maurolico, aritmetik kitabını 1557'de yazdı ve kitap 1575'te basıldı. Kitapta, ilk gerçek tümevarım ispatı sayılan bir ispat vardır. Kitabın XV numaralı önermesi, @prop:dmn-odd önermesindeki sonuçtur: ilk $n$ tek sayının toplamı $n$. kare sayıdır [@oconnor2010ma].

John Wallis, 1656 tarihli *Arithmetica Infinitorum* adlı eserinde, kareler toplamı için bir kuralı birkaç durumdan çıkardı ve bunu “per modum inductionis”, yani tümevarım yoluyla diye adlandırdı [@cajori1918, s. 198; @wallis1656]. Bu, örneklerden bir tahmin yürütme anlamında bir tümevarımdı. @sec:dmn-patterns kısmının uyardığı yöntem de budur. Jakob Bernoulli, 1686'da bu yöntemi, $n$ için doğru olan bir kuralın $n + 1$ için de doğru olduğunu gösteren bir akıl yürütmeyle geliştirdi [@cajori1918, s. 199].

Ad daha sonra geldi. 1838'de Augustus De Morgan, Londra'daki Penny Cyclopaedia için “Induction (Mathematics)” makalesini yazdı. “Ardışık tümevarım” adını önerdi ve makalenin sonunda “matematiksel tümevarım” sözlerini kullandı. Cajori, bu adın daha önce kullanıldığına dair bir iz bulamadı. Isaac Todhunter bu adı ders kitaplarında yaygınlaştırdı ve Richard Dedekind 1887'de “vollständige Induktion”, yani tam tümevarım yazdı [@cajori1918, s. 200 ve 201].

Leonhard Euler, 1774'te basılan bir mektubunda, $41 - x + x^2$ ifadesinin 0'dan 40'a kadar her $x$ için asal olduğunu belirtti [@euler1772]. $x = n + 1$ alınırsa bu, $n^2 + n + 41$ olur. Pierre de Fermat, her $2^{2^k} + 1$ sayısının asal olduğunu tahmin etti. Euler ise 1732'de yazdığı bir makalede $2^{32} + 1$ sayısının 641'e bölünebildiğini gösterdi [@euler1738; @oconnor2018p].

## Başka kitaplar

Sominskii'nin kısa kitabı, bu bölümdekilere benzer toplamlar, bölünebilirlik ve eşitsizliklerle tümevarım ispatları üzerine eksiksiz bir kurstur [@sominskii1961]. Hammack, üniversitenin ilk dersi düzeyinde tümevarıma ve güçlü tümevarıma bir bölüm ayırır [@hammack2018, Bölüm 10]. Graham, Knuth ve Patashnik, kule bulmacasını bir tahminle ve bir tümevarım ispatıyla çözerler [@graham1994, Kısım 1.1]. Lean ispat yardımcısında doğal sayılar üzerinde tümevarımla ispat `Nat.rec` kuralını kullanır. $m$ başlangıç değerinden başlayan tümevarım ise Mathlib kütüphanesindeki `Nat.le_induction` önermesidir [@mathlib2026].

## Buradan nereye

Bölüm 9, $1^2 + 2^2 + \dots + n^2$ ve $1^3 + 2^3 + \dots + n^3$ toplamlarını bulur ve tümevarım bunları ispatlamanın bir yoludur. Bölüm 10 ve 11 sonu olmayan toplamları inceler ve @sec:dmn-divisibility kısmındakilere benzer, kuvvetler arasındaki eşitsizlikleri kullanır. S21 Sayma ve Olasılık, sıralama sayılarıyla ilgili sonuçları tümevarımla ispatlar. F1 İspatlar, tümevarımı, güçlü tümevarımı ve doğal sayı kümelerinin en küçük elemanını tam bir titizlikle inceler ve asal çarpanlara ayrılışın tek olduğunu ispatlar. D1 Ayrık Matematik, $M_{n + 1} = 2M_n + 1$ gibi kuralları genel olarak çözer ve F3 Kümeler Teorisi, tümevarım ilkesini küme aksiyomlarından ispatlar.
