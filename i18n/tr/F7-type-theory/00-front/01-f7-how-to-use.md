---
title: Bu kitap nasıl kullanılır
source: content/F7-type-theory/00-front/01-f7-how-to-use.md
source_hash: "899eb41d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean bir ispatı kabul ettiğinde neyi denetlemiştir ve verdiği cevaba neden güvenmeliyiz? F4 Biçimsel Matematik size Lean'in kabul ettiği ispatları yazmayı öğretti. F4, Lean'in kurallarını bir kullanıcının karşılaştığı biçimde kullandı: terimlerin tipleri vardır, bir önerme, terimleri kendi ispatları olan bir tiptir ve çekirdek denen küçük bir program her ispat terimini denetler. Bu kitap bu kuralları biçimsel sistemler olarak ifade eder ve onlar hakkında teoremler ispatlar. Hiç tipi olmayan bir fonksiyon hesabı olan λ-hesabından başlar. Lean'in tip teorisine varana kadar tipleri adım adım ekler ve yol boyunca sistemlerin tutarlı olduğunu ispatlar. @fig:f7-chapter-graph kitabın dört kesimini, her kesimdeki bölümleri ve kesimlerin birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:f7-chapter-graph {fig=f7-front-chapter-graph width=0.95}
Bu kitabın dört kesimi ve her kesimdeki bölümler. Bir kesimden ötekine giden ok, ikinci kesimin birinciyi kullandığını söyler. Başka okların bir zincirinden çıkan ok çizilmez, bu yüzden kesimler bir zincir oluşturur. Gölgeli Kesim I, sonraki her kesimin kullandığı λ-hesabını ve basit tipleri içerir. Kitabın çekirdeği Bölüm 1, 2, 3, 5, 7 ve 8'dir.
:::

## Neden okumalı

Lean'de bir ispat bir terimdir ve ispatı denetlemek, terimin tipini denetlemek demektir. İspatların program, önermelerin tip olduğu bu fikir Curry-Howard eşlemesidir. Birbirinden uzaklaşmış iki konuyu birleştirir: türetimleri ve kurallarıyla F2'nin mantığını ve fonksiyonları ve onların değerlendirilmesiyle programlar teorisini. Her taraf ötekini açıklar. Bir değerlendirme adımı bir ispattan bir dolambacı kaldırır, bu yüzden daha fazla sadeleştirilemeyen bir ispat, işini bitirmiş bir programdır. Bir mantık, programları her zaman durduğunda tutarlıdır, çünkü yanlış bir önermenin kapalı bir ispatı boş tipin bir değerinde durmak zorunda kalırdı ve boş tipin hiç değeri yoktur.

Kitabın dönüm noktası bu türden bir teoremdir. Girard normalleşme teoremi, bütün tipler üzerinde niceleme yapan tiplerle donatılmış λ-hesabı olan F sisteminin hiçbir teriminin sonsuz bir indirgemesi olmadığını söyler. Böylece F sisteminin mantığı olan ikinci mertebeden sezgici önerme mantığı tutarlıdır. İspat yeni bir fikir, indirgenebilirlik adaylarını gerektirir, çünkü basit tipler için işleyen yöntem, bir tip kendisi üzerinde niceleme yapabildiğinde bir döngüye girer. Aynı döngü, Lean'in yine kendisi üzerinde niceleme yapan `Prop` evreninde geri gelir.

