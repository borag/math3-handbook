---
title: Notlar
source: content/S12-geometry-and-transformations/07-squares-and-roots/notes.md
source_hash: "a0b87c44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Babil kâtipleri yaklaşık 4000 yıl önce kareler ve karekökler üzerinde çalışıyordu. Kare tabloları vardı ve bir karekökü bulmak için kare tablosuna bakıp onu tersinden okuyorlardı [@oconnor2000z]. Yale Üniversitesi'ndeki YBC 7289 numaralı kil tablet, iki köşegeni çizilmiş bir kareyi gösterir. Merkeze yakın bir yerde 60 tabanında $1;24,51,10$ sayısı yazılıdır [@oconnor2000py]. Bizim 10 tabanımızda bu sayı yaklaşık $1.414213$ eder, 2'nin karekökü ise yaklaşık $1.414214$'tür. İki sayı ilk 5 ondalık basamakta aynıdır.

Çin'de yazılan *Matematik Sanatı Üzerine Dokuz Bölüm* adlı kitap yaklaşık MÖ 200 ile MS 50 arasında yazıldı. Dördüncü bölümü olan “Kısa Genişlik”te, alanından bir kare tarlanın kenarını ve hacminden bir küpün ayrıtını bulan problemler vardır. 12. problemden 18. probleme kadar karekök çıkarılır, son problemlerde ise küpkök çıkarılır [@oconnor2003nc]. Yöntem, @sec:sqr-between içindeki sıkıştırmanın yaptığı gibi, rakamları birbiri ardına bulur.

::: note {for=history}
Biliyor musunuz? Eski bir Yunan hikâyesine göre Delos Adası halkı bir veba salgınını nasıl durduracaklarını bir kâhine sormuş. Cevap, Apollon'un küp biçimindeki sunağını iki katına çıkarmak olmuş. İşçiler her ayrıtı iki katına çıkarmış ve böylece sunağı iki katına değil, 8 katına çıkarmışlar [@heath1921v1, Bölüm VII]. Bir küpü iki katına çıkarmak için, @ex:sqr-double-cube içindeki gibi, $\sqrt[3]{2}$ ayrıtına ihtiyaç vardır.
:::

Yunan geometricileri $\sqrt[3]{2}$ ayrıtını cetvel ve pergelle çizmek istedi ama başaramadı. MÖ 300'lü yıllarda yaşayan Menaikmos, yeni eğrilerle bir yol buldu: parabol ve hiperbol. Bu eğrileri küpü iki katına çıkarma problemi üzerinde çalışırken keşfetti [@oconnor1999m].

$\sqrt{\phantom{a}}$ işareti basılı olarak ilk kez 1525'te Christoff Rudolff'un *Die Coss* adlı cebir kitabında göründü. Pek çok yazar bu işaretin, Latince “kök” anlamına gelen *radix* sözcüğünün küçük r harfinden geldiğini düşünür. İşaretin altındaki sayının üstündeki çizgi sonradan eklendi ve René Descartes onu 1637'de işarete bağladı [@cajori1928, Cilt 1].

## Buradan nereye

Bölüm 8, $\sqrt{2}$ sayısının bir kesir olmadığını ispatlar. Bu, serideki kesir olmayan ilk sayıdır. Bölüm 9, Pisagor bağıntısıyla bir dik üçgenin kenarlarını bulmak için karekökleri kullanır. Bölüm 10 ise iki nokta arasındaki uzaklık için kullanır. Bölüm 11 ve 12, cisimlerin alan ve hacim formüllerinde kareleri ve küpleri kullanır. S15'te karekökler, kareköklü ifadeler olarak, onları sadeleştirme kurallarıyla ve her ikinci dereceden denklemi çözen formülle birlikte geri döner.

Lean kütüphanesi Mathlib'de bir gerçek sayının karekökü `Real.sqrt` adını taşır. Negatif bir sayı için 0 verir, böylece her sayı için bir değeri olur. @prop:sqr-root-abs içindeki $\sqrt{x^2} = |x|$ eşitliği `Real.sqrt_sq_eq_abs` adını taşır. @thm:sqr-product içindeki çarpım kuralı ise `Real.sqrt_mul` adını taşır [@mathlib2026].

## Başka kitaplar

Rusczyk [@rusczyk2011] kitabında kareler ve karekökler üzerine birçok problem içeren bir bölüm vardır. Kitaptaki kök tahmin etme problemleri, @sec:sqr-between kısmından sonra iyi bir sonraki adımdır. Kodaira [@kodaira1992b], Japonya'nın 9. sınıfında karekökleri, çarpım ve bölüm kurallarıyla birlikte öğretir. Jacobs [@jacobs1979], cebire ilk giriş dersi için karekökler üzerine bir bölüm içerir.
