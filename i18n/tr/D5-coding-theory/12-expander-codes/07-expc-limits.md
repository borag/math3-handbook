---
title: "Uygulamada çizgeler üzerindeki kodlar"
source: content/D5-coding-theory/12-expander-codes/07-expc-limits.md
source_hash: "f83d389a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğrusal zamanda kodlama

Bu bölümün genişletici kodlarının doğrusal bir çözücüsü vardır, ama onları bir matrisle, ikinci dereceden bir maliyetle kodlarız. D. A. Spielman bu boşluğu kapattı. Çizgeleri katmanlar halinde birleştirdi; böylece bir katmanın denetim harfleri başka bir katmanınkileri korur.

::: proposition prop:expc-spielman (İki yön için de doğrusal zaman, ispatsız) {lean="none: the codes of Spielman are not in Mathlib; the book gives no proof"}
Oranı $1/4$ olan ve uzunlukları sonsuza ıraksayan, şu özellikleri taşıyan bir ikili doğrusal kod ailesi vardır. Kodlar polinom zamanda kurulabilir. Kodlama ve çözme $O(n)$ işlem gerektirir ve çözücü, sabit bir $\varepsilon > 0$ için, en çok $\varepsilon n$ hatadan oluşan her örüntüyü düzeltir.
:::

Bu, [@spielman1996, Teorem 19] sonucudur. Makale başka oranları da ele alır. Bunu ispatlamıyoruz.

## Yumuşak kararlar

Çözücümüz yalnızca bitleri bilir. Gerçek bir alıcı çoğu zaman daha fazlasını bilir: bazı harfler neredeyse kesindir, bazıları ise yazı tura atmaya yakındır. İnanç yayılımı, böyle bilgileri Tanner çizgesinin ayrıtları boyunca gönderen bir çözücüdür. Her turda bir denetim bir konuma öteki harflerin ne düşündürdüğünü, bir konum da denetimlerine ne kadar emin olduğunu söyler. P19 (Modern Kodlama Teorisi) böyle çözücüleri ve kanalların kapasitesini ele alacak.

Bu tür bir çözücüsü olan LDPC kodları kullanımdadır. Wi-Fi (IEEE 802.11n) ve sayısal televizyon standartlarında ve cep telefonları için 5G standardında yer alırlar [@ren2023]. 5G'nin çizgelerinde denetimlerin dereceleri farklıdır.

Teoride kapasitenin kendisine kadar gidilebilir. Uzamsal bağlaşımlı bir kodda, küçük bir çizgenin birçok kopyası bir sırada durur ve her kopya komşularına bağlanır. S. Kudekar, T. Richardson ve R. Urbanke, böyle kodların inanç yayılımıyla kapasiteye ulaştığını ispatladı. Kanallar, ikili belleksiz simetrik kanallardır ve kodların bir seçimi, kapasitesi aynı olan bütün kanallar için çalışır [@kudekar2013].

Bit çevirme üzerine teorem en kötü hata örüntüsü hakkındadır, inanç yayılımı üzerine sonuçlar ise tipik örüntüler hakkındadır. Deneyimizde bit çevirme de tipik örüntülerde teoreminin söylediğinden çok daha iyi görünür.

## Ele almadıklarımız

İnanç yayılımını çözümlemedik ve açık genişleticilerin var olduğunu ispatlamadık. Genişleticiler kodlama teorisinin dışında da ortaya çıkar. D16 (Sözderastgelelik) onları rastgele bitlerden tasarruf etmek için kullanacak.

::: check chk:expc-limits
1. Kısım 12.4'ün kodlarıyla yapılan işin hangi bölümü $n$'ye göre doğrusal değildir ve bu kısmın hangi ifadesi bunu giderir?
2. Bir çözücü, $n/50$ hatadan oluşan rastgele örüntülerin $\%99.9$'unu düzeltiyor. $n/50$ hatadan oluşan her örüntüyü düzeltir mi?
3. Yumuşak kararlar kullanan bir çözücünün kullanabildiği, bit çevirme algoritmasının ise kullanamadığı iki girdi söyleyin.
:::
