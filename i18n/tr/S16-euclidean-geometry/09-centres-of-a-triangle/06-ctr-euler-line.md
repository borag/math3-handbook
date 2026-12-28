---
title: Euler doğrusu
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/06-ctr-euler-line.md
source_hash: "78cf5fcd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bir üçgenin dört merkezi var: çevrel çemberin merkezi $O$, iç teğet çemberin merkezi $I$, ağırlık merkezi $G$ ve diklik merkezi $H$. Bir üçgeni dikkatle çizin ve $O$, $G$ ve $H$ noktalarını işaretleyin. Bu noktalar, $G$ diğer ikisinin arasında olacak biçimde tek bir doğru üzerinde duruyor gibi görünür (@fig:ctr-euler). Leonhard Euler bunu 1760'larda uzun bir hesapla buldu [@euler1767]. Benzer üçgenlerle ispat kısadır.

::: theorem thm:ctr-euler-line (Euler doğrusu)
$ABC$, eşkenar olmayan bir üçgen olsun. O zaman çevrel çemberinin merkezi $O$, ağırlık merkezi $G$ ve diklik merkezi $H$ tek bir doğrunun farklı noktalarıdır, $G$ noktası $O$ ile $H$ arasındadır ve
$$ GH = 2\,OG . $$
Eşkenar üçgende $O = G = H$ olur.
:::

::: figure fig:ctr-euler {fig=s16-ctr-euler width=0.64}
$AD$ kenarortayı $G$ noktasından geçer ve $AG = 2\,GD$ olur. $OG$ doğrusu üzerinde $GH = 2\,OG$ olan $H$ noktası $A$ köşesinden inen yüksekliğin üzerindedir, çünkü boyalı $GAH$ ve $GDO$ üçgenleri benzerdir ve $AH \parallel DO$ olur.
:::

::: proof
Eşkenar durum @ex:ctr-isosceles-centres ile verilmiştir. Şimdi $ABC$ eşkenar olmayan bir üçgen olsun ve $D$, $E$, $F$ sırasıyla $BC$, $CA$, $AB$ kenarlarının orta noktaları olsun.

Önce $O \ne G$ olduğunu gösterelim. $O = G$ olsun. $G$ noktası $A$ ile $D$ arasındadır, bu yüzden $G \ne D$ olur ve $OD$ doğrusu $AD$ doğrusudur. $OD$ doğrusu $BC$ doğru parçasının orta dikmesidir, bu yüzden $AD \perp BC$ olur. O zaman $ADB$ ve $ADC$ üçgenleri KAK eşlik kuralına göre eştir: $BD = DC$, ortak kenar $AD$ ve $D$ köşesindeki dik açılar. Böylece $AB = AC$ olur. Aynı biçimde $BA = BC$ olur ve üçgen eşkenar çıkar. Bu ise yanlıştır.

Cetvel aksiyomuna göre, $GO$ ışınının zıt ışını üzerinde $GH' = 2\,OG$ olan bir $H'$ noktası vardır. Yani $G$ noktası $O$ ile $H'$ arasındadır. $H'$ noktasının $A$ köşesinden inen yükseklik üzerinde olduğunu gösterelim.

Önce $O$ noktasının $AD$ doğrusu üzerinde olmadığını varsayalım. O zaman $O \ne D$ olur ve $H' \ne A$ olur, çünkü aksi hâlde $OG$ doğrusu $AD$ doğrusu olurdu. $GAH'$ ve $GDO$ üçgenlerinde $G$ köşelerindeki açılar ters açılardır, bu yüzden eşittir. @thm:ctr-centroid gereği $GA = 2\,GD$ olur ve $H'$ noktasının seçiminden $GH' = 2\,GO$ olur. Benzer üçgenler için KAK kuralına göre (@thm:smr-sas) $\triangle GDO \sim \triangle GAH'$ olur ve oran 2'dir. Yani $\angle GAH' = \angle GDO$ olur. $H'$ ve $O$ noktaları $AD$ doğrusunun farklı taraflarındadır, çünkü $OH'$ doğru parçası bu doğruyu $G$ noktasında keser. Demek ki bunlar, $AH'$ ve $DO$ doğrularının $AD$ keseniyle oluşturduğu eşit iç ters açılardır ve $AH' \parallel DO$ olur (@thm:pll-alternate-parallel). $DO$ doğrusu $BC$ doğrusuna diktir, bu yüzden $AH'$ de $BC$ doğrusuna diktir (@cor:pll-perp-to-parallel). Böylece $H'$ noktası $A$ köşesinden inen yükseklik üzerindedir.

