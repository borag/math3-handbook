---
title: "Yerel Gauss-Bonnet teoremi"
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/index.md
source_hash: "4e3c9410"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir top üzerine üç büyük çember yayıyla çizilen bir üçgenin açıları toplamı $\pi$'den büyüktür. Gauss, fazlalığın tam değerini buldu: bu fazlalık, Gauss eğriliğinin üçgen üzerindeki integralidir. Bonnet bu sonucu, herhangi eğrilerle sınırlanan bölgelere genişletti. Sınırın jeodezik eğriliği üçüncü bir terim olarak ortaya çıkar. @fig:lgb-opening içindeki resim, birim küre üzerindeki bir jeodezik üçgeni ve üç açısını gösteriyor.

::: figure fig:lgb-opening {fig=g3-lgb-opening width=0.6}
Birim küre üzerinde üç büyük çemberle kesilen bir jeodezik üçgen. $A$, $B$ ve $C$ köşelerindeki açıları yaklaşık $92^\circ$, $66^\circ$ ve $72^\circ$'dir. Toplamları $180^\circ$'yi yaklaşık $50^\circ$, yani radyan cinsinden yaklaşık $0.87$ aşar ve $0.87$ gölgeli üçgenin alanıdır.
:::

Bu bölümde yerel Gauss-Bonnet teoremini ispatlayacağız: yüzeyin köşeli bir eğriyle sınırlanan basit bir $R$ bölgesi için
$$ \oint \kappa_g\,ds + \iint_R K\,dA + \sum \theta_i = 2\pi , $$
eşitliği geçerlidir. Burada $\theta_i$ değerleri köşelerdeki dış açılardır. İspat, bir harita üzerinde bir çatı alır, sınırın dönüşünü bu çatıya göre ölçer ve çatının bükülmesini $K$'nin integraline çevirmek için Green teoremini kullanır. Teorem sonra şunları verir: jeodezik üçgenlerin açı toplamı, küresel bir üçgenin alanı için Girard formülü ve bir döngü boyunca taşınan vektörün dönüşü. Ayrıca Foucault sarkacının yavaş dönüşünü ve $K \le 0$ olan yerlerde jeodezikler üzerindeki sınırlamaları da verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir haritanın çatısını, onun $a$ ve $b$ bağlantı fonksiyonlarını ve bir eğrinin jeodezik eğriliğini, teğetinin çatıya göre açısından hesaplamak;
- basit bölgeleri ve eğrisel çokgenleri tanımak ve dış açılarını bulmak;
- yerel Gauss-Bonnet teoremini ifade etmek ve ispatlamak, küre kalotları ve düzlemdeki daireler üzerinde kontrol etmek;
- bir jeodezik çokgenin açı toplamını içindeki eğrilikten, küresel bir üçgenin alanını ise açılarından bulmak;
- bir döngünün holonomi açısını içindeki toplam eğrilik olarak hesaplamak ve Foucault sarkacının dönüş hızını açıklamak;
- teoremi kullanarak jeodezik ikigenleri ve $K \le 0$ olan bölgeleri sınırlayan kapalı jeodezikleri dışlamak, küçük döngülerin holonomisinden bir noktadaki $K$'yi bulmak.

## Ön koşullar

Bölüm 2'den açı fonksiyonlarına (@def:gpc-angle-function, @thm:gpc-lifting) ve köşeli durumda dönen teğetler teoremine (@thm:gpc-hopf-piecewise) ihtiyacınız var. Bölüm 3 ile 6 arasından, harita normaliyle birlikte pozitif haritalara (@eq:rsf-chart-normal), stereografik haritaya (@prop:rsf-stereographic), bir bölgenin alanıyla birlikte birinci temel forma (@def:ffm-area) ve Gauss eğriliğine (@def:gcv-gauss-curvature) ihtiyacınız var. Bölüm 8'den kovaryant türev, paralel alanlar ve paralel taşıma, jeodezik eğrilik ve jeodezikler (@def:geo-covariant-derivative, @def:geo-parallel-transport, @def:geo-geodesic-curvature, @def:geo-geodesic) gerekir. N2'den Green teoremi (@thm:green-general) ve Jordan eğri teoremi (@thm:jordan-curve) gerekir.
