---
title: Notlar
source: content/C9-cryptography/06-discrete-logarithms/notes.md
source_hash: "ae7ee4e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Diffie ve Hellman değişimi 1976'da, açık anahtarları da öneren makalede yayımladı [@diffie1976]. ElGamal onu 1985'te şifreleme ve imzalara dönüştürdü [@elgamal1985]. Pollard indeksler için rho ve kanguru yöntemlerini 1978'de verdi [@pollard1978], Adleman da indis hesabı için alt üstel bir sınırı 1979'da ispatladı [@adleman1979]. Shoup genel alt sınırı 1997'de ispatladı [@shoup1997]. Cramer ve Shoup 1998'de, rastgele kâhin olmadan seçilmiş şifreli metinler altında güvenli olan ilk pratik şemayı verdi [@cramershoup1998]. Shor kuantum algoritmasını 1994'te buldu; dergi sürümü 1997'de çıktı [@shor1997]. 2015'teki Logjam çalışması, ortak kullanılan bir asal için tek bir ön hesabın ne kadar değerli olduğunu gösterdi [@adrian2015].

## Buradan nereye

Bölüm 7 bu düşünceleri eliptik eğrilere taşır; orada asal cisimler üzerindeki eğriler için indis hesabının bir benzeri bilinmez ve gruplar küçük olabilir. Bölüm 8 değişimin mesajlarını imzalar, bu da @prop:dlgc-man-in-the-middle önermesine bir cevaptır; oradaki Schnorr imzası ayrık logaritmaya dayanır. Bölüm 9, Schnorr protokolünü model alarak ayrık logaritma üzerine taahhütler ve bilgi ispatları kurar. Bölüm 11 başka problemlere dayanan standartları ele alır.

## Başka kitaplar

[@katzlindell2020, Bölüm 9-12] bu konuları daha yavaş bir tempoyla işler. [@bonehshoup2023, Bölüm 10, 11, 12 ve 16] sonuçları kesin avantajlarla ifade eder ve birçok alıştırma içerir.
