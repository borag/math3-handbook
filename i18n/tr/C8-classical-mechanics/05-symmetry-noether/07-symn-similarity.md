---
title: "Benzerlik ve virial teoremi"
source: content/C8-classical-mechanics/05-symmetry-noether/07-symn-similarity.md
source_hash: "6341753b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Güneş'e uzaklığı dört katı olan bir gezegenin yörüngesini tamamlaması sekiz katı süre alır. Bunu görmek için, bütün uzunluklar bir çarpanla büyüdüğünde potansiyel enerjinin nasıl davrandığını bilmek yeter [@landau1976, §10; @arnold1989, §11].

## Benzer hareketler

Bütün $c > 0$ için $cQ = Q$ olan bir $Q \subseteq (\mathbb{R}^3)^N$ açık kümesi üzerindeki bir $U$ fonksiyonu şunu sağlıyorsa $k$'inci dereceden homojendir:
$$ U(c\mathbf{x}) = c^kU(\mathbf{x}) , \qquad c > 0 , \ \mathbf{x} \in Q . $$ {#eq:symn-homogeneous}
Kütle çekimi için $k = -1$, yaylar için $k = 2$ ve $U = mgz$ ağırlığı için $k = 1$'dir.

::: proposition prop:symn-similarity (Benzer hareketler)
$U$, $Q$ üzerinde pürüzsüz ve $k$'inci dereceden homojen olsun. $\mathbf{x}(t)$, $t \in (a, b)$, $m_i\mathbf{x}_i'' = -\partial U/\partial\mathbf{x}_i$'nin bir çözümü olsun. $c > 0$ için $\lambda = c^{1 - k/2}$ olsun. O zaman
$$ \mathbf{y}(t) = c\,\mathbf{x}(t/\lambda) , \qquad t \in (\lambda a, \lambda b) , $$ {#eq:symn-similar}
de bir çözümdür. Hız vektörleri eskilerin $c^{k/2}$ katı, enerjisi eskisinin $c^k$ katı ve açısal momentumu eskisinin $c^{1 + k/2}$ katıdır.
:::

::: proof
@eq:symn-homogeneous eşitliğinin $\mathbf{x}_i$'ye göre türevini alın. Bu $c\,\partial_iU(c\mathbf{x}) = c^k\,\partial_iU(\mathbf{x})$ verir, dolayısıyla $\partial_iU(\mathbf{y}(t)) = c^{k-1}\,\partial_iU(\mathbf{x}(t/\lambda))$'dır. Öte yandan $\mathbf{y}_i'' = c\lambda^{-2}\mathbf{x}_i''(t/\lambda)$ ve $c\lambda^{-2} = c^{k-1}$'dir. Demek ki $m_i\mathbf{y}_i'' = -\partial_iU(\mathbf{y})$'dir. Hız vektörünün çarpanı $c/\lambda = c^{k/2}$'dir. Öbür çarpanlar bundan çıkar.
:::

::: lean prop:symn-similarity
:::

Buna **mekanik benzerlik** (mechanical similarity) denir. Bir hareket $T$ periyoduyla periyodikse benzer olanın periyodu $c^{1 - k/2}T$'dir.

| $k$ | Örnek | Zaman çarpanı $c^{1 - k/2}$ |
| --- | --- | --- |
| $-1$ | kütle çekimi | $c^{3/2}$ |
| $1$ | serbest düşme | $c^{1/2}$ |
| $2$ | yaylar, küçük salınımlar | $1$ |

$k = -1$ için bu, benzer yörüngeler için Kepler'in üçüncü yasasıdır. @prop:nwtn-third-law daha fazlasını söyler, çünkü farklı biçimdeki elipsleri de karşılaştırır. $k = 2$ için periyot genliğe bağlı değildir (@exr:symn-oscillator).

::: example ex:symn-kepler-scaling (İki benzer Kepler yörüngesi)
@ex:nwtn-running-elements örneğindeki örnek yörüngeyi ve $c = 2.25$ çarpanını alın. Zaman çarpanı $2.25^{3/2} = 3.375$'tir. Yeni yörünge $r = 2.25$'te $1.2/\sqrt{2.25} = 0.8$ hızıyla başlar. Periyodu $3.375 \cdot 14.993321 = 50.60246$, enerjisi $-0.28/2.25$ ve açısal momentumu $1.5 \cdot 1.2 = 1.8$'dir. İki periyodun Runge-Kutta yöntemiyle hesaplanması, $3.375$ oranını $10^{-9}$ duyarlıkla verir. @fig:symn-similarity her iki yörüngeyi de gösterir.
:::

::: figure fig:symn-similarity {fig=c8-symn-similarity width=0.9}
Örnek Kepler yörüngesi ve $c = 2.25$ olan benzer yörünge; Güneş ortak odaktadır. Noktalar her periyodu $12$ eşit süreye böler. Aynı fazdaki noktalar, Güneş'ten çıkan tek bir ışın üzerindedir.
:::

@prop:symn-similarity önermesinin dönüşümleri hareketleri hareketlere götürür, ama $L$'nin simetrileri değildir. Yeni hareket boyunca $L$, eski değerinin $c^k$ katıdır. Etki $c^{1 + k/2}$ çarpanını alır. Demek ki $k \ne -2$ için Noether teoremi uygulanamaz ve bir ölçekleme yasası elde ederiz, integral elde etmeyiz. $k = -2$ için konumların ve zamanların dönüşümleri @eq:symn-extended içindeki $\hat{L}$'yi korur ve $\sum_i m_i\mathbf{x}_i \cdot \mathbf{x}_i' - 2Et$ sabittir.

## Virial teoremi

Zamanın bir $f$ fonksiyonu için, $\tau$ zamanına kadarki ortalamasını $\langle f\rangle_\tau = \frac1\tau\int_0^\tau f\,dt$ ile, varsa $\tau \to \infty$ iken limitini $\langle f\rangle$ ile gösterin.

::: proposition prop:symn-virial (Virial teoremi)
$U$, $Q$ üzerinde pürüzsüz ve $k$'inci dereceden homojen olsun. $\mathbf{x}(t)$ bütün $t \ge 0$ için var olan bir hareket olsun ve bütün $\lvert\mathbf{x}_i(t)\rvert$ ve $\lvert\mathbf{x}_i'(t)\rvert$ sınırlı olsun. O zaman
$$ 2\langle T\rangle_\tau - k\langle U\rangle_\tau \to 0 \qquad (\tau \to \infty) , $$ {#eq:symn-virial}
ve fark, bir $C$ sabiti için en çok $C/\tau$'dur. $k \ne -2$ ise her iki ortalamanın da limiti vardır ve
$$ 2\langle T\rangle = k\langle U\rangle , \qquad \langle T\rangle = \frac{k}{k + 2}E , \qquad \langle U\rangle = \frac{2}{k + 2}E . $$ {#eq:symn-virial-energy}
:::

::: lean prop:symn-virial
:::

Bu, **virial teoremi**dir (virial theorem). İspatı @exr:symn-virial alıştırmasıdır. İspat, türevi $2T - kU$ olan $G = \sum_i m_i\mathbf{x}_i \cdot \mathbf{x}_i'$'ye bakar. Fonksiyon sınırlı olduğunda bir türevin ortalaması küçüktür.

$k = 2$ için ortalama kinetik ve potansiyel enerjiler eşittir. Kütle çekimi ($k = -1$) için $2\langle T\rangle = -\langle U\rangle$ ve $\langle T\rangle = -E$ elde ederiz.

::: example ex:symn-virial-orbit (Örnek yörüngedeki ortalamalar)
Örnek yörüngede $E = -0.28$'dir, dolayısıyla $\langle 2T\rangle = \langle -U\rangle = 0.56$'dır. Bir tam periyot üzerinden her iki ortalama da tamdır, çünkü $G$ kendi değerine döner. Böyle iki zaman arasında $\lvert G(\tau) - G(0)\rvert/\tau$ kadar farklıdırlar. Burada $G = rr'$ başlangıçta $0$'dır ve @sec:nwtn-kepler-equation kısmının $u$ eksantrik anomalisiyle $rr' = e\sqrt{a}\sin u$ formülü gereğince $\lvert G\rvert \le e\sqrt{a} = 0.588$'dir. Yirmi periyottan sonra, $\tau > 299.8$ iken, ortalamalar arasındaki fark $0.002$'den azdır. @fig:symn-virial bunları gösterir.
:::

::: figure fig:symn-virial {fig=c8-symn-virial width=0.9}
Örnek Kepler yörüngesinde $2T$ ve $-U$'nun birikimli ortalamaları, periyot sayısına karşı. Her ikisi de $-2E = 0.56$'ya (kesikli) yakınsar ve her tam periyotta ona eşittirler.
:::

::: pitfall pit:symn-virial-bounded (Hareketin sınırlı olduğunu kontrol edin)
Bir Kepler alanındaki bir hiperbol üzerinde $T \to E > 0$ ve $U \to 0$'dır, dolayısıyla ortalamalar $E$'ye ve $0$'a yakınsar ve $2\langle T\rangle = -\langle U\rangle$ yanlıştır. Sınırlı konumlar da yetmez. Merkeze bir düşüşte hız vektörü sınırlı değildir ve hareket sonlu bir süreden sonra biter.
:::

::: check chk:symn-similarity
1. Bir parçacığın potansiyel enerjisi $U = \lvert\mathbf{x}\rvert^4$'tür. Bir yörünge $4$ çarpanıyla benzer bir yörüngeye büyüyor. Periyot nasıl değişir?
2. $U = \lvert\mathbf{x}\rvert^4$ için sınırlı bir harekette $\langle T\rangle/E$'yi bulun.
3. İki benzer Kepler yörüngesinin periyotları $1$ ve $27$'dir. Büyüklüklerinin oranını ve enerjilerinin oranını bulun.
:::
