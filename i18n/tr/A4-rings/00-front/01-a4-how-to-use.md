---
title: Bu kitap nasıl kullanılır
source: content/A4-rings/00-front/01-a4-how-to-use.md
source_hash: "f9684a14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam sayılar ve tek değişkenli polinomlar aynı biçimde davranır. İkisinde de kalanlı bölme yapabilirsiniz, Öklid algoritmasıyla en büyük ortak böleni bulabilirsiniz ve her elemanı asalların çarpımı olarak tek biçimde yazabilirsiniz. $a$ ve $b$ tam sayı olmak üzere $a + b\sqrt{-5}$ biçimindeki sayılarda son kural bozulur: $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ ve iki çarpımdaki çarpanların hiçbiri daha fazla ayrışmaz. Bu kitap, tam sayıların ve polinomların ortak yanlarını bulur ve kuralın başka halkalarda neden bozulduğunu açıklar. Üçüncü kesimi, bir halka üzerindeki modüller hakkında tek bir teoremi ispatlar. Önceki kitapların iki sonucu bu teoremden çıkar: sonlu değişmeli grupların A3'teki sınıflandırılması ve matrislerin A2'deki kanonik biçimleri. @fig:a4-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:a4-chapter-graph {fig=a4-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, kısa başlıklarla, dört kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Kesim II'yi Kesim III ve IV kullanır, Kesim III'ü de Kesim IV kullanır.
:::

## Neden okumalı

Halka, toplama, çıkarma ve çarpma yapabildiğiniz bir kümedir. Tam sayılar, $n$ modülünde tam sayılar, polinomlar ve kare matrisler halkadır. Bu kitabın fikirleri hepsine aynı anda uygulanır. Bu fikirlerle kodlamanın ve kriptografinin kullandığı sonlu cisimleri kurabilir, bir polinomun çarpanları olup olmadığını test edebilirsiniz. Birçok denkliği birlikte çözebilir ve bir matrisin neden rasyonel kanonik biçimdeki tek bir matrise benzer olduğunu görebilirsiniz. Galois teorisi, cebirsel sayı teorisi, cebirsel geometri ve cebirsel topoloji, halkalardan ve modüllerden başlar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- halkalar, alt halkalar, idealler ve halka homomorfizmalarıyla; $\mathbb{Z}/n$, $\mathbb{Z}[i]$, $\mathbb{Z}[\sqrt{d}]$, $F[x]$ halkalarıyla, matris halkalarıyla ve fonksiyon halkalarıyla çalışmak;
- bölüm halkaları kurmak, izomorfizma teoremlerini kullanmak ve bir bölüm halkasının ne zaman tamlık bölgesi ya da cisim olduğuna karar vermek;
- bir tamlık bölgesinin kesirler cismini kurmak ve bir cismin karakteristiğini bulmak;
- bir Öklid bölgesinin esas ideal bölgesi olduğunu, bir esas ideal bölgesinde çarpanlamanın tek türlü olduğunu ispatlamak ve çarpanlamanın tek türlü olmadığı halkalar bulmak;
- Gauss lemmasını ve $R$'de çarpanlama tek türlüyse $R[x]$'te de tek türlü olduğunu ispatlamak, bir polinomun indirgenemez olup olmadığını test etmek;
- idealler için Çin kalan teoremini kullanmak; polinomların interpolasyonu onun bir özel durumudur;
- modüllerle, alt modüllerle, bölüm modülleriyle, direkt toplamlarla, serbest modüllerle ve tam dizilerle çalışmak;
- bir esas ideal bölgesi üzerinde sonlu üreteçli modüller için yapı teoremini Smith normal biçimiyle ispatlamak;
- ondan sonlu üreteçli değişmeli grupların sınıflandırmasını ve rasyonel kanonik ile Jordan biçimlerini elde etmek;
- Hilbert taban teoremini ispatlamak ve artan zincir koşulunu kullanmak.

## Bu kitap kimler için

Kitap, A3 Gruplar ve A2 İleri Doğrusal Cebir kitaplarını bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Kendi başına öğrenen ve matematiğin geri kalanının kullandığı halka teorisini isteyen yetişkinler için de yazılmıştır. İkinci yılın ikinci cebir kitabıdır. A5 Galois Teorisi, A6 Modüller, F6 Kategori Teorisi ve G5 Cebirsel Topoloji bu kitaptan başlar.

A3'ün Bölüm 1-3 ve 8'i gerekir: gruplar, homomorfizmalar, bölüm grupları, izomorfizma teoremleri ve sonlu üreteçli değişmeli gruplar. A2'nin Bölüm 1, 2 ve 5-7'si gerekir: cisimler, bölüm uzayları, bir operatörün polinomları, minimal polinom, Jordan ve rasyonel kanonik biçimler. F1'in Bölüm 6-9'u da gerekir: denklik bağıntıları, bölünebilme, asallar ve denklikler. Birçok okur T1 Temel Sayı Teorisi kitabını da okumuştur. Bu kitap ona dayanmaz, ama onunla nerede buluştuğunu söyler. Önce @sec:a4-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten A3, A2 ya da F1 kısmının adını verir; böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım bir resimle ya da sayılarla küçük bir örnekle başlar, sonra tanımları, tam ispatlı teoremleri ve daha fazla örneği verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar kitabın kaynağındaki `examples/A4` klasöründedir ve onları kontrol eden testlerle birliktedir. $\mathbb{Z}/n$ içinde ve sonlu cisimlerde hesap yaparlar, Gauss tam sayılarını çarpanlarına ayırırlar, polinomların indirgenemez olup olmadığını test ederler ve denklik sistemlerini çözerler. Ayrıca Smith normal biçimini ve bir matrisin kanonik biçimlerini hesaplarlar ve bir tek terimli idealin üreteçlerini bulurlar.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardandır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın teoremlerinin birçoğu, serinin Lean kütüphanesinde Lean ile de ispatlanmıştır; Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.

