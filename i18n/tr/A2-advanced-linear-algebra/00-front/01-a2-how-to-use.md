---
title: Bu kitap nasıl kullanılır
source: content/A2-advanced-linear-algebra/00-front/01-a2-how-to-use.md
source_hash: "c39ea7e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Boyutu 10 olan iki kare matris veriliyor. Birini ötekine dönüştüren bir taban değişimi var mı? A1 bu soruyu, özvektörlerden oluşan bir tabanı olan matrisler için yanıtladı. Elemanları rastgele seçilmiş bir matrisin böyle bir tabanı vardır, ama diferansiyel denklemlerden, indirgeme bağıntılarından ve çizgelerden gelen birçok matrisin yoktur. Bu kitap tam yanıtı verir. Karmaşık sayılar üzerinde iki matris, ancak ve ancak aynı Jordan biçimine sahipse benzerdir. Herhangi bir cisim üzerinde iki matris, ancak ve ancak aynı rasyonel kanonik biçime sahipse benzerdir. Kitap bu yolda, sonraki matematiğin büyük bölümünün doğrusal dönüşümlerden söz ederken kullandığı dili de verir: bölüm uzayları, dual uzaylar, değişmez alt uzaylar, formlar ve tensörler. @fig:a2-chapter-graph içindeki resim, kitabın beş kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:a2-chapter-graph {fig=a2-front-chapter-graph width=0.95}
Bu kitabın on dört bölümü, beş kesimde. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Bütün kesimler Kesim I'den başlar. Kesim III, Kesim II'deki operatör polinomlarını kullanır; Kesim V ise Kesim II'deki Jordan biçimini ve Kesim III'teki spektral teoremi ve formları kullanır. Kesim IV'e yalnızca Kesim I gerekir.
:::

## Neden okumalı

A1 gerçek sayı listeleriyle ve matrislerle çalıştı. Uzayları $\mathbb{R}^n$ içindeydi ve ispatları çoğu zaman bir taban kullandı. Bu kitap herhangi bir cisim üzerindeki vektör uzaylarıyla ve bunlar arasındaki dönüşümlerle çalışır, tabanı da ancak işe yaradığında kullanır. Bu cisimler arasında kodlama teorisinin ve kriptografinin sonlu cisimleri, kesin hesabın rasyonel sayıları, kuantum mekaniğinin ve sinyal işlemenin karmaşık sayıları vardır.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- taban seçmeden bölüm uzaylarıyla ve dual uzaylarla çalışmak;
- bir operatörün etki ettiği bir uzayı değişmez alt uzaylara ayırmak ve bir matrisin minimal polinomunu, Jordan biçimini ve rasyonel kanonik biçimini bulmak;
- herhangi bir cisim üzerinde iki matrisin benzer olup olmadığına karar vermek;
- karmaşık iç çarpım uzaylarını, eşlenik operatörleri, üniter ve normal operatörleri ve spektral teoremi tam biçimiyle kullanmak;
- gerçek sayılar üzerindeki çift doğrusal formları ve kuadratik formları Sylvester'in eylemsizlik yasasıyla sınıflandırmak;
- tensör çarpımlarıyla ve dış kuvvetlerle hesap yapmak ve determinantı, bir dönüşümün en üst dış kuvvet üzerindeki etkisi olarak okumak;
- özdeğerleri ve hataları normlarla, Gershgorin diskleriyle ve min-max ile sınırlamak ve Perron-Frobenius teoremini ispatlamak;
- sayısal doğrusal cebirin başlıca algoritmalarını, maliyetleri ve kararlılıklarıyla birlikte adlandırmak.

## Bu kitap kimler için

Kitap, A1 Doğrusal Cebir kitabını bitirmiş, üniversite birinci yılının ikinci yarısındaki öğrenciler içindir. Kendi başına öğrenen ve matematiğin geri kalanının kullandığı doğrusal cebiri isteyen yetişkinler için de yazılmıştır. Birinci yılın son kitabıdır. A4 Halkalar, A6 Modüller, C1 Sayısal Analiz, N4 Adi Diferansiyel Denklemler ve N7 Fonksiyonel Analiz ondan başlar. @sec:a2-where-next, sonraki kitapların her birinin neyi kullandığını söyler.

