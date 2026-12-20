---
title: Notlar
source: content/N1-calculus/07-derivative/notes.md
source_hash: "d0328e00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Isaac Newton, 1660'larda veba yüzünden Cambridge Üniversitesi kapalıyken kalkülüsün temellerini attı. Bir niceliği zaman içinde akan bir şey olarak düşündü ve onun değişim hızına fluxion dedi. Fluxion yöntemi üzerine yazdığı inceleme 1671'de yazıldı ama ancak 1736'da yayımlandı [@oconnor2000n]. Gottfried Wilhelm Leibniz kalkülüsünü 1672 ile 1676 arasında Paris'te geliştirdi. Bu konudaki ilk makalesi 1684'te *Acta Eruditorum* dergisinde çıktı. Makalede $d$ gösterimi ile kuvvetler, çarpımlar ve oranlar için kurallar vardı, ama ispat yoktu [@oconnor1998l]. İki bilim insanı ve izleyicileri sonradan öncelik konusunda uzun bir tartışma yürüttü. Kıta Avrupası'nda Leibniz'in gösterimi kazandı ve $\frac{dy}{dx}$ bugün hâlâ kullanılıyor.

Newton da Leibniz de “sonsuz küçük” ama sıfır olmayan niceliklerle çalıştı. Kalkülüsü eleştirenler böyle bir niceliğin ne olduğunu sordu. Bu bölümün cevabı olan fark bölümlerinin limiti, Cauchy'nin 1820'lerdeki çalışmasıyla geldi. Hairer ve Wanner [@hairer2008] bu tarihi özgün hesaplarla birlikte izler.

Matematikçiler uzun süre sürekli bir fonksiyonun çoğu noktada türevi olduğuna inandı. 1872'de Weierstrass, hiçbir noktada türevi olmayan sürekli bir fonksiyon verdi [@oconnor1998w]. 1899'da Baire tezinde, sürekli fonksiyonlardan oluşan bir dizinin limitinin yoğun bir kümenin noktalarında sürekli olduğunu ispatladı [@baire1899]. Türev böyle bir limittir ve bu, @exr:der-baire alıştırmasını verir.

## Buradan nereye

Bölüm 8, ortalama değer teoremini ispatlar ve $f'$ fonksiyonunun işaretinden çıkan sonuçları ele alır: pozitif olduğu yerde $f$ artar. Bölüm 9, teğet doğruya yüksek mertebeden türevleri ekler ve hata sınırlarıyla birlikte Taylor polinomlarını elde eder. Bölüm 11, integral almanın türev almayı geri aldığını gösterir. Bölüm 13, denklemleri Newton yöntemiyle çözmek için teğet doğruyu kullanır ve @exr:der-quotient-compute içindeki yuvarlama hatalarını ele alır. Bölüm 16, $\exp' = \exp$, $\sin' = \cos$ ve $\cos' = -\sin$ olduğunu ispatlar, sonra @thm:inverse-derivative, $\ln$, $\arcsin$ ve $\arctan$ fonksiyonlarının türevlerini verir. Çok değişkenli fonksiyonlarda bir noktadaki türev, @prop:linear-approximation içindeki doğrusal dönüşümdür ve zincir kuralı matrislerin çarpımına dönüşür.

## Başka kitaplar

Spivak [@spivak2008, Bölüm 9 ve 10], türevi ve kurallarını birçok alıştırmayla geliştirir ve ters fonksiyonun türevini Bölüm 12'de ele alır. Abbott [@abbott2015, Bölüm 5], türevlerin sürekli olup olmadığı sorusundan yola çıkar ve hiçbir noktada türevi olmayan sürekli bir fonksiyon kurar. Rudin [@rudin1976, Bölüm 5], tanımları ve kuralları birkaç sayfada verir ve zincir kuralını @sec:der-rules içindeki gibi ispatlar.
