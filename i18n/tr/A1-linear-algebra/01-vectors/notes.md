---
title: Notlar
source: content/A1-linear-algebra/01-vectors/notes.md
source_hash: "c82c6ccc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Vektörler geç, analizden sonra ortaya çıktı. 1843'te William Rowan Hamilton, $a + bi + cj + dk$ biçimindeki sayılar olan kuaterniyonları buldu ve $bi + cj + dk$ kısmına vektör adını verdi. 1844'te Hermann Grassmann, istenen sayıda boyutta genişletilmiş niceliklerin bir hesabını yayımladı. Bu hesapta toplamlar, katlar ve bizim vektörel çarpımımıza yakın bir çarpım vardı, ama on yıllarca çok az okur onu anladı. 1880'lerde Yale'de Josiah Willard Gibbs ve İngiltere'de Oliver Heaviside, kuaterniyonlardan fiziğin ihtiyaç duyduğu kısımları aldı. İç çarpımı ve vektörel çarpımı, $\mathbb{R}^3$ içindeki vektörlerin ayrı bir cebiri hâline getirdiler. Bu bölümün kalın harfli, noktalı ve çarpı işaretli gösterimi onlarınkine yakındır. [@crowe1967], Hamilton'ın ve Gibbs'in izleyicileri arasındaki uzun tartışma da dâhil olmak üzere tarihin tamamını anlatır.

Cauchy-Schwarz eşitsizliğinin üç adı vardır, çünkü üç kez bulunmuştur. Augustin-Louis Cauchy, 1821 tarihli analiz dersinde onu toplamlar için ispatladı. Viktor Bunyakovsky 1859'da integraller için olan biçimini ispatladı ve Hermann Amandus Schwarz bu biçimi 1888'de yeni bir yöntemle yeniden ispatladı. @exr:cs-discriminant içinde istenen, $t$ cinsinden bir ikinci dereceden polinomla yapılan ispat Schwarz'a dayanır. [@steele2004, Bölüm 1] bu tarihi ve başka birçok ispatı verir. Aynı kitap, @prop:cross-orthogonal içindeki Lagrange özdeşliğini $n$ eleman için ispatlar [@steele2004, Bölüm 3]. Joseph-Louis Lagrange bu özdeşliği 1773'te üçgen piramitler üzerine bir makalede kullandı.

İskenderiyeli Heron, birinci yüzyılda, bir üçgenin alanını üç kenarından veren formülü verdi. @exr:heron bu formülü vektörel çarpımdan türetir. [@heath1921] onun ispatını verir. Bu ispat çemberleri ve benzer üçgenleri kullanır, vektör kullanmaz.

## Buradan nereye

Bu cildin geri kalanı, bu bölümün iki fikri üzerine kurulur. Doğrusal bileşimler, Bölüm 2'de doğrusal denklem sistemlerine, Bölüm 3'te matrislere götürür. Orada bir matrisle bir vektörün çarpımı, sütunların bir doğrusal bileşimidir. Germe ve “bu vektör şunların bir bileşimi mi?” testi, Bölüm 4 ve 5'te alt uzaylara, tabanlara ve boyuta götürür. İç çarpım, uzunluklar ve açılar Bölüm 10'da geri gelir ve orada iç çarpımlara dönüşür. Ortogonal izdüşüm de Bölüm 11'de en küçük karelerin aracı olur. Karma çarpım ilk determinanttır ve Bölüm 7 onu $\mathbb{R}^n$ içinde bir hacim yapar.

Bu cildin dışında, $\mathbb{R}^3$ içindeki vektörler fizikte kuvvetleri, hızları ve alanları taşır. Vektörel çarpım ise torku ve hareket eden bir yüke etki eden kuvveti verir. Çok elemanlı vektörler, istatistiğin ve makine öğrenmesinin ana veri türüdür. Orada @sec:r-n kısmındaki kosinüs benzerliği metinleri ve görüntüleri karşılaştırır.

## Başka kitaplar

[@strang2023, Bölüm 1] aynı biçimde, doğrusal bileşimlerle ve iç çarpımla başlar ve ilk sayfadan itibaren matrislere daha fazla ağırlık verir. [@hefferon2020, Bölüm Bir, Kısım II], doğrusal denklem sistemlerinden sonra $\mathbb{R}^n$ içindeki vektörleri işler ve “Topics” kısımları birçok alıştırmayla uygulamalar verir. [@axler2024, Bölüm 1] $\mathbb{R}^n$ ve $\mathbb{C}^n$ uzaylarını tanımlar ve bu bölümün geometrisine girmeden hemen soyut vektör uzaylarına geçer. Axler'i bu cildin Bölüm 4'ünden sonra okuyun.
