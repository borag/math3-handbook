---
title: "Modüllerin resimleri"
source: content/A9-lie-algebras/11-highest-weight-modules/01-hwm-opening.md
source_hash: "22532c4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{g} = \mathfrak{sl}_3$ olsun. Bir ağırlık $H$ üzerinde bir doğrusal fonksiyondur ve $\dim H = 2$'dir. Demek ki bir modülün ağırlıklarını bir düzlemin noktaları olarak çizebiliriz. $\varepsilon_1, \varepsilon_2, \varepsilon_3$ fonksiyonlarının toplamı $H$ üzerinde $0$'dır. Bu üç fonksiyonu, @ex:rtsp-hexagon örneğindeki gibi, eşit uzunlukta ve aralarında $120$ derecelik açılarla çizeriz.

## İki üçgen

$h = \operatorname{diag}(h_1, h_2, h_3)$ için $he_i = h_ie_i$ olduğundan, $\mathbb{C}^3$ üzerinde $e_i$ vektörünün ağırlığı $\varepsilon_i$'dir. Ağırlıklar, @fig:hwm-opening içinde solda görülen bir üçgenin köşeleridir.

Dual modülün etkisi $(xf)(v) = -f(xv)$'dir (@prop:lalg-new-modules). $e_1^*, e_2^*, e_3^*$ dual taban olsun. O zaman $he_i^* = -h_ie_i^*$'dır ve ağırlıklar $-\varepsilon_1, -\varepsilon_2, -\varepsilon_3$'tür. Bunlar ters yönlü üçgenin köşeleridir. İzomorf modüllerin ağırlıkları aynıdır, dolayısıyla iki modül izomorf değildir.

Bir kök vektörü noktaları kaydırır. $v$'nin ağırlığı $\mu$ ise $E_{ij}v$ ya $0$'dır ya da ağırlığı $\mu + \varepsilon_i - \varepsilon_j$'dir. Demek ki noktalar arasındaki adımlar köklerdir.

## Merkezi olan bir altıgen

Adjoint modülün ağırlıkları arasında altı kök vardır; bunların katlılığı $1$'dir. Yedinci ağırlık $0$'dır ve onun ağırlık uzayı, boyutu $2$ olan $H$'dir (@fig:hwm-adjoint-sl3).

::: figure fig:hwm-adjoint-sl3 {fig=a9-hwm-adjoint-sl3 width=0.8}
$\mathfrak{sl}_3$'ün adjoint modülünün ağırlıkları. Altıgenin her köşesinin katlılığı $1$, merkezin katlılığı $2$'dir. Oklar $\alpha_1$ ve $\alpha_2$ basit köklerini, önce $\alpha_1 + \alpha_2$ en yüksek ağırlığından başlayarak, çıkarır.
:::

## Bir üçgen üzerinde altı nokta

$S^2\mathbb{C}^3$ [[symmetric-power|simetrik karesinin]] tabanı, $i \leq j$ olan altı $e_ie_j$ çarpımıdır (@thm:wedge-symmetric-basis). Bir $x$ elemanı $x(vw) = (xv)w + v(xw)$ ile etki eder. Demek ki $e_ie_j$'nin ağırlığı $\varepsilon_i + \varepsilon_j$'dir. Bunlar üç $2\varepsilon_i$ noktası ve şu üç noktadır:
$$ \varepsilon_1 + \varepsilon_2 = -\varepsilon_3, \qquad \varepsilon_1 + \varepsilon_3 = -\varepsilon_2, \qquad \varepsilon_2 + \varepsilon_3 = -\varepsilon_1 . $$
İlk üçü, $\mathbb{C}^3$'ün üçgeninin iki katı büyüklükte bir üçgenin köşeleridir. Ötekiler bu üçgenin kenarlarının orta noktalarıdır (@fig:hwm-sym2). Altı katlılığın hepsi $1$'dir.

::: figure fig:hwm-sym2 {fig=a9-hwm-sym2 width=0.7}
$S^2\mathbb{C}^3$'ün altı ağırlığı, her biri kendi taban vektörüyle birlikte. Bunlar bir üçgenin köşeleri ve kenarlarının orta noktalarıdır. Üç orta nokta, aynı zamanda $\mathbb{C}^3$'ün dualinin ağırlıklarıdır.
:::

## Her resimde tek bir köşe

Her resimde $E_{12}$, $E_{23}$ ve $E_{13}$'ün sıfırladığı bir ağırlık vektörü arayın.

| modül | boyut | vektör | ağırlık |
|---|---|---|---|
| $\mathbb{C}^3$ | $3$ | $e_1$ | $\varepsilon_1$ |
| $(\mathbb{C}^3)^*$ | $3$ | $e_3^*$ | $-\varepsilon_3$ |
| adjoint | $8$ | $E_{13}$ | $\varepsilon_1 - \varepsilon_3$ |
| $S^2\mathbb{C}^3$ | $6$ | $e_1^2$ | $2\varepsilon_1$ |

İkinci satır için $(E_{ij}e_3^*)(v) = -e_3^*(E_{ij}v)$'dir ve $E_{ij}v$'nin üçüncü koordinatı yalnızca $i = 3$ için vardır. Her modülde bu vektör, bir çarpan farkıyla biriciktir. Öteki bütün ağırlıklar, bu vektörün ağırlığından $\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = \varepsilon_2 - \varepsilon_3$'ü belli sayıda çıkararak elde edilir. $\mathbb{C}^3$ için bunlar $\varepsilon_1$, $\varepsilon_1 - \alpha_1$ ve $\varepsilon_1 - \alpha_1 - \alpha_2$'dir.

Bir direkt toplam iki resmi üst üste koyar, bu yüzden indirgenemez modülleri sorarız. Weyl teoremi (@thm:ssla-weyl) gereğince bunlar, bütün sonlu boyutlu modüllerin yapı taşlarıdır. Tablo iki soru akla getirir.

- Bir resmi ne belirler? Son sütundaki ağırlık, indirgenemez modülü bütün ağırlıkları ve katlılıklarıyla birlikte belirler mi?
- Hangi resimler ortaya çıkar? Hangi $\lambda \in H^*$'lar son sütunda yer alabilir?

$\mathfrak{sl}_2$ için cevapları Bölüm 2 verdi. Son sütundaki ağırlık $\geq 0$ olan bir $m$ tam sayısıdır, her $m$ ortaya çıkar ve $m$, $V(m)$ modülünü belirler. Sonsuz boyutlu modüllere izin verirsek her $\lambda \in H^*$ ortaya çıkar.

::: check chk:hwm-opening
1. $\mathbb{C}^3 \otimes (\mathbb{C}^3)^*$ tensör çarpımının ağırlıklarını katlılıklarıyla birlikte bulun. Bunları adjoint modülle karşılaştırın.
2. $S^3\mathbb{C}^3$'ün ağırlıklarını bulun ve çizin. $E_{12}$, $E_{23}$ ve $E_{13}$ hangi vektörü sıfırlar?
3. $S^2\mathbb{C}^3$'ün, $E_{12}$ ile $E_{23}$'ün sıfırladığı her vektörünün $e_1^2$'nin bir katı olduğunu gösterin.
:::
