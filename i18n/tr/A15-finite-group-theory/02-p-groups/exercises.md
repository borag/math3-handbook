---
title: Alıştırmalar
source: content/A15-finite-group-theory/02-p-groups/exercises.md
source_hash: "56eecd86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pgrp-frattini-cyclic {level=1}
Her $m \ge 1$ için $\Phi(\mathbb{Z}/m)$'yi ve mertebesini bulun. $m = 72$ için hesaplayın. Hangi $m$'ler için aşikârdır?
:::

::: exercise exr:pgrp-center-semidihedral {level=1}
$SD_{16}$'nın eşlenik sınıflarını bulun ve merkezi bunlardan okuyun.
:::

::: exercise exr:pgrp-quaternion-involutions {level=1}
$Q_{16}$'da her mertebeden elemanları sayın. $Q_{16}$'nın 1'den farklı her alt grubunun, mertebesi 2 olan aynı elemanı içerdiğini gösterin.
:::

::: exercise exr:pgrp-sylow-hundred {level=1}
$100!$'i bölen en büyük 2 kuvvetini bulun. $S_{100}$'ün bir Sylow 2-alt grubunu, yinelenen çelenk çarpımların bir çarpımı olarak yazın.
:::

::: exercise exr:pgrp-frattini-product {level=2}
$N \trianglelefteq G$ olsun. $\Phi(N) \le \Phi(G)$ olduğunu gösterin. Bütün sonlu $G$ ve $H$ grupları için $\Phi(G \times H) = \Phi(G) \times \Phi(H)$ sonucunu çıkarın.
:::

::: exercise exr:pgrp-frattini-derived {level=2}
Sonlu bir $G$ grubunun ancak ve ancak $G' \le \Phi(G)$ ise nilpotent olduğunu gösterin.
:::

::: exercise exr:pgrp-automorphism-order {level=2}
$|P| = p^n$ ve $d = d(P)$ olsun. $|\operatorname{Aut}(P)|$'nin $p^{d(n-d)}\,|\mathrm{GL}_d(p)|$'yi böldüğünü gösterin. $D_4$ ve $Q_8$ için iki sayıyı karşılaştırın.
:::

::: exercise exr:pgrp-abelian-index-p {level=2}
$P$, indeksi $p$ olan değişmeli bir $A$ alt grubu olan ve değişmeli olmayan bir $p$-grubu olsun. $|P| = p\,|P'|\,|Z(P)|$ olduğunu gösterin. Formülü $M_{p^n}$ ve $D_{2^{n-1}}$ için kontrol edin.
:::

::: exercise exr:pgrp-unitriangular {level=2}
$n \ge 2$ olmak üzere $U = U_n(\mathbb{F}_p)$ olsun. $k \ge 1$ için $N_k$, $U$'nun, $0 < j - i < k$ için $a_{ij} = 0$ olan $(a_{ij})$ matrislerinin kümesi olsun. $\gamma_k(U) = N_k$ olduğunu gösterin. $U$'nun sınıfının $n - 1$ olduğu sonucunu çıkarın.
:::

::: exercise exr:pgrp-omega-class-two {level=2}
$p$ tek sayı olsun ve $P$, $P' \le Z(P)$ olan bir $p$-grubu olsun. $x^p = 1$ olan $x$ elemanlarının bir alt grup oluşturduğunu gösterin. $p = 2$ için bir karşı örnek bulun.
:::

::: exercise exr:pgrp-order-p-cubed {level=2}
Mertebesi $p^3$ olan ve değişmeli olmayan her grubun ekstra özel olduğunu gösterin. Her $p$ için kaç tane vardır? $p = 2$ için olan gruplardan hangisi $2_+^{1+2}$'dir?
:::

::: exercise exr:pgrp-outer-quaternion {level=2}
$\operatorname{Aut}(Q_8)$'in mertebesinin 24 olduğunu ve iç otomorfizmalara göre bölüm grubunun $S_3$'e izomorf olduğunu gösterin.
:::

::: exercise exr:pgrp-extraspecial-characters {level=3}
$P$, mertebesi $p^{1+2n}$ olan ekstra özel bir grup olsun. $P$'nin her indirgenemez karmaşık karakterinin derecesinin 1 ya da $p^n$ olduğunu gösterin ve her dereceden karakterlerin sayısını bulun. Derecesi $p^n$ olan bir karakterin $Z(P)$'nin dışında 0 olduğunu gösterin.
:::

