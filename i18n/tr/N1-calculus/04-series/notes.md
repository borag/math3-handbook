---
title: Notlar
source: content/N1-calculus/04-series/notes.md
source_hash: "9e3c88ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Sonsuz sayıda terimin toplamı eski bir konudur. Arşimet, bir parabol parçasının alanını oranı $\tfrac14$ olan bir geometrik seriyle buldu. Akıl yürütmesinde sonlu toplamları ve geriye kalan kısım için bir sınırı kullandı. Bu, @prop:ser-tail içindeki yöntemdir. Nicole Oresme, 1350 dolaylarında Paris'te sonsuz serilerle uğraştı. @prop:harmonic-diverges ispatındaki gruplamayı o verdi: 2, 4, 8 terimlik blokların her biri en az $\tfrac12$ eder [@oconnor2003o]. Bu ispat unutuldu ve on yedinci yüzyılda yeniden bulundu.

On sekizinci yüzyılda Euler ve çağdaşları serilerle özgürce hesap yaptı. Euler 1734'te $\sum 1/n^2 = \pi^2/6$ eşitliğini buldu. Ayrıca $1 - 1 + 1 - \cdots = \tfrac12$ gibi ıraksak seriler için de toplamlar yazdı. Augustin-Louis Cauchy, Ecole Polytechnique öğrencileri için yazdığı 1821 tarihli Cours d'analyse adlı eserinde bu uygulamaya son verdi [@bradley2009]. Bir serinin toplamını kısmi toplamlarının limiti olarak tanımladı ve böyle bir limiti olmayan seriye ıraksak dedi. Kök testini, oran testini, yoğunlaştırma testini ve mutlak yakınsak serilerin çarpımı üzerine teoremi ispatladı [@oconnor1997c]. Bu bölümdeki testlerin çoğu onundur. @prop:ser-cauchy ile verilen ölçüt de Cours'ta yer alır, ama tam bir ispatı olmadan. İspat için gerçek sayıların tamlığı gerekir ve tamlık ancak yaklaşık elli yıl sonra kesin bir biçime kavuştu.

@sec:series-absolute kısmındaki, alterne harmonik serinin toplamını yarıya indiren yeniden düzenleme, Dirichlet'nin 1837 tarihli bir sonucudur. Bernhard Riemann, @thm:riemann-rearrangement ile verilen sonucu, fonksiyonların trigonometrik serilerle gösterimi üzerine yazdığı 1854 tarihli Habilitation tezinde ispatladı. Bu tez onun ölümünden sonra yayımlandı [@oconnor1998r]. Franz Mertens, çarpım teoreminin daha güçlü biçimini 1875'te ispatladı [@mertens1875].

Düzey 4'teki @exr:ser-primes alıştırmasının kökü Euler'e dayanır. Euler 1737'de asalların terslerinin toplamının ıraksadığını gördü. Alıştırmanın izlediği kısa ispat Paul Erdős'e (1938) aittir ve [@aigner2018, Bölüm 1] içinde toplanan ispatlardan biridir.

## Buradan nereye

Bölüm 12, @fig:ser-harmonic-integral ile gösterilen karşılaştırmayı integral testine dönüştürür. Bu test, bir seriyi has olmayan bir integralle karşılaştırır. Bölüm 14, terimleri fonksiyon olan serileri inceler ve sürekli fonksiyonların toplamının ne zaman sürekli olduğunu sorar. Bölüm 15, $\sum a_n x^n$ kuvvet serilerini kurar ve bunların hangi $x$ değerleri için yakınsadığını sorar. @sec:series-ratio-root kısmındaki oran ve kök testleri cevabı, yani bir yakınsaklık yarıçapını verir. Bölüm 16, $\exp$, $\sin$ ve $\cos$ fonksiyonlarını kuvvet serileriyle tanımlar, @ex:ser-cauchy-exp içindeki gibi @thm:cauchy-product ile $E(x)E(y) = E(x + y)$ eşitliğini ispatlar ve bu bölümün yalnızca andığı $\ln 2$ ve $\pi/4$ toplamlarını ispatlar. @alg:series-sum ve alterne seri testi için verilen hata sınırları Bölüm 13'te ve bir programın bir fonksiyonu serisinden hesapladığı her yerde yeniden karşımıza çıkar.

## Başka kitaplar

[@abbott2015, Bölüm 2] serileri dizilerle birlikte işler ve ilk kısmına, bir uyarı olarak alterne harmonik serinin yeniden düzenlenmesiyle başlar. [@rudin1976, Bölüm 3] daha kısadır ve kök ile oran testlerini üst limitle ifade eder. Böylece testler, bu bölümdeki limitler var olmasa bile uygulanabilir. [@knopp1990], çok daha fazla test ve örnek içeren, serilere dair büyük bir klasik kitaptır. [@hairer2008, Bölüm III] serilerin tarihini Euler ve Cauchy'nin özgün hesaplarıyla anlatır.
