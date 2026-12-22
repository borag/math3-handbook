---
title: Notlar
source: content/N1-calculus/14-function-series/notes.md
source_hash: "83d0e26c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Augustin-Louis Cauchy, 1821 tarihli Cours d'analyse adlı kitabında sürekli fonksiyonlardan oluşan yakınsak bir serinin toplamının sürekli olduğunu ileri sürdü [@bradley2009]. Niels Henrik Abel 1826'da, Fourier'nin çalışmasındaki bir sinüs serisinin toplamı sıçradığı için bu serinin bir karşı örnek olduğunu belirtti. Bradley ve Sandifer, çeviriye yazdıkları notlarda teoremi ve bu itirazı ele alır [@bradley2009]. Eksik olan varsayım düzgün yakınsaklıktır. Karl Weierstrass bunu inceledi ve 1856'dan başlayarak Berlin'deki derslerinde standart bir araç hâline getirdi [@oconnor1998w]; M-testi onun adını taşır.

Ulisse Dini, @prop:fs-dini ile verilen teoremi, gerçek değişkenli fonksiyonlar teorisinin temellerine dair 1878 tarihli kitabında ispatladı [@oconnor2000u].

Weierstrass, türevi olmayan sürekli fonksiyonunu 1872'de Berlin Akademisi'ne sundu. Paul du Bois-Reymond onu 1875'te yayımladı [@duboisreymond1875]. Weierstrass'ın ispatı, $b$'nin tek tam sayı olmasını ve $ab > 1 + 3\pi/2$ olmasını gerektiriyordu; G. H. Hardy 1916'da $0 < a < 1$ ve $ab \ge 1$ koşullarının yeterli olduğunu ispatladı [@hardy1916]. Teiji Takagi, @sec:fs-nowhere-differentiable içindeki daha basit fonksiyonu 1903'te yayımladı ve fonksiyon sonraki yıllarda birkaç kez yeniden bulundu; Allaart ve Kawamura onun tarihçesini ve özelliklerini derler [@allaart2012].

Weierstrass yaklaşım teoremini 1885'te, $e^{-x^2}$ fonksiyonuyla alınan integrallere dayanan bir ispatla gösterdi. Sergei Bernstein, @sec:fs-approximation içindeki ispatı 1912'de olasılıktan bir yöntemle verdi: @def:bernstein-polynomial içindeki yazı tura atışları. Pinkus bu ispatları ve daha pek çoğunu anlatır [@pinkus2000]. Citroën'de Paul de Casteljau ve Renault'da Pierre Bézier, 1960 dolaylarında otomobil gövdelerinin biçimlerini tasarlamak için Bernstein tabanını kullandı; de Casteljau algoritması 1959 tarihlidir [@farouki2012].

## Buradan nereye

Bölüm 15, M-testini $\sum a_k x^k$ kuvvet serilerine uygular: bu seriler yakınsaklık aralığının içindeki her kapalı aralıkta düzgün yakınsar, dolayısıyla toplamları süreklidir. @cor:fs-termwise gereğince bunlar terim terim integrallenebilir ve türevlenebilir. Bölüm 16, $\exp$, $\sin$ ve $\cos$ fonksiyonlarını böyle toplamlar olarak tanımlar ve türevlerini bu yolla elde eder. Sonraki ciltlerde düzgün norm, $[a, b]$ üzerindeki sürekli fonksiyonlar uzayının normu olur ve @prop:uniform-cauchy bu uzayın tam olduğunu söyler. Weierstrass yaklaşım teoremi, polinomların yerine başka fonksiyon ailelerini koyan Stone-Weierstrass teoremine dönüşür; Fourier serileri de bu bölümün sorularını sinüs ve kosinüs toplamları için yeniden ortaya çıkarır. Bernstein polinomları ve de Casteljau algoritması, çizim programlarındaki ve yazı tipi tasarımındaki Bézier eğrilerinin temelidir.

## Başka kitaplar

Rudin [@rudin1976, Bölüm 7] bölümün tamamını özlü bir biçimde işler. Kitaptaki Teorem 7.13, Dini teoremidir. Teorem 7.18, $4^{-n}$ ölçeklerindeki bir testere dişi fonksiyonundan kurulan, hiçbir yerde türevlenemeyen bir fonksiyon verir ve Teorem 7.26, polinom çekirdeklerle alınan integrallerle ispatlanan yaklaşım teoremidir. Abbott [@abbott2015, Bölüm 6], @sec:fs-pointwise içindeki her kaybı uzun uzun tartışır ve Kısım 5.4'te Takagi'ninkine yakın bir testere dişi fonksiyonu kurar. Spivak [@spivak2008, Bölüm 24], düzgün yakınsaklığı kuvvet serilerini gözeterek işler. Pinkus [@pinkus2000], polinomlarla yaklaşımın okunaklı bir tarihçesidir ve Farouki [@farouki2012], Bernstein tabanını 1912'den bilgisayar grafiğine kadar izler.
