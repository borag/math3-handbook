---
title: Notlar
source: content/S24-precalculus/09-secant-slopes/notes.md
source_hash: "63cc1302"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Pierre de Fermat, 1636 civarında, analizin bir adı bile olmasından otuz yıldan fazla önce teğetleri ve en büyük değerleri buldu. $x(b - x)$ çarpımının en büyük değerini bulmak için $x$ ve $x + e$ noktalarındaki değerleri karşılaştırdı, bunları hemen hemen eşit saydı, $e$'ye böldü ve sonra hâlâ $e$ içeren terimleri attı [@fermat1679]. Bu, @exr:sec-fermat alıştırmasındaki yöntemdir. Aynı fikri eğrilerin teğetleri için de kullandı. Yazıları, 1679'da basılmalarından çok önce mektuplarla dolaşıyordu [@stillwell2010].

Isaac Newton ve Gottfried Wilhelm Leibniz, 1660'larda ve 1680'lerde bu yöntemleri bir analize dönüştürdü. Newton, hareket eden bir niceliğin hızından, yani fluxion'dan söz etti. Leibniz ise sonsuz küçük iki farkın oranından söz etti. İkisi de $x^n$'nin $n x^{n-1}$ eğimini binom teoreminden elde etti, tıpkı @thm:sec-power teoremindeki gibi. Leonhard Euler, 1755'te bu konunun ilk tam ders kitabını yazdı. Eğimleri, yok olan artışların oranları olarak hesapladı ve $e^x$ ile $\sin x$'in eğimlerini bu bölümdeki biçimiyle buldu [@euler1755; @hairer2008].

Sonsuz küçük nicelikler pek çok okuru rahatsız etti. 1734'te filozof George Berkeley şunu sordu: bir nicelik, ona böldüğümüzde sıfırdan farklı, onu attığımızda sıfır nasıl olabilir? Bu, @pit:sec-zero kutusundaki itirazdır. Cevap limitle geldi. Augustin-Louis Cauchy, 1823'te eğimi kesen eğimlerinin limiti olarak tanımladı ve sonuçlarını @lem:sec-exp-bounds içinde kullanılan türden eşitsizliklerle ispatladı [@grabiner1983].

## Buradan nereye

N1 Analiz, bir eğrinin eğimine türev, eğim fonksiyonuna da türev fonksiyonu der ve bunu $f'$ ile yazar. N1, bir fonksiyonun limitini doğrudan tanımlar ve bunun @def:sec-slope içindeki adım dizileriyle uyuştuğunu gösterir. Çarpımlar için kuralı (@exr:sec-product alıştırmasındaki gibi), bölümler ve bileşkeler için kuralları ispatlar. Ortalama değer teoremini ispatlar. @exr:sec-chord-midpoint alıştırması bu teoremin bir örneğidir: her kesen, bir teğete paraleldir. Zirveler ve çukurlar üzerine olan teorem en iyileştirmenin ilk adımı olur. Teğet doğrusu ise Bölüm 12'deki doğrusal yaklaşım ve denklemler için Newton yöntemi olur. Bölüm 10, analizin ikinci sorusunu sorar: bir eğrinin altındaki alan. N1'in temel teoremi bu iki sorunun birbirinin tersi olduğunu gösterir. @thm:sec-exp teoremindeki “$f$'nin eğim fonksiyonu $f$'dir” denklemi ilk diferansiyel denklemdir ve fizikteki ve biyolojideki büyüme ile azalma ondan çıkar.

## Başka kitaplar

Axler [@axler2012] ve Simmons [@simmons1981], önkalkülüs kitaplarını ortalama değişim oranları ve eğrilerin eğimlerine ilk bir bakışla bitirir. Wu [@wu2020c], bir eğrinin eğimini dizilerin limitleriyle özenle işler. Rusczyk [@rusczyk2009], değişim hızları ve teğetler üzerine problemler içerir. Gelfand, Glagoleva ve Shnol [@gelfand1990b] ise artan ve azalan kısımları ve yerel maksimum ile minimum noktalarını bir grafikten okumayı öğretir. Spivak [@spivak2008] bir sonraki adımdır: türevi baştan tanımlayan ve her kuralı ispatlayan ilk bir analiz kitabıdır. Hairer ve Wanner [@hairer2008], analizin hikâyesini özgün problemlerle anlatır. Stillwell [@stillwell2010] ise Fermat'yı, Newton'u ve Leibniz'i matematik tarihi içine yerleştirir.