Kitabın ikinci yarısı Lean'in tip teorisini kurar: bağımlı tipler, özyineleyicileriyle tümevarımsal tipler, tümevarımsal yapılar hesabı ve bir evren hiyerarşisi. Bütün tiplerin tipinin neden bir çelişki verdiğini, özdeşlik tipinin ne olduğunu ve univalence ilkesinin onu nasıl okuduğunu, Lean'in çekirdeğinin neyi denetlediğini ve neye güvendiğini gösterir. Bütün sistemin gücüyle biter: Lean, ZFC'nin tutarlı olduğunu ispatlar ve sonsuz sayıda erişilemez kardinal içeren ZFC, Lean'in tutarlı olduğunu ispatlar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- λ-terimlerini adlarla ve de Bruijn indisleriyle yazmak, yakalama olmadan yerine koymak ve Church-Rosser teoremini ispatlamak;
- basit tipli λ-hesabının bir terimini tiplemek, esas tipini bulmak ve güçlü normalleşmeyi Tait yöntemiyle ispatlamak;
- bir doğal çıkarım ispatını λ-terimine ve λ-terimini ispata çevirmek, bir indirgeme adımını bir ispattan bir dolambacın kaldırılması olarak okumak;
- sezgici önerme mantığının bir sekuent hesabı için kesme elemesini ispatlamak ve bunu alt formül özelliğini ve mantığın karar verilebilirliğini ispatlamakta kullanmak;
- F sisteminde çok biçimli tiplerle programlamak ve bir tipten bir bedava teorem okumak;
- Girard normalleşme teoremini indirgenebilirlik adaylarıyla ispatlamak ve ispatın neden ikinci mertebeden aritmetikte yapılamayacağını söylemek;
- Π-tipleri ve Σ-tipleri içeren terimlerin tip denetimini yapmak ve tanımsal eşitliğe normalleştirerek karar vermek;
- bir tümevarımsal tipin özyineleyicisini kurucularından yazmak ve bir kurucunun neden negatif bir tipte argüman alamayacağını söylemek;
- tümevarımsal yapılar hesabının kurallarını ifade etmek ve onları Lean'in bildirimleriyle eşleştirmek;
- Lean'in evrenlerini, `Prop` evreninin impredikatifliğini ve ispat ilgisizliğini açıklamak ve Girard paradoksunu Hurkens'in kısa biçiminde izlemek;
- özdeşlik tipinin grupoit yasalarını yol tümevarımıyla ispatlamak, univalence aksiyomunu ifade etmek ve onun Lean'in `Prop` evreniyle neden çeliştiğini söylemek;
- Lean'in çekirdeğinin neyi denetlediğini ve neye güvendiğini söylemek, Diaconescu teoremini ispatlamak ve bir teoremin kullandığı aksiyomları sıralamak;
- normalleşen bir tip teorisinin neden tutarlı olduğunu açıklamak ve Lean'in gücünü ZFC'nin gücüyle karşılaştırmak.

## Bu kitap kimin için

Kitap, F2 Mantık ve F4 Biçimsel Matematik ciltlerini bitirmiş üniversite üçüncü sınıf öğrencileri içindir. Bir ispat asistanına neden güvenilebileceğini bilmek isteyen, kendi başına öğrenen yetişkinler için de yazılmıştır; tam ispatlar, çok sayıda resim ve çalıştırılacak programlar içerir. Tipli fonksiyonel dillerin arkasındaki teoriyi öğrenmek isteyen programcılar kitapta daha kısa bir yol izleyebilir (aşağıdaki “Okuma yolları” kısmına bakın). F11 Homotopi Tip Teorisi, F13 İspat Teorisi ve F24 Büyük Ölçekli Biçimselleştirme bu kitaptan başlar.

F2'den önerme mantığı ve birinci mertebeden mantık için doğal çıkarımı, açık ve kapatılmış varsayımlarıyla birlikte, sezgici ve klasik mantık arasındaki farkı, özdeğişken koşulunu ve eksiklik teoremlerinin ifadelerini bilmeniz gerekir. F4'ten Lean 4'te kısa terimleri ve ispatları okuyup yazabilmeniz gerekir. Ayrıca fonksiyon tiplerini, bağımlı fonksiyon tiplerini, `Prop` ve `Type` evrenlerini, tümevarımsal tipleri ve özyineleyicilerini, tanımsal eşitliği ve Lean'in üç aksiyomunu bilmeniz gerekir. Önce @sec:f7-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten F2 ya da F4 kısmını gösterir, böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım tanımlar, tam ispatlarıyla teoremler ve örnekler verir. Kitabın ispatsız ifade ettiği bir teorem bunu söyler ve bir kaynak gösterir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı gösterir. Bir normalleşme ispatı gibi uzun bir ispat, numaralı adımlarla verilen planıyla ve tanımladığı yüklemlerin bir tablosuyla başlar.
5. Algoritmalar. Her bölüm, bölümün hesabı için Go dilinde küçük bir tip denetleyici ya da normalleştirici verir. Her program işini adım adım yazdırır: bir indirgemeyi bir terim listesi olarak, bir tiplemeyi bir türetim ağacı olarak, bir tanımsal eşitlik denetimini iki tarafın normalleşme adımları olarak. Bu izler, metindeki türetimlerle ve tablolarla aynı biçimdedir. Programlar kitabın kaynağındaki `examples/F7` klasöründedir ve metnin yazdırdığı her izi denetleyen testleri vardır. Kitabın birçok resmi böyle bir programın çıktısından çizilmiştir.
6. Lean. Her bölüm, kendi hesabıyla F4'te kullandığınız sistem olan Lean 4'te yeniden karşılaşır. Bir Church sayısı bir Lean terimidir, bir Π-tipi bir Lean `∀` ifadesidir, bir özyineleyici `Nat.rec`'tir ve bir teoremin aksiyomları `#print axioms` çıktısıdır. Metindeki her Lean bloğu Lean tarafından denetlenmiştir; onu yazıp aynı yargıyı görebilirsiniz. “Lean'de” adlı kutular, Lean'de ya da Mathlib kütüphanesinde bir teoremin adını ve Lean'in okuduğu biçimdeki ifadesini verir. Mathlib'de λ-hesabı ve F sistemi yoktur, bu yüzden kitabın ana teoremlerinin biçimsel sürümleri, kitabın eşlik eden kütüphanesindeki yeni çalışmalardır.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihçesi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimini ya da iki kısmın birlikte kullanılmasını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her bölümde, bölümün programlarıyla çalıştırılacak bir alıştırma ve Lean'de yapılacak bir alıştırma vardır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunur

