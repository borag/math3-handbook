---
title: Bu kitap nasıl kullanılır
source: content/S23-vectors-and-complex-numbers/00-front/01-s23-how-to-use.md
source_hash: "882fdf4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tekne, bir nehri 4 km/sa hızla dosdoğru karşıya gidiyor ve su onu akış yönünde 3 km/sa hızla sürüklüyor. Tekne nereye çıkar ve ne kadar hızlı gider? Bir üçgenin her noktasını $1 + i$ sayısıyla çarpın. Üçgene ne olur? İlk soru toplanan oklarla, ikinci soru ise karesi negatif olabilen sayılarla ilgilidir. Bu kitap, iki sorunun tek bir cevabı olduğunu gösterir: düzlemin noktaları oklar gibi toplanabilir ve sayılar gibi çarpılabilir.

## Neden okumalı

Kuvvetler, hızlar ve düzlemdeki hareketler toplanan oklardır. Karmaşık sayılarla, derecesi en az 1 olan her polinom denkleminin bir çözümü olur, dönmeler de çarpmaya dönüşür. İkisi de fizik ve mühendisliğin ilk araçlarıdır.

Kitabı bitirdiğinizde düzlemde ve uzayda vektörlerle işlem yapabilirsiniz. Uzunlukları ve açıları bulmak için iç çarpımı kullanabilir, doğruların ve düzlemlerin denklemlerini yazabilirsiniz. Karmaşık sayılarla $a + bi$ biçiminde ve kutupsal biçimde işlem yapabilir, De Moivre formülüyle herhangi bir karmaşık sayının bütün $n$. dereceden köklerini bulabilirsiniz. Bölüm 11, derecesi en az 1 olan her polinomun karmaşık sayılar arasında bir kökü olduğunu söyleyen cebirin temel teoremini verir ve bunun neden doğru olduğunu bir resimle gösterir.

## Bu kitap kimler için

Kitap, 11. ve 12. sınıf öğrencileri için ve matematiğe yeniden başlayıp üniversite matematiğine ulaşmak isteyen yetişkinler için yazıldı. Fizik, mühendislik ya da bilgisayar bilimi okuyacak öğrenciler için de yazıldı. Bu alanlarda vektörler ve karmaşık sayılar her gün kullanılır.

S19 Trigonometri kitabındaki trigonometriye ve S20 Diziler ve Seriler kitabındaki dizilere, toplamlara ve tümevarımla ispatlara ihtiyacınız var. Önceki kitaplardan koordinatları, Pisagor bağıntısını, doğrunun denklemini, kök formülünü ve polinomlarla cebiri de bilmeniz gerekir. Önce sonraki sayfalardaki testi çözün (@sec:s23-are-you-ready). Test yaklaşık 20 dakika sürer. Her cevap, o beceriyi öğreten önceki kitabın bölümünü belirtir. Böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bölümün çözdüğü ya da açıkladığı bir problem veya bir tarih parçası.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Başlamadan önce: bölümün kullandığı bu kitabın bölümleri ve önceki kitaplardaki bilgiler.
4. Öğretmenler için bir not. Siz de okuyabilirsiniz. Bölümün ağırlığını nereye verdiğini söyler ve sınavlarda en sık görülen hataları belirtir.
5. Kısımlar. Her kısım tanımlar, örnekler ve ispatlı teoremler verir. Metin aksini söylemedikçe bu kitaptaki bir ispat eksiksizdir. Her ispatı kalemle okuyun ve metnin kısa bıraktığı adımları siz doldurun.
6. “Dikkat” adlı kutular. Bu kutular, $\sqrt{-4} \cdot \sqrt{-9} = \sqrt{36}$ gibi birçok öğrencinin yaptığı bir hatayı anlatır. Her kutu hatayı ve ondan kaçınma yolunu gösterir.
7. “Lean'de” adlı kutular. Kitabın teoremleri, bir ispatın her adımını denetleyen bir bilgisayar programı olan Lean'de de ispatlanmıştır. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Bu kutuları atlayabilirsiniz ama her teoremin denetlendiğini size söylerler.
8. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular. İlerlemeden önce bunları çözün.
9. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
10. Bir özet ve yeni sembollerin listesi.
11. Dört basamaklı bir merdiven gibi dizilmiş alıştırmalar. Bir yıldız (★), bir kısmı doğrudan kullanmaktır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bazıları klasik kitaplardandır. Her alıştırmanın cevabı, çözümü ya da ipucu kendi bölümünün sonundadır.
12. “Konuşalım”: bir grupta tartışılacak sorular, bir başkasına anlatılacak bir fikir ve küçük bir proje.

## Nasıl okunur

Her vektör hesabı ve her karmaşık sayı için bir resim çizin. Vektör bir oktur, karmaşık sayı ise bir noktadır. İşaretlerde, açılarda ve bölgelerde yapılan hataların çoğu bir resimde hemen görünür. İlk bölümlerde kareli kâğıt, cetvel ve açıölçer işe yarar.

Sayıları kontrol etmek, Bölüm 10'daki birim kökleri ve düzgün çokgenleri çizmek için hesap makinesi ya da bilgisayar işe yarar. Cebiri elle yapın. Her bölüm $\sqrt{2}$ ve $\frac{\pi}{4}$ gibi tam cevaplar verir ve köklü biçim, bir ondalık gösterimin gizlediği fikri çoğu zaman gösterir.

## Kitabın iki yarısı

Bölüm 1-5 vektörlerle ilgilidir. Bölüm 1 okları toplar, Bölüm 2 onlara koordinat verir, Bölüm 3 iç çarpımı ve açıyı verir. Bölüm 4 doğruları vektör biçiminde yazar, Bölüm 5 vektörleri uzaya taşır. Bölüm 6-11 karmaşık sayılarla ilgilidir. Bölüm 6, $i^2 = -1$ olan $i$ sayısını getirir, Bölüm 7 karmaşık düzlemi, Bölüm 8 kutupsal biçimi. Bölüm 9 De Moivre formülünü, Bölüm 10 birim kökleri, Bölüm 11 cebirin temel teoremini verir.

Bölüm 6, Bölüm 1-5'teki vektörleri kullanmaz. Bu yüzden iki yarıyı istediğiniz sırayla okuyabilirsiniz. Bölüm 7 iki yarıyı birleştirir: orada karmaşık sayılar düzlemin noktaları olur ve toplamları vektörlerin toplamı olur.

## Kitabın sonunda

Kitabın sonunda, “Hazır mısınız?” testiyle aynı uzunlukta olan @sec:s23-milestone-check vardır. İki testin cevapları @sec:s23-answers içindedir. Kitap sonu değerlendirmesini geçerseniz, okul rafının son kitabı olan S24 Önkalkülüs kitabına hazırsınız demektir.
