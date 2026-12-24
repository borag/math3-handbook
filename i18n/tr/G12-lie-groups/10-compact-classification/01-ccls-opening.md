---
title: "Tek bir Lie cebiri olan dört grup"
source: content/G12-lie-groups/10-compact-classification/01-ccls-opening.md
source_hash: "8d45435e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G_0 = SU(2) \times SU(2)$ olsun; $T_0$ maksimal simidi $(d(s), d(t))$ çiftlerinden oluşsun, burada $d(t) = \operatorname{diag}(e^{it}, e^{-it})$'dir. Merkez $\{(\pm1, \pm1)\}$'dir ve $\mathbb{Z}/2 \times \mathbb{Z}/2$'ye izomorftur. Alt grupları aşikâr alt grup, mertebesi $2$ olan üç alt grup ve merkezin tamamıdır. Lie cebiri $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$ olan bağlantılı bir grup, $\Gamma$ ayrık bir merkezî alt grup olmak üzere $G_0/\Gamma$'dır, çünkü $G_0$ basit bağlantılıdır (@thm:lcor-universal-cover-group). Demek ki $\Gamma$ bu beşinden biridir.

::: proposition prop:ccls-four-groups ($\mathfrak{su}(2) \oplus \mathfrak{su}(2)$ cebirli gruplar) {lean="none: the proof needs the universal covering group, which Mathlib does not have"}
Lie cebiri $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$'ye izomorf olan her bağlantılı Lie grubu şunlardan tam olarak birine izomorftur:
$$ SU(2) \times SU(2) , \quad SO(3) \times SU(2) , \quad SO(4) , \quad SO(3) \times SO(3) . $$
:::

::: proof
@cor:lcor-equivalence gereğince $G_0/\Gamma$ ve $G_0/\Gamma'$ grupları ancak ve ancak $G_0$'ın bir otomorfizması $\Gamma$'yı $\Gamma'$'ye götürüyorsa izomorftur. İki $\mathfrak{su}(2)$ çarpanı Lie cebirinin biricik basit idealleridir (@thm:kill-simple-ideals). Demek ki $G_0$'ın bir otomorfizması iki $SU(2)$ çarpanını korur ya da onların yerlerini değiştirir. Birinci durumda merkezin her elemanını sabit bırakır, çünkü her çarpanın, mertebesi $2$ olan yalnızca bir elemanı vardır, o da $-1$'dir. İkinci durumda $(-1, 1)$ ile $(1, -1)$'in yerlerini değiştirir ve $(-1, -1)$'i sabit bırakır. $(a, b) \mapsto (b, a)$ yer değiştirmesi ikinci türdendir. Demek ki beş alt grup içinde, bir otomorfizmanın yerlerini değiştirdiği yalnızca iki alt grup vardır: üreteçleri $(-1, 1)$ ve $(1, -1)$ olanlar.

Bu ikisiyle alınan bölüm grupları $SO(3) \times SU(2)$ ve $SU(2) \times SO(3)$'tür. Merkezin tamamıyla alınan bölüm grubu $SO(3) \times SO(3)$'tür. $(-1, -1)$ ile alınan bölüm grubu ise @thm:lcor-low-rank gereğince $SO(4)$'tür.
:::

## Kafesler olarak aynı gruplar

$i\mathfrak{t}$'nin bir noktasını, $\operatorname{diag}(x, -x)$ ve $\operatorname{diag}(y, -y)$ matris çifti için, $(x, y)$ olarak yazın. Bir $G = G_0/\Gamma$ bölüm grubu için Lie cebiri ve $i\mathfrak{t}$ uzayı aynı kalır. Ama @def:wint-cocharacter-lattice tanımındaki $X_*(T) = \{ H \in i\mathfrak{t} : \exp(2\pi iH) = e \}$ [[cocharacter-lattice]] değişir, çünkü $G$'de daha çok $\exp(2\pi iH)$ elemanı $e$ olur. $G_0$'da $\exp(2\pi iH) = (d(2\pi x), d(2\pi y))$'dir. Bu, ancak ve ancak $x, y \in \tfrac{1}{2}\mathbb{Z}$ ise $(\pm1, \pm1)$'dir. Böylece @fig:ccls-lattices içindeki resmi ve şu tabloyu elde ederiz.