## Nasıl okunmalı

İspatlar bu kitabın asıl içeriğidir. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce, birkaç dakika boyunca fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Her tanımı küçük halkalarda test edin. 12 modülündeki tam sayılar, düzlemin noktaları olarak çizilen Gauss tam sayıları, katsayıları 2 modülünde olan polinomlar ve $2 \times 2$ matrisler kitabın fikirlerinin çoğunu gösterir. Tablolarını yazın, resimlerini çizin ve her yeni teoremi, ispatını okumadan önce bunlar üzerinde kontrol edin.

Büyük halkalarla yapılan hesapları kontrol etmek için bilgisayar yararlıdır ve kitabın Go programları bunların çoğunu yapar. Küçük olanları önce elle yapın.

## Gösterim

Bu kitaptaki her halkanın bir $1$ elemanı vardır ve bir halka homomorfizması $1$'i $1$'e götürür. Bazı kitaplar bir $1$ istemez; Bölüm 1 bunun bir örneğini verir. Bölüm 3'ten itibaren halkalar değişmelidir ve metin bunu, önemli olduğu yerlerde söyler. $R^\times$, bir $R$ halkasının tersinir elemanlar grubudur; A3'teki $U(n) = (\mathbb{Z}/n)^\times$ gibi. $(a)$, $a$'nın ürettiği idealdir ve $(a_1, \dots, a_n)$, $a_1, \dots, a_n$'nin ürettiği idealdir. $I + J$, $IJ$ ve $I \cap J$, iki idealin toplamı, çarpımı ve kesişimidir. $R/I$ bölüm halkasıdır ve $a + I$, $a$'nın sınıfıdır.

$\mathbb{Z}/n$, A3'teki gibi $n$ modülündeki tam sayılar halkasıdır ve $\mathbb{F}_p$, bir $p$ asalı için $\mathbb{Z}/p$ cismidir. $R[x]$, katsayıları $R$'de olan polinomlar halkasıdır, $F(x)$, bir $F$ cismi üzerinde rasyonel fonksiyonlar cismidir ve $\operatorname{Frac} R$, bir $R$ tamlık bölgesinin kesirler cismidir. $\mathbb{Z}[\sqrt{d}]$, $a$ ve $b$ tam sayı olmak üzere $a + b\sqrt{d}$ sayılarının halkasıdır ve $N(a + b\sqrt{d}) = a^2 - db^2$ bunların normudur. Modüller $M$ ve $N$ ile yazılır, $R^n$, rankı $n$ olan serbest modüldür ve $\operatorname{Hom}_R(M, N)$, $M$'den $N$'ye homomorfizmaların kümesidir. $F$ üzerinde bir $V$ vektör uzayında bir $T$ doğrusal operatörü için $V_T$, A2, Bölüm 7'deki gibi, $F[x]$ üzerinde modül olarak $V$'dir. “A3, Kısım 8.4” gibi bir gönderme, A3'ün bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1-3, dili verir: halkalar ve örnekleri, idealler ve homomorfizmalar, izomorfizma teoremleriyle bölüm halkaları, asal ve maksimal idealler, tamlık bölgeleri ve kesirler cisimleri. Kesim II, Bölüm 4-7, çarpanlama hakkındadır. Öklid bölgelerini, esas ideal bölgelerini ve tek türlü çarpanlama bölgelerini karşılaştırır, Gauss lemmasını ispatlar, indirgenemez polinomlar için testler verir ve halkalar için Çin kalan teoremini ispatlar. Kesim III, Bölüm 8-10, modülleri ve homomorfizmalarını verir, bir esas ideal bölgesi üzerinde yapı teoremini Smith normal biçimiyle ispatlar ve A2'nin kanonik biçimlerini ondan elde eder. Kesim IV, Bölüm 11, zincir koşullarını ve Hilbert taban teoremini verir; değişmeli cebirin başlangıcıdır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik çekirdek yol: Bölüm 1-5, Kısım 6.1-6.3, Bölüm 7 ve Bölüm 8-9.
- A5 Galois Teorisi'ne giden yol: Bölüm 1-6.
- A6 Modüller'e giden yol: Bölüm 1, 2, 4, 8, 9 ve 11.
- Doğrusal cebir yolu: Bölüm 1, 2, 4, 8, 9 ve 10.
- Sayı teorisi yolu: Bölüm 1-4, Bölüm 7 ve Kısım 11.6.
- Hesaplama yolu: Kısım 2.6, 4.3, 6.4-6.6, 7.5, 9.3 ve 11.4, Go programlarıyla birlikte.
