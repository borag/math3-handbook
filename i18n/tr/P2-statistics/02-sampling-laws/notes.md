---
title: Notlar
source: content/P2-statistics/02-sampling-laws/notes.md
source_hash: "c199a6e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Örneklem varyansının ki-kare dağılımı, adından daha eskidir. 1876'da jeodezici Friedrich Robert Helmert, normal hataların sapma kareleri toplamının dağılımını, @def:sdist-helmert-matrix içindeki ortogonal değişken değiştirmesiyle buldu [@helmert1876]. Karl Pearson aynı dağılımla 1900'de uyum testinde karşılaştı. İstatistiği $\chi^2$ diye yazdı ve dağılım adını onun simgesinden aldı [@pearson1900].

William Sealy Gosset Guinness için çalışıyordu ve “Student” takma adıyla yayın yaptı [@hanley2008]. 1908 tarihli makalesinde studentlaştırılmış ortalamanın dağılımını tam bir ispat vermeden çıkardı ve sonucu, kartlardan çekilen 4'erli 750 örneklemle yaptığı bir simülasyonla kontrol etti [@student1908]. Fisher 1912'de ona, bu bölümdeki geometriyle yazılmış tam bir ispat gönderdi ve ispatı 1915'te yayımladı [@fisher1915]. @exr:sdist-fisher-geometry bu ispatı izler. $t$ harfi 1920'lerin başında kullanılmaya başlandı ve Fisher'ın 1925 tarihli kitabı tablolarını yaygınlaştırdı [@miller2026s; @fisher1925]. Fisher, iki varyansın oranı için $z = \frac12 \ln F$ ile çalıştı. George Snedecor 1934'te oranın kendisinin tablosunu çıkardı ve ona, bu harften hoşlanmayan Fisher'ın onuruna $F$ adını verdi [@snedecor1934; @miller2026f]. @thm:sdist-normal-sample teoreminin tersi 1942'de Eugene Lukacs'a aittir [@lukacs1942].

Evgeny Slutsky teoremini 1925'te, rastgele dizilerin limitleri üzerine yazdığı uzun bir makalede ispatladı [@slutsky1925]. Jay Ver Hoef, delta yönteminin kökenini Robert Dorfman'ın 1938 tarihli bir notuna kadar izledi [@verhoef2012].

## Buradan nereye

P2'nin geri kalanı bu bölüme dayanır. Bölüm 5, studentlaştırılmış ortalamayı ve $\frac{(n - 1)S^2}{\sigma^2}$ ifadesini güven aralıklarına, Bölüm 6 ise testlere dönüştürür. Bölüm 10 ile 12, @thm:sdist-projection-chi-squared teoremini bir doğrusal modelin artıklarına uygular. Bu artıkların kareler toplamı, $\sigma^2$ ile bir $\chi^2(n - p)$ değişkeninin çarpımıdır. Varyans analizindeki $F$ istatistiği, iki bağımsız ki-kare değişkeninin oranıdır. Bölüm 12'deki Cochran teoremi $\lVert \mathbf{Z} \rVert^2$ ifadesini aynı anda birçok bağımsız parçaya ayırır.

P7 Matematiksel İstatistik, delta yöntemini birçok boyuta taşır ve kantillerin asimptotik dağılımını ispatlar. P18 Dağılımdan Bağımsız Çıkarım, bu bölümdeki dağılımların yerine permütasyon ve rank argümanlarını koyar.

## Başka kitaplar

Joseph Blitzstein ve Jessica Hwang (2019), çok değişkenli normal dağılımı ve ki-kare, $t$ ve $F$ dağılımlarını birçok örnekle işler [@blitzstein2019]. Aad van der Vaart (1998), Slutsky lemmasını, delta yöntemini ve kantillerin asimptotik dağılımını tam genelliğiyle verir [@vandervaart1998]. DLMF'nin Bölüm 8'i eksik gama ve beta fonksiyonlarının özelliklerini sıralar [@olver2026]. Numerical Recipes ise @sec:sdist-chi-squared ve @sec:sdist-f içindeki serileri ve sürekli kesirleri açıklar [@press2007].

## Lean

$\mathbb{R}^p$ üzerindeki normal dağılım, Mathlib'de `ProbabilityTheory.multivariateGaussian` olarak bulunur ve @def:sdist-mvn içindeki gibi tanımlanır: standart Gauss dağılımı `ProbabilityTheory.stdGaussian`'ın $\mathbf{x} \mapsto \boldsymbol\mu + \Sigma^{1/2}\mathbf{x}$ dönüşümü altındaki görüntüsüdür. `ProbabilityTheory.stdGaussian_eq_map_pi_orthonormalBasis`, standart Gauss dağılımının herhangi bir ortonormal tabanda bağımsız standart koordinatlara sahip olduğunu söyler. Bu, @prop:sdist-orthogonal-invariance önermesidir. Slutsky teoremi, $(X_n, Y_n)$ çifti için `MeasureTheory.TendstoInDistribution.prodMk_of_tendstoInMeasure_const` olarak, çiftin sürekli bir fonksiyonu için ise `MeasureTheory.TendstoInDistribution.continuous_comp_prodMk_of_tendstoInMeasure_const` olarak bulunur. Mathlib'de gama dağılımı `ProbabilityTheory.gammaMeasure` vardır, ama ki-kare, $t$ ya da $F$ dağılımı yoktur. Bu yüzden @def:sdist-t, @def:sdist-f, @thm:sdist-projection-chi-squared ve @thm:sdist-normal-sample yenidir.