A1'in tamamı ve F1 İspatlar kitabının ispatları gerekir: tümevarım, kümeler ve fonksiyonlar, denklik bağıntıları ve sayılabilir kümeler. Bölüm 13 ayrıca N1 Analiz kitabındaki dizileri ve serileri kullanır. Önce @sec:a2-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten A1 ya da F1 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bölümün çözdüğü bir problem ve bir resim.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımları, tam ispatlarıyla teoremleri ve örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar, kitabın kaynağındaki `examples/A2` klasöründedir ve onları kontrol eden testlerle birliktedir.
6. “Lean'de” adlı kutular. Kitabın teoremlerinin çoğu, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean ile de ispatlanmıştır. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Bu kutuları atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak bunları okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunmalı

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Her tanımı küçük örnekler üzerinde test edin. En küçük cismin iki elemanı vardır ve üç elemanlı cisim üzerindeki düzlemin yalnızca dokuz noktası vardır; bu yüzden onun tamamını çizebilirsiniz. Boyutu 2 ya da 3 olan bir matris, boyutu 100 olan bir matrisin fikirlerinin çoğunu gösterir.

Hesapları kontrol etmek için bir bilgisayar cebiri programı ya da kitabın Go programları yüklü bir bilgisayar yararlıdır. Küçük hesapları önce elle yapın.

## Gösterim

A1'de vektörler kalın yazılıyordu: $\mathbf{v}$. Bu kitapta düz yazılır: $v$. $F$ harfi bir cisimdir, $V$ ve $W$, $F$ üzerinde vektör uzaylarıdır, $T$ de bir doğrusal dönüşümdür; $T$, $V$'yi $V$ içine götürdüğünde ona operatör denir. “A1, Teorem 6.2” gibi bir gönderme, A1'deki numaralı bir ifadeyi gösterir. Bölüm 8'den itibaren karmaşık bir iç çarpım $\langle u, v \rangle$, $v$'ye göre doğrusal, $u$'ya göre eşlenik doğrusaldır. Fizik ve Lean bu sırayı kullanır. Bazı kitaplar öteki sırayı kullanır; Bölüm 8 birinden ötekine nasıl geçileceğini gösterir.

## Beş kesim

Kesim I, Bölüm 1 ile 4 arası, dili verir: herhangi bir cisim üzerinde vektör uzayları, bölüm uzayları, dual uzaylar ve bir operatörün kendi içine götürdüğü alt uzaylar. Kesim II, Bölüm 5 ile 7 arası, tek bir operatörü inceler. Minimal polinomu getirir, Cayley-Hamilton teoremini ispatlar, Jordan biçimini ve rasyonel kanonik biçimi bulur. Kesim III, Bölüm 8 ile 10 arası, uzunlukları ve açıları ekler: karmaşık iç çarpımlar, normal operatörler için spektral teorem ve çift doğrusal ve kuadratik formların sınıflandırılması. Kesim IV, Bölüm 11 ve 12, tensör çarpımlarını ve dış kuvvetleri kurar. Kesim V, Bölüm 13 ve 14, analize ve hesaplamaya yönelir.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki üç yol daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Cebir yolu: Bölüm 1 ile 7 arası, sonra Bölüm 10 ile 12 arası. A3 Gruplar, A4 Halkalar ve A6 Modüller kitaplarına götürür.
- Analiz yolu: Bölüm 1 ile 6 arası, 8, 9 ve 13. N4 Adi Diferansiyel Denklemler ve N7 Fonksiyonel Analiz kitaplarına götürür.
- Hesaplama yolu: Bölüm 1 ile 6 arası, 8, 9, 13 ve 14. C1 Sayısal Analiz, C3 Sayısal Doğrusal Cebir ve C4 Optimizasyon kitaplarına götürür.
