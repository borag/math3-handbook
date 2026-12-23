---
title: "At nalı lemması"
source: content/A10-homological-algebra/03-resolutions/04-resl-horseshoe.md
source_hash: "b3f3b967"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uçlardan ortaya

$0 \to \mathbb{Z}/2 \xrightarrow{2} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ tam dizisini alın ve iki ucun da çözülümü olarak $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$'yi alın. İkisinden ortadakinin bir çözülümünü kurabilir miyiz? İki kompleksin toplamı yanlıştır: o, $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'nin çözülümüdür. Matrise, sağ taraftan sol tarafa giden bir eleman daha gerekir.

::: theorem thm:resl-horseshoe (At nalı lemması) {lean="none: the proof is long and is left to a later pass"}
$0 \to A' \xrightarrow{i} A \xrightarrow{p} A'' \to 0$ bir Abel kategorisinde tam olsun.

1. $\varepsilon'\colon P' \to A'$ ve $\varepsilon''\colon P'' \to A''$ projektif çözülümler olsun. O zaman $A$'nın, bazı $\theta_n\colon P''_n \to P'_{n-1}$ ve $\lambda\colon P''_0 \to A$ morfizmaları için $P_n = P'_n \oplus P''_n$ ve
$$ d(a, c) = (d'a + \theta c,\ d''c), \qquad \varepsilon(a, c) = i\varepsilon'a + \lambda c $$ {#eq:resl-horseshoe}
olan bir $\varepsilon\colon P \to A$ projektif çözülümü vardır. İçermeler ve izdüşümler, verilen dizinin üzerinde, komplekslerin bir $0 \to P' \to P \to P'' \to 0$ tam dizisini oluşturur.
2. $\eta'\colon A' \to I'$ ve $\eta''\colon A'' \to I''$ injektif çözülümler olsun. O zaman $A$'nın, $I^n = I'^n \oplus I''^n$ olan öyle bir $\eta\colon A \to I$ injektif çözülümü vardır ki içermeler ve izdüşümler, verilen dizinin üzerinde, komplekslerin bir $0 \to I' \to I \to I'' \to 0$ tam dizisini oluşturur.
:::

Bu, **at nalı lemması**dır (horseshoe lemma). Ad, @fig:resl-horseshoe içindeki verilenlerden gelir: iki sütun ve alt satır; üst taraf açıktır. Bir toplamdan çıkan morfizmaları, modüllerdeki gibi, $a$ ve $c$ harfleriyle yazarız.

::: figure fig:resl-horseshoe {fig=a10-resl-horseshoe width=0.95}
At nalı. Siyah kısım verilmiştir: alttaki tam satır ve uçlarının çözülümleri. Renkli orta sütun aşağıdan yukarıya kurulur. Kesik çizgili oklar, sağ sütundan sola giden $\lambda$ ve $\theta_n$'lerdir.
:::

::: proof
Madde 2, $\mathcal{A}^{\mathrm{op}}$'ta madde 1'dir. Madde 1 için: @eq:resl-horseshoe ancak ve ancak şunlar geçerli ise $\varepsilon d = 0$ ve $d^2 = 0$ verir:
$$ i\varepsilon'\theta_1 + \lambda d''_1 = 0, \qquad d'_{n-1}\theta_n + \theta_{n-1}d''_n = 0 \quad (n \geq 2) . $$ {#eq:resl-theta}

*$\lambda$ ve $\theta_1$ okları.* $p$ epi olduğundan $p\lambda = \varepsilon''$ olan bir $\lambda\colon P''_0 \to A$ vardır. O zaman $p\lambda d''_1 = \varepsilon''d''_1 = 0$'dır, dolayısıyla tek bir $\mu\colon P''_1 \to A'$ morfizması için $\lambda d''_1 = i\mu$ olur. $\varepsilon'$ epi olduğundan $\varepsilon'\theta_1 = -\mu$ olan bir $\theta_1$ vardır.

*$\theta_2$ oku.* $i\mu d''_2 = \lambda d''_1d''_2 = 0$'dır ve $i$ monodur, dolayısıyla $\mu d''_2 = 0$ olur. Buradan $\varepsilon'(-\theta_1d''_2) = 0$ çıkar ve @lem:resl-lift, $d'_1\theta_2 = -\theta_1d''_2$ olan bir $\theta_2$ verir.

*$n \geq 3$ için $\theta_n$ okları.* $d'_{n-2}(-\theta_{n-1}d''_n) = \theta_{n-2}d''_{n-1}d''_n = 0$'dır. Demek ki @lem:resl-lift, $d'_{n-1}\theta_n = -\theta_{n-1}d''_n$ olan bir $\theta_n$ verir.

*Orta sütun bir çözülümdür.* $0 \to P' \to P \to P'' \to 0$ dizisi komplekslerin bir tam dizisidir. Uzun tam kohomoloji dizisinde (@thm:lexh-long-exact) $H^i(P')$ ve $H^i(P'')$ terimleri $i \neq 0$ için $0$'dır. Demek ki $i \neq 0$ için $H^i(P) = 0$'dır ve $0 \to H^0(P') \to H^0(P) \to H^0(P'') \to 0$ tamdır. $\varepsilon(a, 0) = i\varepsilon'a$ ve $p\varepsilon(a, c) = \varepsilon''c$ olduğundan, $\varepsilon'$, $\varepsilon$ ve $\varepsilon''$'nün indüklediği morfizmalar bu diziyi verilen diziye gönderir. Dıştaki ikisi izomorfizmadır, dolayısıyla beş lemması gereğince (@thm:chcx-five) ortadaki bir izomorfizmadır.
:::

$0 \to P' \to P \to P'' \to 0$ dizisi her derecede parçalanır. Demek ki her $F$ toplamsal funktörü, $F$ iki yandan tam olmadığında da, komplekslerin bir $0 \to F(P') \to F(P) \to F(P'') \to 0$ tam dizisini verir. Onun uzun tam dizisi Bölüm 4'ün ana aracıdır. @eq:resl-theta gereğince $\theta$, $P''[-1]$'den $P'$'ye komplekslerin bir morfizmasıdır ve $P$, toplam terimleri öteki sırada olmak üzere, onun konisidir (@def:lexh-cone).

::: example ex:resl-horseshoe-z4 (Açılış dizisinin ortası)
Burada $P'$ ve $P''$'nün ikisi de $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$'dir ve $i(1) = 2$'dir. $\lambda\colon \mathbb{Z} \to \mathbb{Z}/4$ oku $\varepsilon''(1) = 1$'i kaldırmalıdır ve $\lambda(1) = 1$ alırız. O zaman $\lambda d''(1) = 2 = i(1)$'dir, dolayısıyla $\mathbb{Z}/2$'de $\mu(1) = 1$ olur. $\varepsilon'\theta_1 = -\mu$ olan bir $\theta_1$ tam sayısı gerekir, dolayısıyla herhangi bir tek sayı olabilir ve $-1$ alırız. Sonuç şudur:
$$ 0 \to \mathbb{Z}^2 \xrightarrow{\ \left(\begin{smallmatrix} 2 & -1 \\ 0 & 2 \end{smallmatrix}\right)\ } \mathbb{Z}^2 \xrightarrow{\ (2 \ \ 1)\ } \mathbb{Z}/4 \to 0 . $$
Kontrol: bileşke $(a, c)$'yi $2(2a - c) + 2c = 4a = 0$'a gönderir. Matrisin determinantı $4$'tür, dolayısıyla koçekirdeğin dört elemanı vardır. İkinci sütun $e_1 = 2e_2$ verir, dolayısıyla koçekirdek, üreteci $e_2$ olan devirli bir gruptur.

$\theta_1 = 0$ ya da herhangi bir çift sayı ile koçekirdek $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'dir. Bölüm 5 bunu genişlemelerin bir sınıflandırmasına dönüştürür.
:::

::: check chk:resl-horseshoe
1. $0$ derecesinde $P' = \mathbb{Z}$ ile, $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ için at nalını yazın.
2. $A = A' \oplus A''$ olsun. Hangi $\lambda$ ve $\theta$'yı alabilirsiniz?
3. Orta sütunun rankları $2, 2$'dir, ama $\mathbb{Z}/4$'ün rankları $1, 1$ olan bir çözülümü vardır. @sec:resl-comparison kısmının hangi önermesi ikisini karşılaştırır?
:::