| Grup | $X_*(T)$ | $\pi_1(G)$ | $Z(G)$'nin mertebesi |
|---|---|---|---|
| $SU(2) \times SU(2)$ | $\mathbb{Z}^2$ | $0$ | $4$ |
| $SO(3) \times SU(2)$ | $\tfrac{1}{2}\mathbb{Z} \times \mathbb{Z}$ | $\mathbb{Z}/2$ | $2$ |
| $SO(4)$ | $\mathbb{Z}^2 \cup \big((\tfrac{1}{2}, \tfrac{1}{2}) + \mathbb{Z}^2\big)$ | $\mathbb{Z}/2$ | $2$ |
| $SO(3) \times SO(3)$ | $\tfrac{1}{2}\mathbb{Z} \times \tfrac{1}{2}\mathbb{Z}$ | $\mathbb{Z}/2 \times \mathbb{Z}/2$ | $1$ |

::: figure fig:ccls-lattices {fig=g12-ccls-lattices width=1.0}
Cebiri $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$ olan üç grubun eş karakter kafesleri. Oklar $(\pm1, 0)$ ve $(0, \pm1)$ eş kökleridir ve üçünde de aynıdır. Dolu noktalar eş köklerin toplamlarıdır. Boş noktalar kafesin öteki noktalarıdır.
:::

$G_0$'ın eş kökleri $(\pm1, 0)$ ve $(0, \pm1)$'dir ve bunlar da değişmez: @thm:mtor-su2-root onları Lie cebirinden bulur. Bunlar $\mathbb{Z}^2$ kafesini üretir. Demek ki tablonun her satırında
$$ \pi_1(G) \cong X_*(T)/\mathbb{Z}\Phi^\vee , $$ {#eq:ccls-first-pi1}
Burada $\mathbb{Z}\Phi^\vee$, eş köklerin ürettiği kafestir. Kısım 10.3'te bu, bütün kompakt bağlantılı gruplar için bir teorem olur.

Tablo, $SO(4)$ ile $SO(3) \times SU(2)$'nin farklı olduğunun nasıl görüleceğini de gösterir. İki durumda da $X_*(T)$, $\mathbb{Z}\Phi^\vee$'den ve $\mathbb{Z}\Phi^\vee$ modülünde bir sınıftan daha oluşur. $SO(3) \times SU(2)$ için yeni sınıf bir eş kökün yarısını içerir. $SO(4)$ için içermez. Demek ki kafese, eş köklerin onun içindeki konumuyla birlikte ihtiyacımız vardır.

::: pitfall pit:ccls-same-invariants (Değişmezleri aynı olan gruplar)
İki kompakt bağlantılı grubun Lie cebirleri izomorf, merkezleri izomorf ve temel grupları izomorf olabilir, ama gruplar yine de farklı olabilir. Bir örnek $SO(4)$ ve $SO(3) \times SU(2)$ çiftidir.
:::

::: check chk:ccls-opening
1. Dört gruptan hangisi, $SU(2) \times SU(2)$'nin $(1, -1)$'in ürettiği alt grupla bölüm grubudur?
2. $SO(4)$ için $X_*(T)$'nin, eş köklerin bir toplamı olmayan bir elemanını bulun.
3. $(\tfrac{1}{2}, 0)$ noktası $SO(3) \times SU(2)$'nin kafesindedir. Bu $H$ için $\exp(2\pi iH)$, $SU(2) \times SU(2)$'nin hangi elemanıdır?
:::
