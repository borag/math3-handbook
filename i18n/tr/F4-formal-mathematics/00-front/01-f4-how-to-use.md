---
title: Bu kitap nasıl kullanılır
source: content/F4-formal-mathematics/00-front/01-f4-how-to-use.md
source_hash: "2bba8bab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, boyutu 5 olan bir uzaydan boyutu 3 olan bir uzaya giden örten bir doğrusal dönüşümün çekirdeğinin boyutunun 2 olduğunu ispatlar. İspat yarım sayfa tutar ve her satırını kendiniz kontrol ettiniz. Bir araştırma makalesindeki bir ispat yüz sayfa tutabilir ve başka makalelerin bin sayfasını kullanır. Bütün bunları kim kontrol eder? İspat asistanı, bir ispatın her adımını aksiyomlara kadar kontrol eden bir bilgisayar programıdır. Bu kitap size matematiği Lean 4 ispat asistanında, onun matematik kütüphanesi Mathlib ile ifade etmeyi ve ispatlamayı öğretir. Kesim III'ün sonunda A1'deki rank-sıfırlık teoremini Lean'de, tanımlardan son adıma kadar ispatlarsınız. @fig:f4-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:f4-chapter-graph {fig=f4-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, dört kesimde. Bir kesimden ötekine giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Kesim III ve IV'ün ikisi de Kesim II'den başlar, Kesim II ise Kesim I'den başlar.
:::

## Neden okumalı

F1 size Lean'e ilk bakışı verdi: çoğu bölümün sonunda kısa bir kısım ve Bölüm 12'nin tamamı. Orada kısa ispatlar okudunuz ve yazdınız. Bu kitap üç yönden daha ileri gider. Lean'in nesnelerinin ne olduğunu gösterir: terimler, tipler, önermeler, tümevarımsal tipler, yapılar ve sınıflar. 100 000'den fazla tanımı ve 250 000 teoremi olan bir kütüphanede nasıl çalışılacağını gösterir. Kütüphanenin nasıl düzenlendiğini, adlarının nasıl kurulduğunu ve içinde bir lemmanın nasıl bulunacağını öğrenirsiniz. Büyük bir biçimsel ispatın nasıl planlandığını ve birçok kişi arasında nasıl paylaşıldığını gösterir.

Biçimsel ispatlar artık araştırmanın bir parçasıdır. Kürelerin istiflenmesi üzerine Kepler sanısının ispatı, dört renk teoremi ve yoğunlaştırılmış matematiğin merkezî bir teoremi ispat asistanlarıyla kontrol edildi. Bu serinin birçok teoreminin Lean'de de ispatı vardır ve bu kitap size böyle ispatları okumayı ve yazmayı öğretir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- Lean 4'ü ve Mathlib'i kurmak, hedef durumunu ve hata iletilerini okumak, yardım almak;
- herhangi bir terimi, tipi ve önermeyi okumak ve bir ispatın neden tipi kendi önermesi olan bir terim olduğunu söylemek;
- tümevarımsal tipleri ve özyinelemeli fonksiyonları tanımlamak, bunlar hakkındaki olguları tümevarımla ispatlamak;
- bir ispatı taktiklerle, terim olarak ya da ikisinin karışımıyla yazmak;
- yapıları ve sınıfları tanımlamak, Mathlib'in sınıflarını monoidlerden vektör uzaylarına kadar izlemek;
- Mathlib'de bir lemmayı adıyla, önermesiyle ya da sözcüklerle bir aramayla bulmak;
- doğru otomatik taktiği seçmek, neyi ispatlayabileceğini ve neyi ispatlayamayacağını söylemek;
- kümelerle, fonksiyonlarla ve bölüm tipleriyle Mathlib'in yaptığı gibi çalışmak;
- A1'in bir bölümünü tanımlardan rank-sıfırlık teoremine kadar biçimselleştirmek;
- büyük bir projenin planını okumak ve bir parçasına katkıda bulunmak;
- Lean'in çekirdeğinin neyi kontrol ettiğini, bir ispatın hangi aksiyomları kullandığını ve bu serinin Lean ispatlarının kitaplara nasıl bağlandığını söylemek.

## Bu kitap kimler için

Kitap, F1 İspatlar ve A1 Doğrusal Cebir kitaplarını bitirmiş ikinci sınıf üniversite öğrencileri içindir. Ayrıca kendi başına öğrenen ve matematiğini bilgisayarla kontrol etmek isteyen yetişkinler içindir. Programlama deneyimine ihtiyacınız yok. Kitaptaki her program kısadır ve kitap her satırı ilk göründüğü yerde açıklar.

F1'in tamamına, en çok da Bölüm 12'ye ihtiyacınız var. Bu kitabın Bölüm 9'u ayrıca A1'in Bölüm 4-6'sını kullanır: vektör uzayları, tabanlar, boyut ve doğrusal dönüşümler. Önce @sec:f4-are-you-ready testini çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten F1 ya da A1 kısmının adını verir, böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

F7 Tip Teorisi bu kitabı izler. Lean'in arkasındaki teoriyi verir: tip teorisinin kurallarını ve bu kurallar hakkındaki ispatları. Bu kitap kuralları kullanır ve onlar hakkında bir şey ispatlamaz.

