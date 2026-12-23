---
title: "Künneth spektral dizisi"
source: content/A10-homological-algebra/09-double-filtered/06-dbcx-kunneth.md
source_hash: "b2e044b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir tensör çarpımından sonra homoloji

$C$ düz sağ $R$-modüllerinden bir kompleks ve $N$ bir sol $R$-modülü olsun. $H_n(C)$ grupları $H_n(C \otimes_R N)$'yi belirlemez, ama bir ikinci sayfayı belirler.

::: theorem thm:dbcx-kunneth (Künneth spektral dizisi) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
$C$, her $q < q_0$ için $C_q = 0$ olan, düz sağ $R$-modüllerinden bir kompleks olsun ve $N$ bir sol $R$-modülü olsun. Şu spektral dizi vardır:
$$ E^2_{p,q} = \operatorname{Tor}_p^R(H_q(C), N) \Rightarrow H_{p+q}(C \otimes_R N) , $$ {#eq:dbcx-kunneth}
buna **Künneth spektral dizisi** (Künneth spectral sequence) denir.
:::

::: proof
$Q \to N$ bir projektif çözülüm olsun ve $D_{p,q} = C_q \otimes_R Q_p$ olsun; yatay yönde $d_Q$, düşey yönde $d_C$ vardır. $p < 0$ için ve $q < q_0$ için $(p, q)$ konumu $0$'dır, dolayısıyla bütün köşegenler sonludur. $- \otimes_R Q_p$ funktörü iki yandan tamdır, dolayısıyla $p$ sütununun homolojisi $H_q(C) \otimes_R Q_p$'dir. Bu, birinci dizide $E^2_{p,q} = \operatorname{Tor}_p^R(H_q(C), N)$ verir.

$q$ satırı $C_q \otimes_R Q$'dur. $C_q$ düz olduğundan homolojisi $p = 0$'da $C_q \otimes_R N$, başka yerlerde $0$'dır. Demek ki ikinci dizinin tek bir satırı vardır ve limit $H_n(C \otimes_R N)$'dir.
:::

Bütün $H_q(C)$'ler düzse yalnızca $p = 0$ sütunu kalır ve $H_n(C \otimes_R N) \cong H_n(C) \otimes_R N$'dir.

*İki sütun.* $N$'nin uzunluğu $1$ olan bir projektif çözülümü olsun. Bir $R$ esas ideal bölgesi için bu, bütün $N$'lerde böyledir. O zaman $p \geq 2$ için $Q_p = 0$'dır. $C$'nin sınırı olmasa da bütün köşegenler sonludur. Sayfanın $p = 0$ ve $p = 1$ sütunları vardır ve $d^2$ iki sütun sola gider, dolayısıyla $E^2 = E^\infty$'dur. @prop:spsq-two-columns önermesindeki gibi şu tam diziler vardır:
$$ 0 \to H_n(C) \otimes_R N \to H_n(C \otimes_R N) \to \operatorname{Tor}_1^R(H_{n-1}(C), N) \to 0 . $$ {#eq:dbcx-two-columns}
Bu, $0$ derecesindeki bir $D = N$ kompleksi için @thm:exto-kunneth teoremidir ve @fig:dbcx-kunneth onu gösterir.

::: figure fig:dbcx-kunneth {fig=a10-dbcx-kunneth width=0.8}
Bir esas ideal bölgesi üzerinde Künneth spektral dizisi. İki sütun vardır, dolayısıyla bir diferansiyele yer yoktur. Her köşegenin iki konumu vardır ve bunlar $H_n(C \otimes_R N)$'nin tam dizisinin iki ucudur.
:::

::: example ex:dbcx-kunneth-z4 (Sonsuz sayıda konum ve küçük bir limit)
$R = \mathbb{Z}/4$ olsun, $C$, $1$ ve $0$ derecelerinde $R \xrightarrow{2} R$ ve $N = \mathbb{Z}/2$ olsun. O zaman $H_0(C) = R/2R$ ve $H_1(C) = 2R$, $\mathbb{Z}/2$'ye izomorftur. @ex:exto-tor-z4 gereğince sayfada $q = 0, 1$ ve her $p \geq 0$ için $E^2_{p,q} = \mathbb{Z}/2$'dir.

$C \otimes_R N$ kompleksi $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$'dir. Demek ki $H_0$ ve $H_1$'in mertebesi $2$'dir ve öteki bütün $H_n$'ler $0$'dır. Olanaklı diferansiyeller yalnızca $d^2\colon E^2_{p,0} \to E^2_{p-2,1}$'dir. $(p, 1)$ konumunun toplam derecesi $p + 1$'dir. $p \geq 1$ için orada hiçbir şey kalamaz, dolayısıyla $p \geq 3$ için $d^2$ bir izomorfizmadır. $1$ toplam derecesinde $(1, 0)$ ve $(0, 1)$ konumları vardır ve hiçbir diferansiyel değmediğinden birincisi kalır. Demek ki $(0, 1)$ gider ve $d^2$, $p = 2$ için de bir izomorfizmadır.
:::

$C$ üzerindeki sınır gereklidir. Her derecede $\mathbb{Z}/4$ ve $d = 2$ olan @eq:chcx-periodic kompleksi, serbest modüllerden asiklik bir komplekstir. Demek ki bütün $E^2_{p,q}$'lar $0$'dır. Ama $\mathbb{Z}/2$ ile tensör çarpımından sonra diferansiyeller $0$'dır ve homoloji her derecede $\mathbb{Z}/2$'dir.

::: check chk:dbcx-kunneth
1. $C$, bir $M$ sağ modülünün projektif bir çözülümü olsun. @eq:dbcx-kunneth ne söyler?
2. @ex:dbcx-kunneth-z4 örneğinde $N$'nin yerine $\mathbb{Z}/4$ koyun. Sayfa nedir?
3. $q < q_0$ için $0$ olan, düz modüllerden asiklik bir kompleks $- \otimes_R N$'den sonra neden asiklik kalır?
:::
