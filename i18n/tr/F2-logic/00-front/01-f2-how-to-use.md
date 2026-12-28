---
title: Bu kitap nasıl kullanılır
source: content/F2-logic/00-front/01-f2-how-to-use.md
source_hash: "8d669974"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de mantığı kullanarak sayılar, kümeler ve fonksiyonlar hakkında teoremler ispatladınız. Bu kitap mantığın kendisini inceleme konusu yapar. Bir formül bir sembol dizgisidir, bir ispat bir programın denetleyebileceği bir ağaçtır ve bir yapı, üzerinde fonksiyonlar ve bağıntılar bulunan bir kümedir. Bu üç nesneyle matematiğin bütünü hakkında sorular sorabiliriz. Bir aksiyom kümesinin her doğru sonucu bu aksiyomlardan ispatlanabilir mi? Bir aksiyom kümesi yalnızca doğal sayıları, başka hiçbir şeyi değil, betimleyebilir mi? Bir cümlenin teorem olup olmadığına karar veren bir program var mıdır? Kitap ilk soruyu Gödel'in tamlık teoremiyle cevaplar: birinci mertebeden bir teori ancak ve ancak bir modeli varsa tutarlıdır. Kompaktlık teoremi ve Löwenheim-Skolem teoremleri bundan çıkar ve ikinci soruyu “hayır” diye cevaplar. Son bölüm, üçüncü soruyu aritmetik için cevaplayan eksiklik teoremlerini ifade eder ve bu teoremlerin F5'teki ispatlarına giden yolu gösterir. @fig:f2-chapter-graph içindeki resim, kitabın dört kesimini ve kesimlerin birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:f2-chapter-graph {fig=f2-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, kısa başlıklarla, dört kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Her kesim kendinden önceki bütün kesimleri kullanır.
:::

## Neden okumalı

Mantık, bütün matematiğin yazıldığı dildir ve bu kitap o dili matematiğin yöntemleriyle inceler. Sonuçlar, bir ispatın neler yapabileceğini ve neler yapamayacağını söyler. Lean gibi ispatları denetleyen bir bilgisayar, Bölüm 3 ve 6'nın yazdığı türden kuralları izler. Bir devrenin doğru olup olmadığına karar veren bir program, Bölüm 2'deki sağlanabilirlik problemini çözer. Karakteristiği 0 olan bütün cisimler hakkındaki bir teorem, çoğu zaman Bölüm 8'deki kompaktlık teoremiyle sonlu cisimler hakkındaki olgulardan çıkar. Hesaplanabilirlik, tip teorisi, model teorisi ve küme teorisi üzerine sonraki kitaplar buradan başlar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- önerme formüllerini ve birinci mertebeden formülleri nesne olarak okuyup yazmak, bütün formüller hakkındaki olguları kuruluşları üzerinde tümevarımla ispatlamak ve formüller üzerinde özyinelemeyle fonksiyonlar tanımlamak;
- bir formülü konjonktif ya da disjonktif normal biçime getirmek, sağlanabilirliğe DPLL algoritmasıyla karar vermek ve bir Boole cebirinde hesap yapmak;
- doğal çıkarımda türetimler yazmak ve sistemin önerme mantığı için sağlam ve tam olduğunu ispatlamak;
- yapıları, sağlamayı ve modelleri tanımlamak ve küçük durumlara sonlu yapılarda hesaplayarak karar vermek;
- Gödel'in tamlık teoremini Henkin yöntemiyle ispatlamak ve ondan kompaktlık teoremini ve Löwenheim-Skolem teoremlerini çıkarmak;
- standart olmayan modeller kurmak için kompaktlığı ve ultraçarpımları kullanmak ve bir yapılar sınıfının birinci mertebeden cümlelerle betimlenip betimlenemeyeceğine karar vermek;
- bir teorinin tam olduğunu Vaught testiyle, bir Ehrenfeucht-Fraïssé oyunuyla ya da niceleyici elemeyle ispatlamak;
- F1'deki Peano sistemini birinci mertebeden Peano aritmetiğinden ayırt etmek ve aritmetiğin standart olmayan bir modelinin sıralamasını betimlemek;
- formülleri sayılarla kodlamak, köşegen lemmasını ve Tarski teoremini ispatlamak ve iki eksiklik teoremini, ispatlarına giden yolla birlikte ifade etmek.

## Bu kitap kimler için

Kitap, F1 İspatlar'ı bitirmiş üniversite ikinci sınıf öğrencileri içindir. Kendi başına öğrenen ve bir ispatın ne olduğunu ve nereye ulaşabileceğini bilmek isteyen yetişkinler için de yazılmıştır. F5 Hesaplanabilirlik, F7 Tip Teorisi, F8 Model Teorisi, F9 Forcing ve F10 Topos Teorisi bu kitaptan başlar.

F1'in tamamı gerekir. Bu kitap onun beş bölümünü ötekilerden daha çok kullanır: bağlaçlar ve niceleyiciler üzerine Bölüm 1 ve 2, tümevarım ve özyineleme üzerine Bölüm 7, sayılabilir kümeler üzerine Bölüm 10 ve Peano sistemi üzerine Bölüm 11. Birçok okuyucu D1 Ayrık Matematik, A1 Doğrusal Cebir ve F4 Biçimsel Matematik kitaplarını da okumuştur. Bu kitap onlara ihtiyaç duymaz, ama onlarla nerede buluştuğunu söyler. Önce @sec:f2-are-you-ready testini çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten F1 kısmını belirtir, bu yüzden yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bölümün çözdüğü bir problem ve bir resim.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve F1'in bölümleri.
4. Kısımlar. Her kısım, elle ya da bir programla kontrol edebileceğiniz küçük bir örnekle başlar: bir doğruluk tablosu, üç satırlık bir türetim, dört elemanlı bir yapı. Sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı gösterir.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar, kitabın kaynağındaki `examples/F2` klasöründedir ve onları kontrol eden testlerle birliktedir. Formülleri ayrıştırır ve doğruluk tablolarını hesaplar, sağlanabilirliğe DPLL ile karar verir, türetimleri denetler, birinci mertebeden formülleri sonlu yapılarda hesaplar, terim modelleri kurar, Ehrenfeucht-Fraïssé oyunları oynar, aritmetikte hesap yapar ve Gödel numaralarını hesaplar.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın teoremlerinin birçoğu, serinin Lean kütüphanesinde Lean ile de ispatlanmıştır; Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir. Bu kitabın Kısım 3.9 ve 6.8'i, kitabın kurallarını Lean'in kurallarıyla karşılaştırır.

## Nasıl okunmalı

İspatlar bu kitabın asıl içeriğidir ve birçoğu formüller ya da türetimler üzerinde tümevarımla ispattır. Her ispatı elinizde kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

İki düzeyi birbirinden ayırın. $p \to q$ gibi bir formül, kitabın incelediği bir nesnedir. “$\Gamma \vdash \varphi$ ise $\Gamma \models \varphi$” gibi bir önerme, kitabın bu nesneler hakkında ileri sürdüğü bir iddiadır ve ispatı F1'in mantığını kullanır. Mantıktaki birçok hata bu iki düzeyi karıştırmaktan gelir.

Her tanımı küçük durumlarda deneyin. İki değişkenli bir formül, üç satırlık bir türetim ve üç ya da dört elemanlı bir yapı, kitabın fikirlerinin çoğunu gösterir. Bunları yazın ve her yeni teoremi, ispatını okumadan önce bunlar üzerinde kontrol edin. Daha büyük durumları kitabın Go programları kontrol eder.

## Gösterim

$\neg$, $\wedge$, $\vee$, $\to$, $\leftrightarrow$ ve $\bot$ sembolleri, kitabın incelediği formüllere aittir. F1, önermeler arasında “gerektirir” ve “ancak ve ancak” için $\Rightarrow$ ve $\Leftrightarrow$ yazar. Bu kitap $\Rightarrow$ ve $\Leftrightarrow$ sembollerini formüller hakkındaki kendi önermelerine ayırır ve Bölüm 1 bu iki düzeyi bir resimle gösterir. Önerme değişkenleri $p$, $q$, $r$ ve $p_0$, $p_1$, $p_2$'dir. Formüller $\varphi$, $\psi$ ve $\chi$, formül kümeleri ise $\Gamma$ ve $\Delta$ ile gösterilir. Bir $v$ doğruluk ataması, F1'in Y ve D yazdığı yerde 0 ve 1 değerlerini alır. $\Gamma \models \varphi$, $\varphi$'nin $\Gamma$'nın bir sonucu olduğunu, $\Gamma \vdash \varphi$ ise $\varphi$'nin $\Gamma$'dan türetilebilir olduğunu söyler.

Bir yapı $\mathfrak{A}$ ya da $\mathfrak{B}$ ile, evreni $A$ ya da $B$ ile gösterilir. Birçok kitap ve Lean kütüphanesi $M$ ve $N$ yazar. $\mathfrak{A} \models \varphi[s]$, $\mathfrak{A}$'nın $s$ ataması altında $\varphi$'yi sağladığını söyler ve $\mathrm{Th}(\mathfrak{A})$, $\mathfrak{A}$'da doğru olan cümlelerin kümesidir. $\mathfrak{A} \cong \mathfrak{B}$ izomorfizmayı, $\mathfrak{A} \equiv \mathfrak{B}$ elemanter denkliği gösterir; $\mathfrak{A} \preccurlyeq \mathfrak{B}$ ise $\mathfrak{A}$'nın $\mathfrak{B}$'nin bir elemanter alt yapısı olduğunu söyler. $\varphi(t/x)$, $\varphi$ içinde $x$'in serbest bulunuşlarının yerine $t$ terimini koymanın sonucudur. Aritmetikte $S$ ardıl sembolüdür, $\bar{n}$, $0$'a $n$ kez uygulanan $S$'den oluşan sayı terimidir ve $\ulcorner \varphi \urcorner$, $\varphi$'nin Gödel numarasıdır. “F1, Kısım 7.5” gibi bir gönderme, F1'in bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1-4, önerme mantığını inceler. Formülleri ve doğruluk atamalarını tanımlar, tek türlü okunabilirlik teoremini ispatlar ve formüller üzerinde tümevarımı kullanır. Normal biçimleri, Boole cebirlerini ve DPLL algoritmasıyla birlikte sağlanabilirlik problemini verir. Doğal çıkarımı kurar ve onun türettiği formüllerin tam da anlamsal sonuçlar olduğunu ispatlar. Kesim II, Bölüm 5 ve 6, niceleyicileri ekler: birinci mertebeden diller, yapılar, Tarski'nin sağlama tanımı ve $\forall$, $\exists$ ve $=$ için kurallarıyla doğal çıkarım. Kesim III, Bölüm 7 ve 8, Gödel'in tamlık teoremini Henkin yöntemiyle ispatlar ve ondan kompaktlık teoremini, ultraçarpımları ve Löwenheim-Skolem teoremlerini çıkarır. Kesim IV, Bölüm 9-11, teorileri inceler: tanımlanabilir kümeler, tam ve kategorik teoriler, niceleyici eleme, standart olmayan modelleriyle Peano aritmetiği ve eksiklik teoremlerinin ifadeleri.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik çekirdek yol: Bölüm 1, 3, 5 ve 7, Kısım 4.1-4.5, 6.1-6.6, 8.1, 8.2 ve 8.4-8.6.
- F5 Hesaplanabilirlik'e giden yol: Bölüm 1, 3, 5 ve 11, Kısım 6.1-6.5, 7.1, 7.7 ve 10.1-10.3.
- F7 Tip Teorisi'ne giden yol: Bölüm 1 ve 3, Kısım 4.1, 6.1-6.5 ve 6.8.
- F8 Model Teorisi'ne giden model teorisi yolu: Bölüm 1 ve Kısım 2.1, 2.3-2.6, 3.1-3.6 ve 4.1-4.6. Sonra Bölüm 5, Kısım 6.1-6.6, Bölüm 7, 8 ve 9 ve Kısım 10.2-10.6 gelir.
- Hesaplama yolu: Bölüm 1, Kısım 2.1, 2.2, 2.7 ve 2.8, Kısım 3.8, 5.6 ve 6.7, Kısım 9.4 ve Kısım 11.1, Go programlarıyla birlikte.
