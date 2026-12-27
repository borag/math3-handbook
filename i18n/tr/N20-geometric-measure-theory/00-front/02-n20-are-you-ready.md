---
title: Hazır mısınız?
source: content/N20-geometric-measure-theory/00-front/02-n20-are-you-ready.md
source_hash: "0b7eb8a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N11 Eliptik Denklemler, G4 Manifoldlar ve onlardan önceki kitaplardan kullandığı becerileri yoklar. Testte 15 soru vardır. Soruları kalemle ve bilgisayar kullanmadan çözün. Çoğu kişiye yaklaşık 60 dakika gerekir. Cevaplar kitabın sonunda, @sec:n20-answers kısmındadır ve her cevap, beceriyi öğreten kısmın adını verir.

12 veya daha fazla doğru yaparsanız Bölüm 1 ile başlayın. Bir soruyu kaçırırsanız, cevabının adını verdiği kısmı, bu kitabın ona ihtiyaç duyan bölümüne gelmeden önce okuyun. Soru 1-4 ve 14 Bölüm 1 için, Soru 6 ise Bölüm 2 için gereklidir. Soru 5, 10, 11 ve 12 Bölüm 3 için, Soru 13 ise Bölüm 4 için gereklidir. Soru 9 Bölüm 8 için, Soru 15 Bölüm 10 için, Soru 7 ve 8 ise Bölüm 11 için gereklidir.

## Ölçüler

1. Cantor kümesi $C$, kendisinin her biri 3 kat küçültülmüş iki kopyasından oluşur. Hausdorff boyutu $s$ kaçtır? Bir küme 3 kat büyütülürse, kümenin $\mathcal{H}^s$ ölçüsü kaç katına çıkar?
2. $f$, $[0, 1]^2$ karesi üzerinde 1, karenin dışında 0 olsun. $f$'nin küçük diskler üzerindeki ortalamalarının limitini bir iç nokta, bir kenarın ortası ve bir köşe etrafında bulun. Lebesgue türev teoremi bu limitler hakkında ne söyler?
3. $(0, 2)$, $(1, 4)$, $(3, 5)$ ve $(4.5, 8)$ aralıklarına bakın. Vitali örtü lemmasının ispatındaki gibi, en uzunundan başlayarak ayrık aralıklar seçin. Seçilen aralıkların, merkezleri etrafında üç kat büyütüldüğünde birleşimi örttüğünü kontrol edin.
4. $\mu_j$, $\mathbb{R}$ üzerinde $1/j, 2/j, \ldots, j/j$ noktalarının her birinde $1/j$ kütlesi olan ölçü olsun. $\nu_j$, $j$ noktasındaki birim kütle olsun. Kompakt destekli sürekli bir $f$ için $\int f \, d\mu_j$ ve $\int f \, d\nu_j$ integrallerinin limitlerini bulun. $\nu_j$'nin kütlesi nereye gider?
5. $\mathbb{R}^2$ üzerinde $f(x) = \max(1 - |x|, 0)$ olsun. $0 < t < 1$ için $\{f > t\}$ kümeleri nelerdir? $\int f \, dx$ integralini katmanlı pasta formülüyle bulun.

## Zayıf türevler ve eliptik denklemler

6. $|x|$ fonksiyonunun $(-1, 1)$ üzerindeki zayıf türevi nedir? $(-1, 0)$ üzerinde 0 ve $(0, 1)$ üzerinde 1 olan fonksiyonun $L^1_{\mathrm{loc}}(-1, 1)$ içinde zayıf türevi olmadığını gösterin. Bu fonksiyonun dağılım anlamındaki türevi nedir?
7. $u$, birim yuvarda $-\operatorname{div}(A\nabla u) = 0$ denkleminin $|u| \le 1$ koşulunu sağlayan bir zayıf çözümü olsun. $A$ matrisi ölçülebilirdir ve eliptiklik sabitleri 1 ve 4'tür. De Giorgi, Nash ve Moser teoremi, $1/2$ yarıçaplı yuvarda $u$ hakkında ne söyler? Teoremin sabitleri neye bağlıdır?
8. $u$'nun düzlemdeki bir $U$ bölgesi üzerindeki grafiğinin alanını yazın. Grafiği, sınır değerleri için en küçük alana sahipse $u \in C^2(U)$ hangi denklemi çözer? $ax + by + c$ ve $x^2 + y^2$ bu denklemi çözer mi?

## Formlar ve altmanifoldlar

9. $\mathbb{R}^2$ üzerinde $\omega = x \, dy - y \, dx$ olsun. $d\omega$'yı bulun ve $\omega$'nın birim çember üzerindeki integralini Stokes teoremiyle bulun.
10. $f(r, \theta) = (r\cos\theta, r\sin\theta)$ olsun. $f^*(dx \wedge dy)$ geri çekmesini bulun.
11. $F(x, y, z) = x^2 + y^2 - z^2$ olsun. Hangi $c$ değerleri için $c$, $F$'nin bir regüler değeridir? $c = 0$ için ters giden nedir?
12. $\mathbb{R}^3$ içinde kenarları $(1, 0, 2)$ ve $(0, 1, 2)$ olan paralelkenarın alanını iki yolla bulun: üç $2 \times 2$ minöründen ve kenarların iç çarpımlarının matrisinden.

## Kompaktlık ve harmonik fonksiyonlar

13. $f_j : [0, 1] \to [0, 1]$ fonksiyonlarının hepsi $|f_j(x) - f_j(y)| \le |x - y|$ eşitsizliğini sağlar. Arzelà ve Ascoli teoremi ne verir? Limit hakkında ne biliyorsunuz?
14. $\ell_j$, ayrılabilir bir Banach uzayı üzerinde normu en çok 1 olan doğrusal fonksiyoneller olsun. Banach ve Alaoglu teoremi bir alt dizi hakkında ne söyler? Bütün $\ell_j$'lerin normu 1 iken limit 0 olabilir mi?
15. Bir $u$ fonksiyonu kapalı birim diskin yakınında harmoniktir ve $u(\cos\theta, \sin\theta) = \cos^2\theta$ olur. $u(0)$ değerini bulun. Başka bir $v$ fonksiyonu bütün düzlemde harmoniktir ve $|v| \le 1$ olur. $|\nabla v(0)|$ için $R$ yarıçaplı bir diskten bir sınır bulun ve $R \to \infty$ alın. $v$ için bundan ne çıkar?