::: exercise exr:pgrp-abelian-maximal {level=3}
$P$, değişmeli olmayan bir $p$-grubu olsun. İndeksi $p$ olan değişmeli alt grupların sayısının $0$, $1$ ya da $p + 1$ olduğunu gösterin. Her durum için bir örnek verin.
:::

::: exercise exr:pgrp-baer {level=3 source=baer1938}
$p$ tek sayı olsun. Bir *Baer çifti* $(V, b)$, $\mathbb{F}_p$ üzerinde sonlu bir $V$ vektör uzayı ile, bütün $u, v, w$ için $b(v, v) = 0$ ve $b(b(u, v), w) = 0$ olan çift doğrusal bir $b : V \times V \to V$ dönüşümüdür. Mertebesi $p$'yi bölen bir $c$ elemanı için $c^{1/2} = c^{(p+1)/2}$ yazın; böylece $(c^{1/2})^2 = c$ olur.

1. $(V, b)$ bir Baer çifti olsun. $xy = x + y + \frac12 b(x, y)$'nin $V$ kümesi üzerinde, sınıfı en çok 2 olan ve bütün $x$'ler için $x^p = 1$ olan bir grup tanımladığını gösterin. Komütatörünün $[x, y] = b(x, y)$ olduğunu gösterin.
2. $P$, sınıfı en çok 2 olan ve bütün $x$'ler için $x^p = 1$ olan sonlu bir grup olsun. $x + y = xy\,([x, y]^{1/2})^{-1}$ ve $b(x, y) = [x, y]$'nin $P$ kümesi üzerinde bir Baer çifti tanımladığını gösterin.
3. İki kuruluşun birbirinin tersi olduğunu gösterin.
:::

::: exercise exr:pgrp-sylow-p-squared {level=3}
$S_{p^2}$'nin $P = \mathbb{Z}/p \wr \mathbb{Z}/p$ Sylow $p$-alt grubunun sınıfının $p$ olduğunu gösterin. Bunun maksimal sınıflı bir $p$-grubu olduğu sonucunu çıkarın. İpucu: Üstteki $\mathbb{Z}/p$'nin bir üretecini $\mathbb{F}_p[t]/(t^p - 1)$ halkası üzerinde $t$ ile çarpma olarak etki ettirin.
:::

::: exercise exr:pgrp-higman-numbers {level=4 source=higman1960 compute=true}
$p = 2$, her $n \le 12$ ve her $r \le n$ için, @lem:pgrp-free-frattini içindeki $W$ uzayının koboyutu $s = n - r$ olan alt uzaylarının $N$ sayısını ve $\lceil N/|\mathrm{GL}_r(2)| \rceil$ tam sayısını hesaplayın. Bu tam sayıları bütün $r$'ler için toplayın. Toplamı @sec:pgrp-opening kısmındaki, mertebesi $2^n$ olan grupların sayısıyla karşılaştırın. En büyük parçayı hangi $r$ verir? Yöntem $2^{11}$ mertebesi hakkında ne söyler?
:::

::: exercise exr:pgrp-lean-frattini {level=2 lean=true}
$G$ sonlu bir grup ve $H \ne G$ bir alt grup olsun. $H$ ile Frattini alt grubunun birlikte $G$'yi üretmediğini Lean'de ispatlayın. Mathlib'in `frattini_nongenerating` lemmasını kullanmayın. $G$'den farklı her alt grubun maksimal bir alt grubun içinde olduğunu kullanın.
:::

## Konuşalım

- *Anlatın.* $P = (\mathbb{Z}/2)^3$ için @fig:pgrp-basis içindeki yedi noktayı ve yedi doğruyu çizin. Birinden üç nokta seçmesini isteyin ve bunların grubu üretip üretmediğini nasıl bir bakışta gördüğünüzü açıklayın.
- Mertebesi 1024 olan gruplar sayılmıştır ama listelenmemiştir. Nesneleri kimse yazamıyorsa kaç nesne olduğunu bilmek ne demektir? Bu gruplara sınıflandırılmış der miydiniz?
- $p = 2$ için $q$ formunda $\beta$'dan daha çok bilgi vardır. Komütatörlerin görmediği neyi görür? Tek sayı olan $p$ için onun yerini ne alır?
- Proje: @eq:pgrp-rules kurallarından $D_8$, $SD_{16}$ ve $Q_{16}$'yı kuran bir program yazın. Program, yalnızca gizli iki elemanı çarpan bir fonksiyon verildiğinde, elinde hangisinin olduğuna karar vermelidir. Kaç çarpmaya ihtiyacı vardır?
