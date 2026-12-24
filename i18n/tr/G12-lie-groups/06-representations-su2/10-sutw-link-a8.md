---
title: "Sonlu dönme grupları"
source: content/G12-lie-groups/06-representations-su2/10-sutw-link-a8.md
source_hash: "33ed62c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir $G$ dönme grubu her $V_{2l}$ üzerinde etki eder ve bu uzay $G$ altında parçalanabilir. Yöntem A8'dedir: sonlu grupların karakterleri. Kısım 6.1-6.9 bu kısmı kullanmaz.

## Bir küpün dönmeleri {#sec:sutw-link-a8-cube link=A8}

Bir küpün dönmelerinin $G$ grubunun $24$ elemanı vardır: birim eleman, $90^\circ$ açılı $6$ dönme, $120^\circ$ açılı $8$ dönme ve yüzlerden ve ayrıtlardan geçen eksenler çevresinde $180^\circ$ açılı $3 + 6 = 9$ dönme. @eq:sutw-character-so3 gereğince karakterler şunlardır:

| | $0^\circ$ | $90^\circ$ | $120^\circ$ | $180^\circ$ | $\chi^2$'nin ortalaması |
| --- | --- | --- | --- | --- | --- |
| dönme sayısı | $1$ | $6$ | $8$ | $9$ | |
| $V_2$ | $3$ | $1$ | $0$ | $-1$ | $1$ |
| $V_4$ | $5$ | $-1$ | $-1$ | $1$ | $2$ |
| $V_6$ | $7$ | $-1$ | $1$ | $-1$ | $3$ |
| $V_8$ | $9$ | $1$ | $0$ | $1$ | $4$ |

@cor:chor-multiplicity gereğince $\chi^2$'nin ortalaması katlılıkların karelerinin toplamıdır. $1$, $2$, $3$ değerleri için bu toplam parçaların sayısını gösterir ve bütün parçalar farklıdır. Demek ki $V_2$, $V_0$ gibi, indirgenemez kalır (@thm:chor-irreducibility), $V_4$'ün iki, $V_6$'nın üç parçası vardır. $V_4 = \mathcal{H}_2$'nin parçaları $x^2 - y^2$ ve $y^2 - z^2$'nin germesi ile $xy$, $yz$ ve $zx$'in germesidir, dolayısıyla $5 = 2 + 3$'tür.

$V_8$ için $4$ değeri, dört farklı parça ya da iki kez bulunan tek bir parça anlamına gelebilir. $\chi$'nin ortalaması, sabit kalan vektörlerin uzayının boyutudur. $V_8$ için bu $\frac{1}{24}(9 + 6 + 0 + 9) = 1$'dir, dolayısıyla bir parçanın katlılığı $1$'dir ve dört farklı parça vardır. $V_8 = \mathcal{H}_4$'te sabit kalan vektör şudur:
$$ x^4 + y^4 + z^4 - \tfrac35(x^2 + y^2 + z^2)^2 , $$ {#eq:sutw-cube}
bu, sabitlerden sonra küpün simetrisini koruyan ilk harmonik polinomdur (@fig:sutw-cube).

::: figure fig:sutw-cube {fig=g12-sutw-cube width=0.85}
Küre üzerinde @eq:sutw-cube harmonik polinomu. Gölgeli bölümde, küpün yüzlerinin altı yönünün çevresinde, pozitiftir. Sağ: merkeze uzaklığı $1$ artı değerin bir katı olan yüzey.
:::

Esneklik yasasının $21$ katsayısı $V_8 \oplus 2V_4 \oplus 2V_0$'dır (@exr:sutw-elastic-law). Sabit kalan vektörlerin uzayının boyutu $1 + 0 + 2 = 3$'tür. Demek ki küpün simetrisini taşıyan bir kristal üç sayı, tercih edilen bir yönü olmayan bir malzeme ise iki sayı gerektirir.

## İkosahedron {#sec:sutw-link-a8-icosahedron link=A8}

Bir ikosahedronun dönmeleri $60$ elemanlı bir grup oluşturur: birim eleman, $72^\circ$ açılı $12$, $144^\circ$ açılı $12$, $120^\circ$ açılı $20$ ve $180^\circ$ açılı $15$ dönme. $\chi_{2l}$'nin ortalaması, $V_{2l}$'de sabit kalan vektörlerin uzayının boyutunu verir. $l \ge 1$ için bu, $l = 5$'e kadar $0$'dır ve sabit kalan bir vektörü olan ilk uzaylar $V_{12}$, $V_{20}$, $V_{24}$, $V_{30}$, $V_{32}$ ve $V_{36}$'dır.

$m$'si tek sayı olan $V_m$'ler için $SU(2)$'nin alt grupları gerekir. Küpün grubunun $SU(2)$'deki ters görüntüsünün $48$ elemanı vardır. Bu grup, $V_m$ üzerinde $(-1)^m$ ile etki eden $-1$'i içerir. Demek ki tek sayı olan $m$ için $V_m$'de hiçbir $v \ne 0$ vektörünü sabit tutmaz.

::: check chk:sutw-link-a8
1. $V_4$'ü, $z$ ekseni çevresinde $90^\circ$'nin katları kadar olan $4$ dönmenin grubu altında parçalarına ayırın.
2. Küpün tablosunda $V_{10}$ satırını hesaplayın. $V_{10}$'un kaç parçası olabilir?
3. $\chi_{12}$'nin ikosahedronun grubu üzerindeki ortalamasını hesaplayın.
:::
