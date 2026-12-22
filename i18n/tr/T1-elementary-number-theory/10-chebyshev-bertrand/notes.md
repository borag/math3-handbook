---
title: Notlar
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/notes.md
source_hash: "8b532f3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler 1737'de, asallar üzerinden $(1 - p^{-s})^{-1}$ çarpımını kullanarak $\sum 1/p$ toplamının ıraksadığını ispatladı [@euler1737]. Legendre 1798'de ve 1808'de $\pi(x)$ için $x/(\log x - 1.08366)$ ifadesini önerdi. Essai'nin ikinci baskısında, bir asalın $n!$ içindeki üssü için formül yer alır [@legendre1798; @legendre1808]. Gauss 1849 tarihli bir mektubunda, $1/\log x$ yoğunluğunu 1792 dolaylarında tahmin ettiğini anımsadı. Bertrand, postulatını 1845'te ortaya koydu ve onu üç milyona kadar kontrol etti [@bertrand1845]. Chebyshev bunu 1852'de ispatladı. Aynı makale $\psi(x)$ değerini $0.92129\,x$ ile $1.10555\,x$ arasında sınırlar [@chebyshev1852]. Kummer'in binom katsayıları için kuralı 1852 tarihli makalesindedir [@kummer1852]. Mertens ise 1874'te $\sum 1/p$ toplamının sabit terimini buldu [@mertens1874].

Dirichlet, aritmetik dizilerle ilgili teoremini 1837'de ispatladı [@dirichlet1837]. Hadamard ve de la Vallée Poussin asal sayı teoremini 1896'da ispatladı [@hadamard1896; @vallee1896]. Ramanujan 1919'da Bertrand postulatının kısa bir ispatını verdi [@ramanujan1919]. Erdős'ün 1932 tarihli ispatı, primoryel için $4^n$ sınırını kullanır ve @sec:cheb-bertrand kısmındaki ispattır [@erdos1932]. $\sum 1/p$ toplamının ıraksadığının sayma yoluyla ispatı ise 1938'de yayımlandı [@erdos1938]. @sec:cheb-progressions kısmındaki $\equiv 1 \pmod n$ olan asallar için yöntem on dokuzuncu yüzyıla kadar uzanır. Green ve Tao 2004'te asalların istenildiği kadar uzun diziler içerdiğini ispatladı [@greentao2008].

## Buradan nereye

Bölüm 11, verilen büyüklükte asallara ihtiyaç duyar. Asal sayı teoremi gereğince $x$ yakınındaki rastgele bir sayı, yaklaşık $1/\log x$ olasılıkla asaldır. Bu yüzden 1024 bitlik bir asal arayışı, birkaç yüz tek sayıyı dener. T3, Dirichlet teoremini karakterler ve $L$-fonksiyonlarıyla, asal sayı teoremini ise Riemann zeta fonksiyonuyla ispatlar. Bu fonksiyonun sıfırları, $\pi(x) - \operatorname{li}(x)$ hatasını denetler. @def:cheb-valuation tanımındaki $v_p$ değerlemesi, N3'teki $p$-adik mutlak değere ve $p$-adik sayılara dönüşür. Siklotomik polinomlar, birim köklerin minimal polinomları olarak A3 ve T2'de yeniden karşımıza çıkar.

## Başka kitaplar

[@hardy2008], Chebyshev sınırlarını, Bertrand postulatını ve Mertens'in teoremlerini ispatlar ve asal sayı teoreminin elementer bir ispatını verir. [@apostol1974], $\theta$ ve $\psi$ fonksiyonlarını ve asal sayı teoreminin denk biçimlerini ele alır ve Dirichlet teoremini ispatlar. [@irelandrosen1990], $\equiv 1 \pmod n$ olan asalların sonsuzluğunu siklotomik polinomlarla ispatlar.
