---
title: "Notlar"
source: content/N9-partial-differential-equations/08-energy-methods/notes.md
source_hash: "181548b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert'in makalesi, bir integralin en küçük değerinden bu değeri taşıyan bir fonksiyonun var olduğu sonucunu çıkaran matematikçiler olarak Gauss'u (1839), Thomson'ı (1847) ve Dirichlet'yi (1856) anar. George Green, 1828 tarihli denemesinde kendi fonksiyonunun varlığını fizikten almıştı [@green1828]. Bernhard Riemann bu çıkarımı, bir karmaşık değişkenli fonksiyonlar üzerine olan tezinin bir temeli yaptı [@riemann1851]. Karl Weierstrass itirazını 1870'te Berlin akademisinde okudu [@weierstrass1870]. Jacques Hadamard dört sayfada, sürekli sınır değerleri için integralin kendisinin sonsuz olabileceğini gösterdi [@hadamard1906b].

David Hilbert ilkeyi yüzyılın dönümünde onardı. İlk olarak 1901'de Göttingen derneğinin bir armağan kitabında basılan makalesi Riemann yüzeylerini ele alır ve bir minimumlaştırıcı dizinin limitini kurar [@hilbert1904b]. @thm:pne-weak teoreminde sıra terstir: önce bir tam uzay, sonra çözümün özellikleri. [@courant1950] kitabı ilke ve uygulamaları hakkındadır.

Kurt Friedrichs ve Hans Lewy 1928'de, bir eğri üzerindeki başlangıç değerleri için, enerjinin tekliği ve bağımlılık bölgesini verdiğini ispatladı [@friedrichslewy1928]. Bir dipnotta A. Rubinowicz'in aynı fikri Maxwell denklemleri için kullanmış olduğunu söylerler. Richard Courant ile birlikte fark denklemleri üzerine yazdıkları makale aynı yıldandır [@courant1928]. John Crank ve Phyllis Nicolson şemalarını 1947'de, ısı iletimi türünden denklemler için yayımladı [@cranknicolson1947].

## Buradan nereye

Bölüm 9 doğrusal denklemlerden ayrılır ve orada iki çözümün farkı hiçbir basit denklemi çözmez. Bölüm 10 enerjinin yerine geçecek bir şey, entropi koşulunu bulur. Bölüm 11 Fourier dönüşümüyle doğrusal denklemlere döner. N11, @thm:pne-weak teoreminin arkasındaki uzayların teorisini kurar. C15'te @thm:pne-cone teoreminin konisi, bir sinyalin alınabileceği bölgeyi sınırlar.

## Başka kitaplar

[@evans2010, Kısım 2.2.5, 2.3.4 ve 2.4.3] üç denklem için enerji ispatlarını, geriye doğru tekliği ve koniyi içerir. [@john1982, Bölüm 5] yüksek boyutlarda hiperbolik denklemleri ele alır. [@strauss2008, Kısım 2.2 ve 7.1] bir telin enerjisini ve Dirichlet ilkesini, çok sayıda alıştırmayla birlikte, içerir.

Mathlib'de Riesz-Fréchet teoremi `InnerProductSpace.toDual`, Lax ve Milgram'ın teoremi ise `IsCoercive.continuousLinearEquivOfBilin` olarak vardır [@mathlib2026]. Isı ve dalga denklemi için enerji yöntemi Mathlib'de yoktur.
