---
title: "Notlar"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/notes.md
source_hash: "ec1f5e63"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1753'te Daniel Bernoulli, bir telin her hareketinin, her ton için bir tane olmak üzere, sinüs dalgalarının bir toplamı olduğunu ileri sürdü [@bernoulli1753]. (Cilt 1753 yılına aittir ve 1755'te basılmıştır.) Kanıtı müzikten geliyordu, çünkü bir telin birkaç tonu aynı anda duyulur. Fourier, katsayılar için integrallerle, yöntemi ısı denklemi için bir araca dönüştürdü [@fourier1822]. Ernst Chladni levhaların üzerine kum serpti, kenara bir keman yayı sürttü ve düğüm çizgilerinin resimlerini 1787'de yayımladı [@chladni1787].

Küre üzerindeki harmonik polinomlar astronomiden gelir. Legendre ve Laplace, 1780'lerde, neredeyse yuvar olan cisimlerin çekimi için bunlara gerek duydu. Laplace'ın incelemesi potansiyeli @sec:psv-sphere kısmının serisiyle açar [@laplace1785].

Weyl, @sec:psv-weyl kısmının yasasını 1912'de, integral operatörlerin özdeğerleri arasındaki eşitsizliklerle ispatladı [@weyl1912]. Makalesinin başlığı, sorunun nedenlerinden birinin adını verir: bir boşluktaki ışınımın teorisi. Orada, frekansı verilen bir sınırın altında olan dalgaları saymak gerekir. 1920'de Courant yasayı min-max formülüyle ve hata için bir sınırla yeniden ispatladı [@courant1920]. Bu bölümdeki küplü ispat onun fikrini izler. Kac'ın 1966 tarihli dersi, bir davulun biçiminin duyulup duyulamayacağını sordu [@kac1966]. Gordon, Webb ve Wolpert tonları aynı olan iki davul buldu [@gordonwebbwolpert1992].

## Buradan nereye

Bölüm 8, enerji uzayını $-\Delta u = f$'yi çözen minimum için, $\lambda_1$ hızını ise bir enerjinin azalması için kullanır. Bölüm 11 denklemleri, serinin yerini bir Fourier integralinin aldığı bütün uzay üzerinde ele alır. N11 enerji uzayını geliştirerek Sobolev uzayları teorisine ulaşır ve $\varphi_k$'lerin ne zaman sınıra kadar sürekli olduğu sorusunu cevaplar. N10'da $V(U)$ üzerindeki $-\Delta$ operatörü, sınırsız bir öz-eşlenik operatör örneği olur.

## Başka kitaplar

[@strauss2008, Bölüm 4-6, 10 ve 11], değişkenlerine ayırmayı, çok sayıda problemle disk ve yuvarı ve düzlem bölgeleri için Weyl yasasıyla birlikte min-max formülünü içerir. [@evans2010, Kısım 6.5], özfonksiyonların Sobolev uzaylarında varlığını ve ilk özfonksiyonun özelliğini ispatlar.

Mathlib'de kompakt öz-eşlenik operatörler için spektral teorem ve Rayleigh bölümünün bir minimumunda bir özvektör bulan `IsSelfAdjoint.hasEigenvector_of_isMinOn` vardır [@mathlib2026]. Laplace operatörünün bir açık küme üzerindeki özfonksiyonları, bunlar için Courant formülü ve Weyl yasası Mathlib'de yoktur.