İspatı okumadan önce denetleyiciyi çalıştırın. Bir tipleme kuralı kısadır ve ne yaptığını görmeden onu okumak kolaydır. Metindeki bir terimi bölümün denetleyicisine yazın, çalıştırın ve verdiği türetimi sayfadakiyle karşılaştırın. Sonra bir tipi değiştirin ve denetimin nerede ve neden başarısız olduğunu görün.

Her terimi üç biçimde yazın. Bu kitabın bir terimi kâğıt üzerinde adlarla yazılabilir, Go programına de Bruijn indisleriyle verilebilir ve Lean'e onun kendi sözdizimiyle verilebilir. Üçü birbirini tutmadığında birinde bir hata vardır ve onu bulmak, uyuşmalarından daha çok şey öğretir.

İki düzeyi ayrı tutun. Bu kitabın çoğu teoremi bir hesap hakkındadır: bir sistemin her teriminin belli bir özelliği olduğunu söyler. Böyle bir teoremin ispatı, terimler, tipler ya da türetimler üzerinde sıradan bir tümevarım ispatıdır, sistemin bir terimi değildir. Metin bir teoremi Lean'de ispatladığında, hesabın Lean içinde bir modelini kurar ve teoremi bu model hakkında ispatlar. Bu konudaki hataların çoğu, incelenen hesabı onu inceleyen mantıkla karıştırmaktan doğar.

“Türetim üzerinde tümevarımla” ifadesini türetim önünüzdeyken okuyun. Türetimler üzerinde tümevarımla yapılan bir ispatta her kural için bir durum vardır. Metin, fikri taşıyan durumu işler ve sıradan durumları çözümlü alıştırma olarak bırakır. İlerlemeden önce sıradan durumlardan birini kendiniz yazın.

## Gösterim

Bir λ-terimi $\lambda x.M$ diye yazılır; $M\,N$ uygulaması sola gruplanır ve $\lambda$'nın gövdesi olabildiğince sağa uzanır; $\lambda x{:}A.M$ tipli biçimdir. $M[x := N]$, $M$ içinde $x$ yerine $N$ konmasıdır; F2 formüllerdeki aynı işlem için $\varphi[t/x]$ yazmıştı. $M \to_\beta N$ bir β-indirgeme adımı, $M \twoheadrightarrow_\beta N$ bir adım dizisi, $M =_\beta N$ ise çevrimdir; aynı semboller η ya da βη ile yazıldığında η-indirgeme de eklenir. Bir bağlam $\Gamma = x_1 : A_1, \ldots, x_n : A_n$ biçimindedir ve $\Gamma \vdash M : A$, $M$'nin $\Gamma$ içinde $A$ tipinde olduğunu söyler. Basit tipler $o, p, q$ taban tiplerinden $A \to B$ ile kurulur; $A \times B$ çarpımları ve $A + B$ toplamları da vardır. F sisteminde $\forall X.A$ bir çok biçimli tip, $\Lambda X.M$ bir tip soyutlaması ve $M\,A$ bir tip uygulamasıdır. $\Pi(x : A).B$ ve $\Sigma(x : A).B$ bağımlı tiplerdir; Lean bunları `(x : A) → B` ve `(x : A) × B` diye yazar. $\Gamma \vdash A \equiv B$, $A$ ile $B$'nin tanımsal olarak eşit olduğunu söyler. Evrenler F4'teki gibi `Sort u`, `Prop` ve `Type u`'dur. $\mathrm{Id}_A(a, b)$ özdeşlik tipidir, $\mathrm{refl}_a$ onun kurucusu, $J$ ise eleme terimidir; $A \simeq B$ tiplerin bir denkliğidir. Bir sekuent $\Gamma \Rightarrow A$ diye yazılır. $\mathrm{SN}$ güçlü normalleşen terimlerin kümesidir ve $\nu(M)$, $M$'nin en uzun indirgemesinin uzunluğudur. “F2, Teorem 3.9” gibi bir gönderme, F2'deki numaralı bir ifadeyi gösterir.