Şimdi $O$ noktasının $AD$ doğrusu üzerinde olduğunu varsayalım. $O \ne D$ ise $AD$ doğrusu $OD$ doğrusudur ve bu doğru $BC$ doğrusuna diktir, bu yüzden $AD$ doğrusu $A$ köşesinden inen yüksekliktir. $H'$ noktası $OG$ doğrusu üzerindedir ve bu doğru $AD$ doğrusudur. $O = D$ ise $G$ noktası $D$ ile $H'$ arasındadır ve $GH' = 2\,GD = GA$ olur. $A$ noktası da $G$ noktasından $GD$ ışınının zıt ışını üzerinde $GA$ uzaklığındadır, bu yüzden $H' = A$ olur. İki durumda da $H'$ noktası $A$ köşesinden inen yükseklik üzerindedir.

$B$ ve $C$ köşelerinden çıkan kenarortaylarla aynı akıl yürütme, $H'$ noktasının $B$ ve $C$ köşelerinden inen yükseklikler üzerinde de olduğunu gösterir. Böylece $H'$ noktası üç yüksekliğin hepsi üzerindedir ve @thm:ctr-orthocentre gereği $H' = H$ olur. Demek ki $O$, $G$, $H$ tek bir doğru üzerindedir, $G$ noktası $O$ ile $H$ arasındadır ve $GH = 2\,OG$ olur.
:::

::: definition def:ctr-euler-line (Euler doğrusu)
Eşkenar olmayan bir üçgenin çevrel çemberinin merkezinden, ağırlık merkezinden ve diklik merkezinden geçen doğruya üçgenin **Euler doğrusu** denir.
:::

::: example ex:ctr-euler-right (Bir dik üçgenin Euler doğrusu)
$ABC$ üçgeninin dik açısı $C$ köşesinde olsun. O zaman $H = C$ olur (@sec:ctr-orthocentre) ve $O$ noktası $AB$ kenarının orta noktası $M$ olur (@prop:ctr-right-triangle). Euler doğrusu $CM$ kenarortayıdır ve $G$, $CM$ üzerinde $CG = 2\,GM$ olan noktadır. Köşeleri $C = (0, 0)$, $B = (6, 0)$ ve $A = (0, 9)$ olan üçgen için $H = (0, 0)$, $O = (3, 4.5)$ ve $G = (2, 3)$ bulunur. $H$ noktasından $G$ noktasına koordinatlar 2 ve 3 artar, $G$ noktasından $O$ noktasına ise 1 ve 1.5 artar, yani aynı yönde yarısı kadar. Böylece $G$ noktası $HO$ doğru parçası üzerindedir ve $GH = 2\,OG$ olur.
:::

İç teğet çemberin merkezi genellikle Euler doğrusu üzerinde değildir. $AB = AC$ ise bu doğru üzerindedir (@exr:ctr-incentre-euler). Üç kenar da farklıysa doğru üzerinde değildir. Bunu ispatlamıyoruz.

## Dokuz nokta çemberi

Euler doğrusu bir merkez daha taşır. Üç kenarın orta noktaları $D$, $E$, $F$'yi, üç yüksekliğin ayaklarını ve $AH$, $BH$, $CH$ doğru parçalarının orta noktalarını işaretleyin. Bunlar dokuz noktadır ve tek bir çember üzerinde durur (@fig:ctr-nine-point).

::: figure fig:ctr-nine-point {fig=s16-ctr-nine-point width=0.64}
Kenarların orta noktaları, yüksekliklerin ayakları ve $AH$, $BH$, $CH$ doğru parçalarının orta noktaları tek bir çember üzerindedir. Çemberin merkezi $N$, $OH$ doğru parçasının orta noktasıdır.
:::

::: remark rem:ctr-nine-point (Dokuz nokta çemberi)
Her üçgende yukarıdaki dokuz nokta tek bir çember üzerindedir. Bu çembere **dokuz nokta çemberi** denir. Merkezi $N$, Euler doğrusu üzerindeki $OH$ doğru parçasının orta noktasıdır ve yarıçapı $\tfrac{1}{2} R$, yani çevrel çemberin yarıçapının yarısıdır. @exr:ctr-nine-point sizi orta taban teoremiyle bir ispata götürür. 1822'de Karl Feuerbach bir sonuç daha ispatladı: dokuz nokta çemberi iç teğet çembere teğettir [@oconnor2010fe].
:::

::: check chk:ctr-euler-line
1. Bir üçgenin Euler doğrusu üzerinde $OG = 3$ cm'dir. $GH$ ve $OH$ uzunluklarını bulun.
2. @thm:ctr-euler-line ispatında benzer üçgenler için hangi kuralı kullanıyoruz ve hangi kenar çifti 2 oranındadır?
3. İspat, $O$ noktasının $AD$ doğrusu üzerinde olduğu durumu neden ayrı ele alıyor?
4. Eşkenar bir üçgende $O$, $G$ ve $H$ nerededir?
:::
