---
title: Notlar
source: content/D2-combinatorics/09-mobius-inversion/notes.md
source_hash: "a975751d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

A. F. Möbius fonksiyonunu 1832'de tanıttı [@mobius1832]. Amacı, bir kuvvet serisi ile onun $x, x^2, x^3$ ve benzeri noktalardaki değerlerinin toplamı arasındaki bağıntıyı ters çevirmekti. Yüz yıl boyunca ters çevirme formülü sayı teorisinde, yani @sec:mob-computing içindeki bölenler üzerinden ters çevirme olarak yaşadı.

1930'larda iki yazar bu fikri başka kısmi sıralı kümelere taşıdı. L. Weisner 1935'te bir kafesin elemanları üzerindeki sonlu toplamları ters çevirdi [@weisner1935]. P. Hall 1936'da, sonlu bir grubun alt grup kafesi üzerinden ters çevirme yaparak üreteç kümelerini saydı [@hall1936]. Möbius fonksiyonunu, @thm:mob-hall içindeki zincirlerin işaretleri sırayla değişen sayımı olarak yazdı. Alt grupları $L_k(p)$ kafesini oluşturan bir grup için $(-1)^k p^{\binom{k}{2}}$ değerini de buldu. Bu değer @thm:mob-subspace ile verilir.

G.-C. Rota 1964'te Möbius fonksiyonunu kombinatoriğin merkezî araçlarından biri yaptı [@rota1964]. Makalesi, yerel sonlu bir kısmi sıralı kümenin geliş cebiri kavramını kurar, çarpım teoremini ispatlar ve bir çizgenin köşelerinin bölüntülerinden oluşan bir kafes üzerinden ters çevirme yaparak çizgenin kromatik polinomunu bulur. H. H. Crapo iki yıl sonra tümleme teoremini ispatladı [@crapo1966].

R. C. Lyndon, bugün adını taşıyan kelimeleri 1954'te standart diziler adıyla tanıttı [@lyndon1954]. Bunları serbest grupların incelenmesinde kullandı. K.-T. Chen, R. H. Fox ve Lyndon, Lyndon kelimelerine tek türlü çarpanlara ayrılmayı 1958'de ispatladı [@chen1958]. J.-P. Duval 1983'te çarpanları doğrusal zamanda buldu [@duval1983]. İlkel kolye sayısının formülü 1872'de C. Moreau'ya kadar uzanır. C. F. Gauss, bir asal modülünde her dereceden indirgenemez polinomların sayısını daha önce saymıştı. Bu sayım, sayı teorisi çalışmalarının ancak ölümünden sonra yayımlanan bir bölümünde yer alır.

## Buradan nereye

Bölüm 10, bir kolyenin döndürmelerini ve Burnside lemmasını kullanarak yalnızca ilkel kolyeleri değil, bütün kolyeleri sayar. D13, bu bölümdeki kısmi sıralı kümelerden ve Möbius fonksiyonlarından başlar. Sperner ve Dilworth teoremlerini, Crapo'nun tümleme teoremini ve bir kısmi sıralı kümenin zincirlerinin topolojisini ele alır. T1, sayı teorisindeki Möbius fonksiyonunu çarpımsal bir fonksiyon olarak işler. A5 ise @cor:mob-irreducible-count içindeki indirgenemez polinomların yaşadığı $\mathbb{F}_q$ cisimlerini kurar.

## Başka kitaplar

[@stanley2012, Bölüm 3], kısmi sıralı kümelerin, kafeslerin ve Möbius fonksiyonlarının, çok daha fazla örnek ve alıştırmayla verilen standart anlatımıdır. [@lidl1997, Bölüm 3], sonlu bir cisim üzerindeki indirgenemez polinomları Möbius fonksiyonuyla sayar. [@flajolet2009, Ek A], etiketsiz sınıfların serilerinin ihtiyaç duyduğu, sayı teorisindeki Möbius fonksiyonuna ilişkin bilgileri bir araya toplar.
