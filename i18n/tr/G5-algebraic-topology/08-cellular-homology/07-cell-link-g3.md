---
title: "Bağlantı: Gauss-Bonnet ve Poincaré-Hopf"
source: content/G5-algebraic-topology/08-cellular-homology/07-cell-link-g3.md
source_hash: "5e03dffb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G3, Euler karakteristiğiyle, $\mathbb{R}^3$'teki pürüzsüz yüzeyler üzerinde, eğrilik ve vektör alanları aracılığıyla karşılaşır. Bu kısım onun üç kullanımını bu bölümün derecesi ve hücresel Euler karakteristiğiyle eşleştirir. Cildin geri kalanı bu kısma bağlı değildir.

## Eğrilik ve hücreler {#sec:cell-link-gauss-bonnet link=G3}

G3, kompakt bir $S$ yüzeyinin pürüzsüz bir $\mathcal{T}$ üçgenlemesi için $\chi(\mathcal{T}) = V - E + F$'yi tanımlar (@def:ggb-euler-characteristic). @thm:ggb-gauss-bonnet $\iint_S K \, dA = 2 \pi \chi(\mathcal{T})$ verir ve @thm:ggb-chi-invariant, $\chi(\mathcal{T})$'nin üçgenlemeye bağlı olmadığı sonucuna varır. Bölüm 5'in Bağlantı kısmının gösterdiği gibi, $\mathcal{T}$'nin köşeleri, açık ayrıtları ve açık üçgenleri $S$ üzerindeki bir CW yapısının hücreleridir. Demek ki $\chi(\mathcal{T})$, @def:cell-euler tanımındaki anlamda $\chi(S)$'dir.

@thm:cell-euler-invariance şimdi G3'ün açık bıraktığını verir. $\chi(S)$ sayısı, $S$'nin Betti sayılarının alterne toplamıdır, dolayısıyla homeomorf yüzeyler için, hatta aynı homotopi tipindeki yüzeyler için aynıdır. $\chi(S) = 2 - 2 g$ olan bir yüzey için, pürüzsüz biçimi ne olursa olsun, $\iint_S K \, dA = 2 \pi (2 - 2 g)$'dir. Bölüm 5 aynı sonuca değişmelileştirilmiş temel grup aracılığıyla ulaştı. Buradaki argüman, bu basit biçimde bir eğrilik integralinin bulunmadığı her boyutta da işler.

## İndeks toplamları ve tüylü top {#sec:cell-link-poincare-hopf link=G3}

G3, bir $\mathbf{w}$ vektör alanının yalıtılmış bir $\mathbf{p}$ sıfırının indeksini bir dolanım sayısı olarak tanımlar (@def:ggb-index). Pozitif bir haritada alan, $\mathbf{p}$'nin çevresindeki küçük bir çemberden birim çembere bir $\mathbf{w}/|\mathbf{w}|$ dönüşümü verir. Bunun dolanım sayısı, @sec:cell-degree kısmında $n = 1$ için yapılan açıklama gereğince, bu dönüşümün @def:cell-degree tanımındaki anlamda derecesidir. G3'ün Poincaré-Hopf teoremi (@thm:ggb-poincare-hopf), indekslerin toplamının $\chi(S)$ olduğunu söyler.

@fig:cell-hairy-ball içindeki alanın kuzey kutbunda tek bir sıfırı vardır ve yönü onun çevresinde iki kez döner. Demek ki indeksi, @thm:ggb-poincare-hopf teoreminin gerektirdiği gibi, $2 = \chi(S^2)$'dir. G3, tüylü top teoremini (@thm:ggb-hairy-ball) $\chi(S) \neq 0$ olan yüzeyler üzerindeki pürüzsüz alanlar için çıkarır. @prop:cell-hairy-ball ne pürüzsüzlük ne de yalıtılmış sıfırlar gerektirir, ama yalnızca küreleri kapsar. $S^2$ için ikisi buluşur: $S^2$ üzerinde yalıtılmış sıfırları olan bir alanın indeks toplamı $2$'dir, dolayısıyla bir sıfırı vardır.

Hopf, teoremi her boyutta ispatladı [@hopf1927]. $M$, $n$ boyutlu kompakt pürüzsüz bir manifold olsun. Bir sıfırın indeksi, çevresindeki küçük bir $S^{n-1}$ küresi üzerindeki $\mathbf{w}/|\mathbf{w}|$'nin derecesidir ve bir alanın indekslerinin toplamı $\chi(M)$'dir. @exr:cell-hopf1927, $S^n$ üzerindeki dipol alanının durumunu, yani indeksi $1 + (-1)^n = \chi(S^n)$ olan tek bir sıfırı kontrol eder.

## Dönme indeksi ve Gauss dönüşümü {#sec:cell-link-rotation link=G3}

$[a, b]$ üzerinde kapalı bir regüler $\boldsymbol{\gamma}$ düzlem eğrisinin dönme indeksi (@def:gpc-rotation-index), $\boldsymbol{\gamma}'$'nün bir açı fonksiyonunun değişiminin $2 \pi$'ye bölümüdür. @prop:gpc-winding-tangent gereğince bu, $\boldsymbol{\gamma}'$'nün $\mathbf{0}$ etrafındaki dolanım sayısıdır. Uçları yapıştırılmış $[a, b]$'yi çemberle özdeşleştirin. O zaman dönme indeksi, @def:cell-degree ve $n = 1$ için yapılan açıklama gereğince, $\boldsymbol{\gamma}' / |\boldsymbol{\gamma}'| \colon S^1 \to S^1$ dönüşümünün derecesidir. Dönen teğetler teoremi (@thm:gpc-hopf), basit bir eğri için bu derecenin $\pm 1$ olduğunu söyler. Bir sekiz şeklinin derecesi $0$'dır ve bu, teğet dönüşümü sabit bir dönüşüme homotop olan kapalı bir eğridir.

Bir boyut yukarıda teğet dönüşümü, $\mathbb{R}^3$'teki kompakt yönlendirilmiş bir $S$ yüzeyinin $\mathbf{N} \colon S \to S^2$ Gauss dönüşümü olur. Hopf bunun derecesinin $\chi(S)/2$ olduğunu gösterdi [@hopf1926]. Burada derece, @def:cell-degree tanımının 2. maddesindeki gibi, $H_2$'nin yönlendirmelerin verdiği üreteçleriyle alınır. $K \neq 0$ olan bir noktada $\mathbf{N}$ dönüşümü yerel bir difeomorfizmadır ve yerel derecesi $K$'nin işaretidir. Ölçüsü sıfır olan bir kümenin dışında $S^2$'nin noktalarının ters görüntüleri sonludur ve @lem:cell-local-sum onları bu işaretlerle sayar. Sayımın $S^2$ üzerinde integralini almak
$$ \iint_S K \, dA = 4 \pi \deg \mathbf{N} , $$
verir ve @thm:ggb-gauss-bonnet bunu $\deg \mathbf{N} = \chi(S)/2 = 1 - g$'ye dönüştürür. Yuvarlak küre için $\deg \mathbf{N} = 1$, bir dönel simit için $\deg \mathbf{N} = 0$'dır: dış yarısı $S^2$'yi $K > 0$ ile bir kez, iç yarısı $K < 0$ ile bir kez örter. Ölçüsü sıfır olan küme adımı, bu cildin ispatlamadığı Sard teoremidir [@milnor1965].