## Dört kesim

Kesim I, yani Bölüm 1 ile 4 arası, λ-hesabı ve basit tipler hakkındadır. Bölüm 1 tipsiz λ-hesabını, yerine koymayı ve de Bruijn indislerini tanımlar ve Church-Rosser teoremini ispatlar. Bölüm 2 basit tipleri ekler, esas tipleri bulur ve her tipli terimin güçlü normalleşen olduğunu Tait yöntemiyle ispatlar. Bölüm 3, doğal çıkarım ile tipli terimler arasındaki Curry-Howard eşlemesidir; alt formül özelliği, doluluk problemi ve Kripke modelleri de bu bölümdedir. Bölüm 4, sezgici önerme mantığının bir sekuent hesabı için kesme elemesini ispatlar.

Kesim II, yani Bölüm 5 ve 6, çok biçimlilik hakkındadır. Bölüm 5 F sistemini tanımlar, veriyi onun içinde kodlar ve bedava teoremlerin çıktığı Reynolds soyutlama teoremini ispatlar. Bölüm 6, kitabın dönüm noktası olan Girard normalleşme teoremini indirgenebilirlik adaylarıyla, onunla birlikte de ikinci mertebeden sezgici önerme mantığının tutarlılığını ispatlar.

Kesim III, yani Bölüm 7 ile 11 arası, bağımlı tipler hakkındadır. Bölüm 7 Π-tiplerini ve Σ-tiplerini, λ-küpünü ve yapılar hesabını tanımlar ve iki yönlü bir tip denetleyici kurar. Bölüm 8 tümevarımsal tipleri, özyineleyicilerini, kesin pozitifliği ve W-tiplerini inceler. Bölüm 9 bunları tümevarımsal yapılar hesabında birleştirir ve küçük bir çekirdek kurar. Bölüm 10 evrenleri, impredikatif `Prop` evrenini, ispat ilgisizliğini ve Girard paradoksunu inceler. Bölüm 11 özdeşlik tipini, yol tümevarımını ve univalence aksiyomunu inceler.

Kesim IV, yani Bölüm 12 ve 13, Lean ve tip teorisinin gücü hakkındadır. Bölüm 12 Lean'in çekirdeğini okur: ifadelerini, tanımsal eşitlik denetimini, bölüm tiplerini ve üç aksiyomu. Bölüm 13 tutarlılığı normalleşmeyle ve modellerle ispatlar ve Lean'i küme teorileri arasına yerleştirir.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Bölüm 1, 2, 3, 5, 7 ve 8 çekirdektir ve çoğu yol onlarla başlar. Aşağıdaki yollar, hedefinize göre bölümler ekler.

- Dönüm noktasına: Bölüm 1, 2, 3, 5 ve 6.
- Lean'in çekirdeğine: çekirdek, sonra Bölüm 9, 10 ve 12.
- Univalence ilkesine: çekirdek, sonra Bölüm 9, 10 ve 11.
- F13 İspat Teorisi'ne: Bölüm 1 ile 6 arası ve T sistemi üzerine Kısım 8.1, sonra Bölüm 9, 10 ve 13.
- Programcılar için: çekirdek, sonra Bölüm 9.
- Bir dönemlik ders: Bölüm 1 ile 3 arası, 5, 7 ile 10 arası ve 12.

Bazı kısımlar bir bölümü bitirir ve başlıklarında “Bağlantı” sözcüğü bulunur. Bunlar bölümü, bu kitabın ön koşulu olmayan bir kitaba bağlar. Bu kitaplar şunlardır: tipsiz λ-hesabını bir hesaplama modeli olarak ele alan F5 Hesaplanabilirlik ve Kartezyen kapalı kategoriler, doğal dönüşümler ve kategorilerin denkliği için F6 Kategori Teorisi. Üçüncüsü, evrenler ve erişilemez kardinaller için F3 Kümeler Teorisi'dir. Bunları atlayabilirsiniz; sonraki hiçbir bölüm onlara ihtiyaç duymaz.
