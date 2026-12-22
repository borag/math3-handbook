---
title: "Notlar"
source: content/C6-signal-processing/08-image-processing/notes.md
source_hash: "d254f505"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Radon formülünü 1917'de yayımladı. Bir İngilizce çevirisi 1986'da çıktı [@radon1917]. Cormack 1963'te, bir cismin içindeki yoğunluğun, X ışınlarının doğrular boyunca kaybından nasıl hesaplanacağını sordu ve bu problemi Radon'un makalesini bilmeden çözdü [@cormack1963]. Ramachandran ve Lakshminarayanan 1971'de X ışını ve elektron resimleri için, Fourier dönüşümleri yerine evrişimlerle, filtrelenmiş geri izdüşümü verdi [@ramachandran1971]. Hounsfield 1973'te kafa için ilk tarayıcıyı betimledi [@hounsfield1973].

Ahmed, Natarajan ve Rao II. tip kosinüs dönüşümünü 1974'te ortaya koydu ve onu Karhunen-Loève dönüşümüyle karşılaştırdı [@ahmed1974]. Wallace, onu kullanan JPEG standardını 1992'de betimledi [@wallace1992].

Marr ve Hildreth 1980'de kenarları, yumuşatılmış bir görüntünün Laplasyeninin sıfırlarında aradı [@marrhildreth1980]. Witkin *ölçek uzayı* adını 1983'te ortaya koydu [@witkin1983]. Canny 1986'da gürültü içindeki bir basamak için en iyi filtreyi aradı [@canny1986]. Bir Gauss fonksiyonunun türevi onun cevabına iyi bir yaklaşımdır, iki eşik de onundur.

Chambolle 2004'te toplam değişimle gürültü gidermenin dual problemindeki izdüşümü ve onun için bir algoritma buldu [@chambolle2004]. Beck ve Teboulle hızlandırmayı ekledi [@beckteboulle2009].

## Buradan nereye

Daha az açı ölçen bir tarayıcı daha az ışınım gerektirir. Bölüm 10, @fig:imgp-back-projection içindeki resmi az veriden, toplam değişimi en küçük olan, yani farkları seyrek olan resmi arayarak yeniden kurar. Evrişimli sinir ağlarında maskelerin elemanları seçilmez, birçok örnekten hesaplanır.

## Başka kitaplar

[@mallat2009, Bölüm 6, 10, 11 ve 13] dalgacıklarla kenarları, dönüşüm kodlamasını, gürültü gidermeyi ve ters problemleri inceler. [@natterer2001, Bölüm 2 ve 5] Radon dönüşümünün teorisini başka fonksiyon uzayları, başka tarayıcılar ve hata kestirimleriyle verir.

Mathlib'de araçların birkaçı vardır [@mathlib2026]. $u v^{\mathsf T}$ maskesi `Matrix.vecMulVec u v`'dir. Doğru üzerindeki bir Gauss fonksiyonunun dönüşümü `fourier_gaussian_pi`'dir. Boş olmayan kompakt bir küme üzerinde sürekli bir fonksiyon en küçük değerini `IsCompact.exists_isMinOn` gereğince alır ve bu, @thm:imgp-chambolle içindeki $p^*$ alanını verir. Mathlib'de ne @thm:imgp-gaussian teoreminin bir biçimini ne de bir Radon dönüşümü bulduk.
