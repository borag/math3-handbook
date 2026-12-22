---
title: "Üçgenlemeler, Euler karakteristiği ve global Gauss-Bonnet teoremi"
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/index.md
source_hash: "ad44ed7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, iki yüzeyin toplam eğriliğini $\iint K\,dA$ buldu: her yarıçaplı küre için $4\pi$, her boyuttaki dönel simit için $0$. Bu iki sayı da boyuta ya da biçime bağlı değildir ve o bölümün son kısmındaki ağlar bu iki sayıyı son basamağına kadar verdi. Bu bölüm bunun nedenini açıklıyor. Bölüm 9'daki yerel Gauss-Bonnet teoremi, tek bir haritadaki küçük bir bölge için geçerlidir. Kompakt bir yüzeyi küçük üçgenlere bölün, yerel teoremi her üçgene uygulayın ve toplayın. Ayrıtların jeodezik eğrilikleri birbirini götürür, köşelerdeki açılar $2\pi$'nin katları olarak toplanır ve geriye köşe, ayrıt ve üçgen sayılarından oluşan bir sayım kalır. @fig:ggb-opening içindeki resim sonucu üç yüzey için gösteriyor.

::: figure fig:ggb-opening {fig=g3-ggb-opening width=1.0}
Bir küre, bir simit ve iki deliği olan bir yüzey. Her yüzeyin altında: Euler karakteristiği $\chi$ ve toplam eğriliği $\iint K\,dA = 2\pi\chi$. Her yüzey, $K > 0$ olan yerde bir renkle, deliklerin çevresinde $K < 0$ olan yerde ikinci bir renkle çizilmiştir. Daha çok deliği olan bir yüzeyin eğriliği daha negatiftir.
:::

Bu sayım, Euler karakteristiği denen $\chi = V - E + F$ sayısıdır. Euler, bunun her dışbükey çokyüzlü için $2$ olduğunu buldu. Gauss ve Bonnet'nin teoremi, her kompakt yönlendirilmiş yüzey için $\iint_S K\,dA = 2\pi\chi(S)$ olduğunu söyler. Sol taraf geometridir: yüzey büküldükçe her noktada değişir. Sağ taraf topolojidir: hiç değişmeyen bir tam sayıdır. Bu yüzden bir küreyi çukurlaştırdığınızda, çukurun bir yerde yok ettiği eğrilik başka bir yerde geri gelir. Aynı teorem, bir yüzey üzerindeki bir vektör alanının sıfırlarını indeksleriyle birlikte sayar ve bir çokyüzlü için tam olarak geçerlidir; orada Descartes'ın açı eksikliği teoremidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- regüler bölgeleri ve üçgenlemelerini tanımlamak; küreyi, simidi ve daha yüksek cinsli yüzeyleri üçgenlemek;
- bir üçgenlemenin Euler karakteristiğini hesaplamak, bir altbölüntünün bunu değiştirmediğini ispatlamak ve dışbükey çokyüzlüler için Euler formülünü ispatlamak;
- Gauss-Bonnet teoremini bir regüler bölge ve kompakt yönlendirilmiş bir yüzey için ifade etmek ve ispatlamak, ayrıca toplam eğrilikleri bulmak için kullanmak;
- Euler karakteristiğinin üçgenlemeye bağlı olmadığını çıkarmak ve eğrilik işareti ile kapalı jeodezikler için sonuçlar çıkarmak;
- bir yüzeyin cinsini Euler karakteristiğiyle ilişkilendirmek ve kompakt yönlendirilebilir yüzeylerin sınıflandırmasını ifade etmek;
- bir vektör alanının yalıtılmış bir sıfırının indeksini hesaplamak, Poincaré-Hopf teoremini ve tüylü top teoremini ispatlamak;
- Descartes teoremini ve ayrık Gauss-Bonnet teoremini ispatlamak ve cinsi $0$'dan $3$'e kadar (ikisi dahil) olan ağlarda bunları bilgisayarla kontrol etmek.

## Ön koşullar

Bölüm 9'dan basit bölgelerle (@def:lgb-simple-region), eğrisel çokgenlerle (@def:lgb-curvilinear-polygon) ve bunların dış açılarıyla (@def:lgb-exterior-angle) yerel Gauss-Bonnet teoremini (@thm:lgb-gauss-bonnet) ve çatı lemmasını (@lem:lgb-frame) bilmeniz gerekir. Bölüm 8'den bir eğri boyunca kovaryant türevi, jeodezik eğriliği ve jeodezikleri bilmeniz gerekir. Bölüm 6'dan Gauss eğriliğini (@def:gcv-gauss-curvature) ve kürenin ve simidin (@prop:gcv-torus-total) toplam eğriliğini (@def:gcv-total-curvature) bilmeniz gerekir. Ayrıca kompakt bir yüzeyin eliptik noktasını (@thm:gcv-compact-elliptic) ve bir ağın açı eksikliğini (@def:gcv-angle-defect) bilmeniz gerekir. Bölüm 3'ten yönlendirilebilir yüzeyleri (@def:rsf-orientable) bilmeniz gerekir. N2'den Green teoremini (@thm:green-general) ve bir düzlem eğrisinin dolanım sayısını (@def:winding-number) bilmeniz gerekir.