## Bir bölüm nasıl ilerler

Her bölümün aynı parçaları vardır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım tanımlar, Lean'de örnekler ve matematik hakkında önermeler olan yerlerde ispatlar verir. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir. Birkaç kısımda bulunan “Lean'de” adlı bir kutu, bir ifadenin serinin Lean kütüphanesindeki adını ve ifadeyi Lean'in okuduğu biçimiyle verir.
5. Birkaç bölümde Go dilinde programlar. Her biri Lean'in bir parçasının nasıl çalıştığını küçük bir biçimde gösterir: bir tip denetleyici, tip sınıfı örneklerinin aranması, polinomlar için bir normal biçim. Programlar kitabın kaynağındaki `examples/F4` klasöründedir ve onları kontrol eden testler vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonunda.
7. Notlar: fikirlerin tarihi, nereye gittikleri ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımı ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Alıştırmaların çoğu Lean'de yapılır. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

## Bu kitabın Lean kodu

Bu kitaptaki bütün Lean kodunu Lean kontrol etti. Bunu, bu serinin Lean ispatlarının kullandığı Lean ve Mathlib sürümüyle yaptı: Lean 4.36.0 ve aynı numaralı Mathlib sürümü. Bir bölümün her kısmı bir Lean dosyasıdır. Dosya `import Mathlib` satırıyla başlar ve kod blokları sırayla çalışır. Lean'in yazdırdıkları, örneğin bir hedef durumu ya da bir hata iletisi, renksiz gri bir kutuda gösterilir ve elle yazılmamış, Lean'den kopyalanmıştır.

Lean ve Mathlib her ay değişir. Bir lemma yeni bir ad alabilir ve bir taktik güçlenebilir. Bu kitaptaki bir blok daha yeni bir sürümde hata verirse, hata iletisi çoğunlukla değişikliği söyler ve Bölüm 6 yeni adın nasıl bulunacağını gösterir. Kitaptaki sonuçların aynısını almak için yukarıdaki sürümleri kullanın. Bölüm 1 bunun nasıl yapılacağını gösterir.

## Nasıl okunur

Bu kitabı Lean açıkken okuyun. Her örneği kendiniz yazın, kopyalamayın. Her satırdan sonra hedef durumuna bakın ve bir sonraki satırı çalıştırmadan önce ne yapacağını tahmin edin. Bir ispat hata verdiğinde ilk hata iletisini okuyun, o satırı düzeltin ve yeniden çalıştırın.

Lean'de bir ispatı okumadan önce ispatı kâğıda yazın. Bir ispat asistanı bir ispatı kontrol eder ama fikri bulmaz. Lean ispatını okuduktan sonra kitabı kapatın ve ispatı yeniden yazın.

## Gösterim

Lean kodu, `Nat.succ_le_iff` gibi, sabit genişlikli bir yazı tipiyle dizilir. Matematik, serinin öteki kitaplarındaki gibi, $n + 1 \le m$ biçiminde dizilir. Lean, yapabildiği yerde matematikle aynı sembolleri kullanır: `ℕ`, `ℝ`, `∀`, `∃`, `→`, `∧`, `∨`, `¬`, `↔`, `∈`, `⊆`. Bölüm 1 bunların nasıl yazılacağını gösterir. “F1, Kısım 12.4” gibi bir atıf F1'deki bir kısmı, “A1, Teorem 6.2” ise A1'deki numaralı bir önermeyi gösterir.

## Dört kesim

Kesim I, yani Bölüm 1-4, dili verir: editör ve hedef durumu, terimler ve tipler, tip olarak önermeler, tümevarımsal tipler, taktik ispatları ve terim ispatları, yapılar ve sınıflar. Kesim II, yani Bölüm 5-8, kütüphaneye döner. Mathlib'in nasıl düzenlendiğini ve adlarının nasıl kurulduğunu, bir lemmanın nasıl bulunacağını, otomatik taktikleri ve Lean'de kümeleri, fonksiyonları ve bölüm tiplerini gösterir. Kesim III, yani Bölüm 9, A1'in Bölüm 6'sını tanımlardan rank-sıfırlık teoremine kadar biçimselleştirir. Kesim IV, yani Bölüm 10 ve 11, büyük projeler hakkındadır. Büyük biçimsel ispatların tarihini ve birçok kişinin aynı ispatı paylaşmasını sağlayan planları verir. Ayrıca bu serinin Lean ispatlarının nasıl derlendiğini ve kitaplara nasıl bağlandığını gösterir.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır.

- Lean'i kendi matematiğinizde kullanmak için: Bölüm 1-4 ve 6-9. Rank-sıfırlık teoreminin biçimsel ispatına ulaşırsınız.
- F7 Tip Teorisi'ne doğru: Bölüm 1-4 ve Kısım 8.6 ile 8.7. Sonra F7'yi okuyun.
- Bu serinin öteki kitaplarının Lean ispatlarını okumak için: Bölüm 1 ve 2 ve Bölüm 11.
- Mathlib'e ya da bu serinin Lean ispatlarına katkıda bulunmak için: Bölüm 1-6, sonra Bölüm 10 ve 11.
