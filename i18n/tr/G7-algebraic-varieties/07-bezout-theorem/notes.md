---
title: "Notlar"
source: content/G7-algebraic-varieties/07-bezout-theorem/notes.md
source_hash: "3394669f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

On sekizinci yüzyılın ilk yarısında $de$ sayısı zaten kullanılıyordu ve bir bulmacaya yol açtı. İki kübiğin dokuz ortak noktası vardır, ama dokuz nokta tek bir kübik belirlemelidir. Gabriel Cramer bunu 1750 tarihli kitabında betimledi [@cramer1750]. Leonhard Euler, aynı yıl basılan bir makalede bunun üzerine yazdı [@euler1750]. Étienne Bézout, herhangi bir sayıda denklemi olan sistemlerden bilinmeyenlerin yok edilmesini inceledi. 1779 tarihli kitabında son denklemin derecesi, genel olarak, derecelerin çarpımıdır [@bezout1779].

Max Noether $AF + BG$ formları hakkındaki teoremini 1873'te yayımladı [@noether1873]. İki kübiğin dokuzuncu noktası hakkındaki teorem Michel Chasles'ındır [@eisenbudgreenharris1996]. Arthur Cayley 1843'te bütün dereceler için bir biçimini, ama gerektirdiği koşul olmadan, ifade etti. Isaak Bacharach hatayı 1881 tarihli doktora tezinde düzeltti [@eisenbudgreenharris1996]. 1886 tarihli makalesinin başlığında Cayley'nin adı geçer [@bacharach1886]. Pascal, altıgen hakkındaki teoremini 1640'ta, basılı tek bir yaprakta ifade etti [@pascal1640].

## Buradan nereye

Bölüm 8, pürüzsüz bir düzlem eğrisi üzerinde kutupları verilen bütün fonksiyonları ve böylece eğrinin cinsini bulmak için @cor:bzt-noether-smooth sonucunu kullanır. Bölüm 9 bir eğrinin noktalarını patlatır ve @prop:bzt-singular-bound önermesindeki sayılar iki cins arasındaki fark olur.

Cilt T4, pürüzsüz bir kübik üzerindeki grup işlemi için @thm:bzt-cayley-bacharach teoremini kullanır: iki doğru üçlüsünün dokuz noktası, toplamanın birleşmeli olduğunu gösterir. Cilt G2, Pascal teoremini projektif geometrinin içinde, sayım olmadan yeniden ispatlar.

Daha yüksek boyutlu varyeteler için yerel halkanın uzunluğu her zaman doğru sayı olmaz. $X$ ve $Y$'nin $\mathbb{P}^n$'deki boyutları birbirinin tümleriyse Serre'in formülü, $\mathcal{O}_p/(I(X) + I(Y))$'nin uzunluğunu başka terimlerle düzeltir. @thm:bzt-hypersurface teoreminde bunlar $0$'dır, çünkü form bir sıfır bölen değildir. Şemaların dilinde $\mathcal{O}_p/(F, G)_p$, $F \cap G$ şemasının $p$'deki halkasıdır ve @exr:bzt-cayley-bacharach alıştırmasının, boyutu $0$ olan böyle şemalar için bir biçimi vardır.

Mathlib'de [@mathlib2026] resültant `Polynomial.resultant`'tır ve `Polynomial.resultant_eq_zero_iff` onun ne zaman $0$ olduğunu söyler. Büyük üsler için $p/(1 - X)^d$'nin katsayılarıyla çakışan polinom `Polynomial.hilbertPoly p d`'dir. Bu yazı yazılırken orada düzlem eğrileri için bir Bézout teoremi bulmadık.

## Başka kitaplar

Fulton yedi kuralı Bölüm 3'te, Bézout teoremini Noether teoremiyle birlikte Bölüm 5'te verir [@fulton1969]. Harris, Hilbert polinomlarını Ders 13'te, dereceyi Ders 18'de, birçok örnekle ele alır [@harris1992]. Eisenbud, Green ve Harris dokuzuncu noktanın hikâyesini Pappus'tan modern cebire kadar anlatır [@eisenbudgreenharris1996]. Brieskorn ve Knörrer Bézout teoremini Bölüm 6'da ispatlar ve Plücker formüllerini Bölüm 9'da ele alır [@brieskornknorrer1986].
