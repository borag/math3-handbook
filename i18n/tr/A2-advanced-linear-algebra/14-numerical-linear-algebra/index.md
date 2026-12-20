---
title: Sayısal doğrusal cebir ve önümüzdeki yol
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/index.md
source_hash: "00252c0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hiçbir program $1000 \times 1000$ boyutlu bir matrisin özdeğerlerini karakteristik polinomundan bulmaz. Yüksek dereceli bir polinomun kökleri, katsayıları son basamakta değiştiğinde çok uzağa kayar ve Abel teoremi gereğince hiçbir formül onları sonlu sayıda adımda vermez. Bilgisayarlarda çalışan yöntemler yalnızca çarpımları, dönmeleri ve yansımaları kullanan yinelemelerdir ve kayan noktalı aritmetikte çalışırlar. @fig:nla-opening içindeki resim, bunların en çok kullanılanı olan QR algoritmasını iş başında gösteriyor.

::: figure fig:nla-opening {fig=a2-nla-opening width=0.95}
Özdeğerleri $32, 16, 8, 4, 2, 1$ olan $6 \times 6$ boyutlu bir $H_k$ üst Hessenberg matrisinin $k$ QR adımından sonraki elemanları. Daha koyu bir kare daha büyük bir elemandır, çerçeveli kareler ise alt köşegendir. Her adım $(i + 1, i)$ alt köşegen elemanını yaklaşık $\lambda_i / \lambda_{i + 1} = 2$'ye böler, bu yüzden $H_k$, köşegeninde özdeğerler bulunan bir üçgen matrise yakınsar.
:::

Bu bölüm alana kısa bir gezidir ve kitabı bitirir. Önce kayan noktalı aritmetik için bir model belirleriz ve iyi bir algoritmanın neyi vaat edebileceğini sorarız: biraz değiştirilmiş veriler için kesin cevap olan bir hesaplanmış cevap. Sonra üç yöntem ailesini inceleriz. QR algoritması yoğun bir matrisin bütün özdeğerlerini bulur. Krylov yöntemleri yalnızca $Av$ çarpımlarını kullanır, bu yüzden bilim ve mühendisliğin büyük seyrek matrislerinde de işe yararlar. Rastgele yöntemler, büyük bir matrisin ana kısmını birkaç rastgele örnekten bulur. Son kısım, A2'yi sürdüren ciltleri gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kayan noktalı aritmetiğin modelini ifade etmek ve bir iç çarpımın yuvarlama hatasını sınırlamak;
- ileri hatayı geri hatadan ayırt etmek ve bir algoritmayı geri hatasına ve koşul sayısına bakarak değerlendirmek;
- bir matrisi Hessenberg biçimine indirgemek ve kaydırmalı QR algoritmasını çalıştırmak;
- Arnoldi ve Lanczos yöntemleriyle bir Krylov alt uzayı kurmak ve pozitif tanımlı bir sistemi eşlenik gradyan yöntemiyle, hatayı sınırlayarak çözmek;
- rastgele örneklemeyle büyük bir matrisin yaklaşık SVD'sini bulmak;
- A2'den sonra okunacak cildi seçmek.

## Ön koşullar

N1'den kayan noktalı sayıları ve $\operatorname{fl}(x) = x(1 + \delta)$, $\lvert \delta \rvert \le u$ yuvarlama sınırını bilmeniz gerekir (@def:num-float, @prop:num-rounding, @rem:num-ieee). A1'den [[round-off-error|yuvarlama hatası]] ve [[partial-pivoting|kısmi pivotlama]] kavramlarını, LU ve QR ayrışımlarını (@alg:lu, @thm:qr), Householder yansımalarını (@def:householder-reflection, @alg:householder-qr) ve kuvvet yöntemini (@alg:power-method, @prop:power-method) bilmeniz gerekir. Ayrıca [[positive-definite|pozitif tanımlı]] matrisleri (@def:positive-definite) ve SVD'yi Eckart ve Young teoremiyle birlikte (@thm:svd, @thm:eckart-young) bilmeniz gerekir.

Bölüm 13'ten operatör normlarını, bir doğrusal denklem sisteminin koşul sayısını ve bir çözümün geri hatasını (@thm:man-perturbation, @prop:man-backward-error) ve özdeğerlerin iç içe geçmesini (@cor:man-interlacing) bilmeniz gerekir.
