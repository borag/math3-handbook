---
title: Toplanan oklar
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/index.md
source_hash: "1355ca15"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tekne bir nehrin kıyısındaki $P$ noktasından ayrılır ve saatte 4 km hızla karşıya doğru gider. Su onu saatte 3 km hızla akıntı yönünde sürükler. Tekne bir saatte aynı anda iki hareket yapar: karşıya 4 km ve nehir boyunca 3 km. @fig:river-opening içindeki çizim bu iki hareketi ok olarak gösteriyor. Tekne $P$'nin tam karşısına varmaz. $Q$ noktasına varır ve yolu, $P$'den $Q$'ya giden üçüncü oktur. Pisagor bağıntısına göre bu okun uzunluğu $\sqrt{4^2 + 3^2} = 5$ km'dir, yani teknenin hızı saatte 5 km'dir.

::: figure fig:river-opening {fig=s23-river-opening width=0.75}
Tekne bir saatte karşıya 4 km gider ve nehir onu akıntı yönünde 3 km sürükler. İki hareket birlikte onu $P$'den $Q$'ya götürür: uzunluğu 5 olan tek bir ok.
:::

Demek ki iki ok toplanıp üçüncü bir ok verebilir ve toplamın uzunluğu, uzunlukların toplamı değildir. Bu bölüm bu düşünceyi netleştiriyor. Bir tekne kaptanının her gün sorduğu bir soruyu da cevaplıyor: tekne $P$'nin tam karşısına varsın diye hangi yöne doğru gitmelidir? Cevabı @sec:combinations kısmında bulacaksınız.

Bu türden bir ok bir vektördür. Vektörler hareketleri, kuvvetleri ve hızları anlatır ve çizebileceğiniz bir kuralla toplanır. Bu bölümde yalnızca çizimlerle çalışıyoruz; Bölüm 2'de aynı vektörler koordinat kazanacak.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. iki vektörün toplamını üçgen kuralıyla ve paralelkenar kuralıyla çizmek;
2. vektörlerin toplamları, farkları ve katlarıyla hesap yapmak ve her adımı bir kuralla gerekçelendirmek;
3. üç noktanın bir doğru üzerinde olup olmadığına bir vektörün katlarıyla karar vermek;
4. bir vektörü, paralel olmayan iki vektörün bileşimi olarak yazmak;
5. bir üçgenin kenarortaylarının kesiştiği nokta gibi düzlem geometrisi bilgilerini vektörlerle ispatlamak.

## Başlamadan önce

Önceki ciltlerden düzlemin ötelemelerini, paralelkenarı ve köşegenlerini, benzer üçgenleri ve Pisagor bağıntısını bilmeniz gerekir. Bölüm her bilgiyi kullandığı yerde yeniden hatırlatır.

::: note {for=teachers}
Bölüm, vektörleri koordinatlardan önce düzlemin hareketleri (ötelemeler) olarak kurar; böylece bir vektörün uzunluğu ve (sıfır vektörü değilse) yönü olur ama yeri olmaz. Bu aşamada en sık görülen hata, bir vektörü sabit bir konumu olan bir nokta gibi görmektir; @pit:vector-has-no-place ve @exr:vector-or-point bu hatayı ele alır ve Bölüm 2 yer vektörleriyle ona yeniden döner. İkinci sık hata, okların yerine uzunlukları toplamaktır (@pit:sum-of-lengths). İspatlar, geometri ciltlerindeki paralelkenar ve benzer üçgen bilgilerini kullanır; sınıf, bütün noktaların tek bir doğru üzerinde olduğu durumları kısa bir tartışma olarak ele alabilir. Kısım 1 ve 2 birer derse sığar; üçgenin kenarortaylarının yer aldığı Kısım 4, vektörlerin bir geometri teoremini ispatladığı ilk yerdir ve tam bir ders hak eder.
:::
