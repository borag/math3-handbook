---
title: Notlar
source: content/F3-set-theory/03-well-orders-ordinals/notes.md
source_hash: "0e450efd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Georg Cantor sonlu ötesi sayıları 1883'te, nokta kümeleri üzerine yazdığı dizinin beşinci bölümünde tanıttı [@cantor1883]. Bu sayılara iki üretme ilkesiyle ulaştı: önceden oluşturulmuş bir sayıya bir birim eklemek ve önceden oluşturulmuş sayılardan oluşan bir dizinin limitini almak. Aynı çalışmada iyi sıralı kümeleri tanımladı ve yeni sayılarını bu tür kümelerin sayıları olarak ele aldı. Cantor'un teoriyi en son anlattığı yer, 1897 tarihli *Beiträge* eserinin ikinci bölümüdür [@cantor1897]. Orada karşılaştırma teoremini, yani 215. sayfadaki Teorem N'yi ispatladı: iki iyi sıralı küme birbirine benzerdir ya da biri, öbürünün bir dilimine benzerdir. Bu makale ayrıca ordinallerin aritmetiğini ve Bölüm 5'teki normal biçimi de içerir.

Cesare Burali-Forti sonlu ötesi sayılar üzerine makalesini 1897'de yayımladı [@buraliforti1897]. Mükemmel sıralı sınıflar dediği nesnelerle çalıştı ve onları Cantor'un iyi sıralı kümeleri sandı, oysa bunlar aynı şey değildir. Kendi akıl yürütmesinden, bu tür sınıfların sıra tiplerinin hepsinin karşılaştırılabilir olmadığı sonucunu çıkardı. Bu sonuç Cantor'un teoremiyle çelişirdi. Bunu bir paradoks olarak sunmadı. Moore ve Garciadiego [@moore1981], sonraki yazarların bu akıl yürütmeyi küme teorisinde bir çelişki olarak nasıl okuduğunu ve akıl yürütmenin onun adını nasıl taşır hâle geldiğini izler. Cantor 1899'da Dedekind'e yazdığı bir mektupta aynı türden bir akıl yürütme verdi. Orada bütün ordinallerin toplamını tutarsız bir çokluk olarak adlandırdı: tek bir nesne olarak alınamayan bir çokluk. Her iki metin de van Heijenoort'un kaynak kitabında çevrilmiştir [@vanheijenoort1967].

Ordinallerin kümeler olarak tanımı John von Neumann'a aittir. Bu tanım, onun 19 yaşında yazdığı 1923 tarihli bir makaledeki tanımdır [@vonneumann1923]. İlkesi şuydu: her ordinal, kendinden önceki ordinallerin kümesidir. Her iyi sıralı kümenin tek bir ordinale benzer olduğunu gösterdi. Çalışması, ordinaller teorisinin değiştirme aksiyomuna ne kadar bağlı olduğunu açıkça ortaya koydu. @def:wo-ordinal içindeki tanım biçimi, yani $\in$ ile iyi sıralanmış geçişken küme, sonraki ders kitaplarındaki biçimdir.

## Buradan nereye

Bölüm 4, bütün ordinaller hakkındaki önermeleri sonlu ötesi tümevarım ile ispatlar ve bu ordinaller üzerinde fonksiyonları, @prop:wo-three-kinds içindeki üç durumla sonlu ötesi özyineleme ile tanımlar. Bölüm 5, ordinallerin toplamını, çarpımını ve kuvvetini tanımlamak için özyinelemeyi kullanır ve bu bölümdeki $\omega + 1$, $\omega \cdot 2$, $\omega^2$, $\omega^\omega$ ve $\varepsilon_0$ adlarını gerçek eşitliklere dönüştürür. Bölüm 6, $\omega_1$ ve diğer başlangıç ordinallerini genel olarak Hartogs teoremiyle kurar ve onları kardinaller olarak kullanır. Bölüm 7, her kümenin iyi sıralanabileceğini söyleyen Zermelo teoremini seçim aksiyomuyla ispatlar. Bölüm 10, her ordinal için bir aşama olacak biçimde $V_\alpha$ kümülatif hiyerarşisini kurar ve $V_{\omega + \omega}$ aşamasının değiştirme dışındaki aksiyomları sağladığını gösterir.

F4'te ve Lean'de, Mathlib'in ordinalleri izomorfizma farkıyla iyi sıralamalardır, tıpkı @sec:wo-lean içinde olduğu gibi, ve bunlar üzerindeki tümevarım gündelik ispatların bir aracıdır.

## Başka kitaplar

H. Enderton'ın *Elements of Set Theory* kitabı [@enderton1977], iyi sıralamaları, karşılaştırma teoremini ve von Neumann ordinallerini bu bölümün düzeyinde, çok sayıda alıştırmayla ele alır. K. Hrbacek ile T. Jech'in *Introduction to Set Theory* kitabı [@hrbacek1999] aynı yolu izler, iyi sıralı kümelerden ordinallere gider ve sayılabilir sıra tipleri hakkında daha fazlasını ekler. K. Kunen'in *Set Theory* kitabı [@kunen2011] daha kısadır, daha hızlı ilerler ve ordinal tanımından başlar. T. Jech'in *Set Theory* kitabı [@jech2003, Chapter 2] standart başvuru kaynağıdır ve bu bölümün olgularını birkaç sayfada belirtir.
