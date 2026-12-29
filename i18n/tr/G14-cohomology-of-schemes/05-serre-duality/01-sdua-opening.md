---
title: "H⁰'ın karşısında ne durur?"
source: content/G14-cohomology-of-schemes/05-serre-duality/01-sdua-opening.md
source_hash: "2dc12539"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki sayı satırı

$k$ bir cisim ve $C \subset \mathbb{P}^2_k$, derecesi $4$ olan bir $f$ formunun sıfır şeması olsun. $S_m$, üç değişkenli ve $m$. dereceden formların uzayı olsun; $m < 0$ için $S_m = 0$'dır. $0 \to \mathcal{O}(m - 4) \to \mathcal{O}(m) \to \mathcal{O}_C(m) \to 0$ dizisi ve @thm:cpsp-cohomology şunu verir:
$$ h^0(\mathcal{O}_C(m)) = \dim S_m - \dim S_{m-4} , \qquad h^1(\mathcal{O}_C(m)) = h^2(\mathcal{O}(m - 4)) - h^2(\mathcal{O}(m)) . $$
Ayrıca $h^2(\mathcal{O}(m)) = \dim S_{-m-3}$'tür. Demek ki bir tablo doldurabiliriz.

| $m$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $h^0(\mathcal{O}_C(m))$ | $0$ | $0$ | $0$ | $1$ | $3$ | $6$ | $10$ | $14$ |
| $h^1(\mathcal{O}_C(m))$ | $14$ | $10$ | $6$ | $3$ | $1$ | $0$ | $0$ | $0$ |

Formüller simetriyi bir satırda ispatlar. $h^2(\mathcal{O}(m - 4)) = \dim S_{1-m}$ ve $h^2(\mathcal{O}(m)) = \dim S_{-m-3}$'tür, dolayısıyla
$$ h^1(\mathcal{O}_C(m)) = \dim S_{1-m} - \dim S_{(1-m)-4} = h^0(\mathcal{O}_C(1 - m)) . $$ {#eq:sdua-quartic}

$C$ pürüzsüz ise @cor:smo-hypersurface gereğince $\omega_C \cong \mathcal{O}_C(1)$'dir ve sağ taraf $h^0(\omega_C \otimes \mathcal{O}_C(-m))$'dir. Ama ispat, $C$'nin pürüzsüz olduğunu kullanmadı. $f = x_0^4$ için de işler. Demek ki her düzlem eğrisi üzerinde bir demet $\omega_C$'nin rolünü oynar ve burada bu demet $\mathcal{O}_C(1)$'dir.

## Bir noktada kesişen iki düzlem

Her projektif şemanın böyle bir demeti var mıdır? $\mathbb{P}^4_k$'de $Y_1$, $x_0 = x_1 = 0$ düzlemi, $Y_2$ ise $x_2 = x_3 = 0$ düzlemi olsun. Bunlar yalnızca $P = (0 : 0 : 0 : 0 : 1)$ noktasında kesişir (@fig:sdua-planes, sol). $X = Y_1 \cup Y_2$ olsun; ideali $(x_0, x_1) \cap (x_2, x_3) = (x_0x_2, x_0x_3, x_1x_2, x_1x_3)$'tür. $P$'nin yakınında $x_4$'e böleriz ve bir $A$ halkasının iki $I$, $J$ ideali için $0 \to A/(I \cap J) \to A/I \oplus A/J \to A/(I + J) \to 0$ dizisi tamdır. İkinci dönüşümü $(a, b)$'yi $a - b$'ye gönderir. Burada $I + J$, $P$'nin maksimal idealidir. Demek ki $X$ üzerinde şu tam dizi vardır:
$$ 0 \to \mathcal{O}_X \to \mathcal{O}_{Y_1} \oplus \mathcal{O}_{Y_2} \to k(P) \to 0 , $$ {#eq:sdua-planes}
burada $k(P)$, biricik sıfırdan farklı sapı $P$'deki $k$ olan demettir. $\mathcal{O}(-q)$ ile burgu $k(P)$'yi değiştirmez.

::: figure fig:sdua-planes {fig=g14-sdua-planes width=0.95}
Solda: $\mathbb{P}^4$'te bir ortak noktası olan iki düzlem. Sağda: $\mathbb{P}^3$'te bir ortak doğrusu olan iki düzlem. Bütün derecelerde dualite soldaki şema için geçerli değildir, sağdaki için geçerlidir.
:::

$q \geq 1$ olsun. Düzlemler için $h^0(\mathcal{O}_{Y_i}(-q)) = h^1(\mathcal{O}_{Y_i}(-q)) = 0$'dır. Demek ki @eq:sdua-planes dizisinin uzun tam dizisi şunu verir:
$$ h^1(\mathcal{O}_X(-q)) = 1 , \qquad h^2(\mathcal{O}_X(-q)) = 2\binom{q - 1}{2} \qquad \text{şu sayıların hepsi için: } q \geq 1 . $$ {#eq:sdua-planes-numbers}
Birinci sayı $q$'ya bağlı değildir. Bu, dualite için kötüdür. $X$ üzerindeki bir $\omega$ koherent demetinin, $2 - 1 = 1$'in isteyeceği gibi, her $q$ için $h^1(\mathcal{O}_X(-q)) = h^1(\omega(q))$'yu sağladığını varsayalım. @thm:sfin-serre gereğince sağ taraf bütün büyük $q$'lar için $0$'dır. Sol taraf $1$'dir. Demek ki böyle bir $\omega$ yoktur.

En üst derece için umut vardır. $h^2(\mathcal{O}_X(-q))$ sayısı, iki düzlemin $h^0(\mathcal{O}_{Y_i}(q - 3))$ sayılarının toplamıdır ve $\omega_{Y_i} = \mathcal{O}_{Y_i}(-3)$'tür. Demek ki $2$ ve $0$ derecelerinde $\mathcal{O}_X$'in karşısında $\omega_{Y_1} \oplus \omega_{Y_2}$ demeti durur.

## Soru

*Hangi projektif şemalarda, hangi derecelerde ve hangi demetle bir dualite vardır?*

Cevabın üç parçası vardır. Kısım 5.4'te, $k$ üzerindeki her projektif $X$ şemasının, en üst derece ile $0$ derecesi arasında dualite veren bir $\omega^\circ_X$ demeti olduğunu ispatlarız. Kısım 5.6'da, dualitenin bütün derecelerde ancak ve ancak $X$ Cohen-Macaulay ise ve bütün bileşenlerinin boyutu aynı ise geçerli olduğunu ispatlarız. Yukarıdaki $P$ noktası bu koşulu bozar ve Kısım 5.5 bunun nedenini gösterir. Kısım 5.7, $\omega^\circ_X$'i hesaplar.

::: check chk:sdua-opening

1. Bir düzlem kübiği ve $-2 \leq m \leq 2$ için tabloyu yazın. $m$'nin karşısında hangi $m'$ durur?
2. $X \subset \mathbb{P}^3$, farklı iki düzlemin birleşimi olsun. Bütün $q \geq 1$'ler için $h^1(\mathcal{O}_X(-q))$'yu bulun.
3. $X$, bir doğru ile bir noktanın ayrık birleşimi olsun. $q \geq 1$ için $h^0(\mathcal{O}_X(-q))$'yu bulun. $X$ üzerindeki bir $\omega$ koherent demeti her $q$ için $h^0(\mathcal{O}_X(-q)) = h^1(\omega(q))$'yu sağlayabilir mi?
:::
