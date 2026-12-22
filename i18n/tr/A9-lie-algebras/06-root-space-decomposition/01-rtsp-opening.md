---
title: "sl_3'ün köşegeni"
source: content/A9-lie-algebras/06-root-space-decomposition/01-rtsp-opening.md
source_hash: "2e7aaadd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Resmi bütün bölümün örnek aldığı cebirle başlarız.

## Bütün köşegen matrisler için altı özvektör

$H$, $h_1 + h_2 + h_3 = 0$ olan $h = \operatorname{diag}(h_1, h_2, h_3)$ köşegen matrislerinin uzayı olsun. Boyutu $2$'dir. @eq:lalg-matrix-units eşitliğinden
$$ [h, E_{ij}] = (h_i - h_j)E_{ij}, \qquad [h, h'] = 0 \quad \text{şunların her biri için: } h, h' \in H . $$ {#eq:rtsp-diagonal}
Demek ki $E_{ij}$, aynı anda her $h \in H$ için $\operatorname{ad} h$'nin bir özvektörüdür. Özdeğer $h$ ile değişir ve bu değişim doğrusaldır. Özdeğer, $\varepsilon_i - \varepsilon_j \in H^*$ fonksiyonunun $h$'deki değeridir. $i \neq j$ için bu altı fonksiyon birbirinden farklıdır ve hiçbiri $0$ değildir. Demek ki
$$ \mathfrak{sl}_3 = H \oplus \mathbb{C}E_{12} \oplus \mathbb{C}E_{13} \oplus \mathbb{C}E_{23} \oplus \mathbb{C}E_{21} \oplus \mathbb{C}E_{31} \oplus \mathbb{C}E_{32}, $$ {#eq:rtsp-sl3}
burada $8 = 2 + 6$'dır. $H$ uzayı, bütün $H$'nin üzerinde $0$ olarak etki ettiği parçadır. @fig:rtsp-matrix-positions içindeki resim, matrisin hangi yerine hangi fonksiyonun ait olduğunu gösterir.

::: figure fig:rtsp-matrix-positions {fig=a9-rtsp-matrix-positions width=0.7}
$3 \times 3$ bir matrisin dokuz yeri. Köşegenin dışındaki bir $(i, j)$ yeri $\varepsilon_i - \varepsilon_j$ fonksiyonunu taşır. Köşegenin üstündeki üç ton, altında karşıt fonksiyonlar için yinelenir. Köşegendeki yerler $H$'ye aittir.
:::

$H$'nin bazı elemanları bu ayrışım için tek başına yetmez. $h = \operatorname{diag}(1, 0, -1)$ için hem $E_{12}$'nin hem $E_{23}$'ün özdeğeri $1$'dir, dolayısıyla $\operatorname{ad} h$'nin $1$ için özuzayı bir düzlemdir. $\operatorname{diag}(1, -1, 0)$ elemanı bu ikisini $2$ ve $-1$ özdeğerleriyle ayırır. Bütün $H$ üzerindeki fonksiyonlar altısını da birbirinden ayırır.

## Fonksiyonların parantezler hakkında bildikleri

Altı fonksiyon, $\mathfrak{sl}_3$'ün çarpımının büyük bir bölümünü şimdiden içerir. Örneğin $[E_{12}, E_{23}] = E_{13}$ ve $(\varepsilon_1 - \varepsilon_2) + (\varepsilon_2 - \varepsilon_3) = \varepsilon_1 - \varepsilon_3$'tür. Ayrıca $[E_{12}, E_{13}] = 0$'dır ve $2\varepsilon_1 - \varepsilon_2 - \varepsilon_3$ toplamı altı fonksiyondan biri değildir. $[E_{12}, E_{21}] = \operatorname{diag}(1, -1, 0)$ parantezi $H$'nin içindedir ve iki fonksiyonun toplamı $0$'dır. Her durumda parantez, toplamın adlandırdığı yere gider ya da $0$'dır.

::: example ex:rtsp-values (Bir matris için altı değer)
$h = \operatorname{diag}(2, 1, -3)$ olsun. Altı fonksiyonun $h$'deki değerleri $h_1 - h_2 = 1$, $h_2 - h_3 = 4$ ve $h_1 - h_3 = 5$ ile bunların negatifleridir. Demek ki $\operatorname{ad} h$'nin $\mathfrak{sl}_3$ üzerindeki karakteristik polinomu $t^2(t^2 - 1)(t^2 - 16)(t^2 - 25)$'tir. $t^2$ çarpanı $H$'den gelir. Öteki çarpanlar çiftler hâlinde gelir, çünkü $\varepsilon_i - \varepsilon_j$ ile birlikte negatifi de bulunur. $1 + 4 = 5$ bağıntısı yukarıdaki toplamdır.
:::

## Sorular

$\mathbb{C}$ üzerindeki her yarı basit Lie cebirinin bir $H$ alt cebiri ve @eq:rtsp-sl3 eşitliğindeki gibi bir ayrışımı var mıdır? Varsa, fonksiyonların kümesi ne olabilir? Altıgenin, genel olarak test edebileceğimiz üç özelliği vardır.

- Her fonksiyonla birlikte negatifi de bulunur ve başka hiçbir katı bulunmaz.
- Her fonksiyon, $L$'de yalnız bir doğruya aittir.
- Altıgen, altı vektörün her biri için, o vektöre ortogonal olan doğruya göre yansıma altında kendi üzerine gider.

Kısım 6.2-6.4, $H$'yi kurar; Kısım 6.5-6.8, üç özelliği bütün $L$'ler için ispatlar.

::: check chk:rtsp-opening
1. Altı fonksiyondan hangilerinin $h = \operatorname{diag}(2, -1, -1)$'deki değeri $3$'tür?
2. $[E_{13}, E_{32}]$ ve $[E_{13}, E_{21}]$'i bulun ve bunları fonksiyonların toplamlarıyla karşılaştırın.
3. $\mathfrak{sl}_n$ için $i \neq j$ olan kaç $\varepsilon_i - \varepsilon_j$ fonksiyonu vardır? Bunların sayısı ile $H$'nin boyutunun toplamının $n^2 - 1$ olduğunu kontrol edin.
:::
