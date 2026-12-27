---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/04-character-tables/exercises.md
source_hash: "42ca470d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ctab-klein {level=1}
$C_2 \times C_2$'nin tablosunu @prop:ctab-direct-product ile yazın. Satır ve sütun bağıntılarını kontrol edin ve normal alt grupları çekirdeklerin kesişimleri olarak listeleyin.
:::

::: exercise exr:ctab-centralizers {level=1}
@thm:ctab-column-orthogonality ile $D_5$'in ve $A_4$'ün merkezleyenlerinin mertebelerini ve sınıf büyüklüklerini @fig:ctab-dihedral ve @fig:ctab-a4 içindeki tablolardan bulun.
:::

::: exercise exr:ctab-s3-last-row {level=1}
$S_3$ grubunun üç sınıfı ve $1$ ile $\operatorname{sgn}$ doğrusal karakterleri vardır. Tablosunun son satırını Kısım 4.2'nin yöntemiyle, bir temsil kullanmadan bulun.
:::

::: exercise exr:ctab-a4-kernels {level=1}
$A_4$'ün tablosundan her indirgenemez karakterin çekirdeğini, $A_4$'ün bütün normal alt gruplarını, komütatör alt grubunu ve merkezini bulun.
:::

::: exercise exr:ctab-column-proof {level=2}
@thm:ctab-column-orthogonality teoremini ikinci bir yolla ispatlayın. $h \in G$'nin sınıfı $C$ olsun; $\delta_C$ de $C$ üzerinde $1$, başka her yerde $0$ olan fonksiyon olsun.

1. $\langle \delta_C, \chi \rangle = |C|\,\overline{\chi(h)}/|G|$ olduğunu gösterin.
2. $\delta_C$'yi sınıf fonksiyonlarının $\operatorname{Irr}(G)$ tabanında (@thm:chor-basis) açın ve $g$'deki değerini hesaplayın.
:::

::: exercise exr:ctab-kernel-proof {level=2}
$\chi$, $\rho$'nun karakteri ve $Z(\chi) = \{g \in G : |\chi(g)| = \chi(1)\}$ olsun.

1. $Z(\chi)$'nin, $\rho(g)$'si bir skaler olan $g$'lerin kümesi olduğunu ve $\ker\chi$'yi içeren bir normal alt grup olduğunu gösterin.
2. $Z(\chi)/\ker\chi$'nin devirli olduğunu gösterin.
3. $D_4$'ün derecesi $2$ olan $\psi$ karakteri için ve $A_4$'ün derecesi $3$ olan $\psi$ karakteri için $Z(\psi)$ ve $\ker\psi$'yi bulun.
:::

::: exercise exr:ctab-direct-product-proof {level=2}
@prop:ctab-direct-product önermesini sınıfları saymadan ispatlayın. $\chi \times \psi$'lerin ortonormal olduğunu gösterin ve @cor:chor-sum-squares ile başka indirgenemez karakter olmadığını gösterin. Sonra $C_2 \times S_3$'ün ve $S_3 \times S_3$'ün indirgenemez karakterlerinin derecelerini verin.
:::

::: exercise exr:ctab-d5 {level=2}
@fig:ctab-dihedral içindeki $D_5$ tablosunu kullanın.

1. $\varphi^2 = \varphi + 1$ ile, $\psi_1$ ve $\psi_2$'nin ortonormal olduğunu kontrol edin.
2. $\psi_1^2 = \chi_1 + \chi_2 + \psi_2$ olduğunu gösterin.
3. $D_5$'in bütün normal alt gruplarını tablodan bulun.
:::

::: exercise exr:ctab-commuting-proof {level=2}
1. @prop:ctab-commuting-pairs önermesini, $G$'nin kendi üzerinde eşleme ile etkisi için Burnside lemmasıyla (@thm:act-burnside) ispatlayın.
2. $G$ değişmeli olmayan bir grup olsun. $G/Z(G)$'nin devirli olmadığını ve $k$ sınıf sayısı olmak üzere $k \le (|G| + |Z(G)|)/2$ olduğunu gösterin.
3. Buradan, $G$'nin rastgele iki elemanının birbiriyle değişmeli olma olasılığının en çok $5/8$ olduğunu ve $D_4$'ün buna ulaştığını çıkarın.
:::

::: exercise exr:ctab-s4-products {level=2}
$S_4$'te $t$, transpozisyonların sınıfı olsun.

1. $z_tz_t$'yi @thm:ctab-class-constants ile hesaplayın.
2. Sonucu, iki transpozisyonun çarpımlarını sayarak kontrol edin.
3. $(1\ 2\ 3\ 4)$ kaç yolla bir $x$ transpozisyonu ile bir $y$ $3$-devrinin $xy$ çarpımıdır? Formülü kullanın ve ikilileri listeleyin.
:::

::: exercise exr:ctab-gl2f3-compute {level=2 compute=true}
$\mathrm{GL}_2(\mathbb{F}_3)$'ü $48$ matrisi olarak ya da $\mathbb{F}_3^2$'nin sıfırdan farklı $8$ vektörünün permütasyonları olarak kurun. Sınıfları, elemanlarının mertebeleri ve sınıf büyüklükleriyle birlikte hesaplayın ve @alg:ctab-dixon ile @alg:ctab-check algoritmalarını çalıştırın. Çekirdeği $-I$'yı içeren satırları bulun ve onları $S_4$'ün tablosuyla eşleyin. Tablonun $8$ sınıfı olduğunu ve derecelerin $1, 1, 2, 2, 2, 3, 3, 4$ olduğunu kontrol edin ve $i\sqrt{2}$'nin nerede geçtiğini bulun.
:::

::: exercise exr:ctab-lean-commuting {level=2 lean=true}
Mathlib, @prop:ctab-commuting-pairs önermesini `card_comm_eq_card_conjClasses_mul_card` olarak ispatlar. Onu kullanarak aşağıdaki ifadeyi ispatlayın. Burada `Nat.card (ConjClasses G)`, sınıfların $k$ sayısıdır.

```lean
import Mathlib

example (G : Type*) [Group G] [Finite G] :
    Nat.card {p : G × G // Commute p.1 p.2} = Nat.card (ConjClasses G) * Nat.card G := by
  sorry
```
:::

::: lean exr:ctab-lean-commuting
:::

::: exercise exr:ctab-normal-proof {level=3}
$N$, $G$'nin bir normal alt grubu olsun; $\operatorname{Irr}(G \mid N)$ de $N \subseteq \ker\chi$ olan $\chi \in \operatorname{Irr}(G)$ karakterlerinin kümesi olsun.

1. $\sum_{\chi \in \operatorname{Irr}(G \mid N)}\chi(1)^2 = |G : N|$ olduğunu gösterin.
2. $\theta_N = \sum_{\chi \in \operatorname{Irr}(G \mid N)}\chi(1)\chi$'nin $N$ üzerinde $|G : N|$, $N$ dışında $0$ değerini aldığını gösterin.
3. Buradan $N = \bigcap_{\chi \in \operatorname{Irr}(G \mid N)}\ker\chi$ olduğunu yeniden çıkarın.
:::

::: exercise exr:ctab-class-constants-proof {level=3}
$C_1, \dots, C_m$, farklı olmaları gerekmeyen sınıflar ve $h_t \in C_t$ olsun; $g \in G$ olsun. $N(g)$, $x_t \in C_t$ ve $x_1x_2\cdots x_m = g$ olan $(x_1, \dots, x_m)$ sıralı $m$'lilerinin sayısı olsun.

1. Şunu gösterin:
$$ N(g) = \frac{|C_1|\cdots|C_m|}{|G|}\sum_{\chi \in \operatorname{Irr}(G)}\frac{\chi(h_1)\cdots\chi(h_m)\overline{\chi(g)}}{\chi(1)^{m-1}} . $$
2. $m = 1$ durumunun @thm:ctab-column-orthogonality olduğunu kontrol edin.
3. $A_5$'te, $x$'in mertebesi $2$, $y$'nin mertebesi $3$, $w$ $(1\ 2\ 3\ 4\ 5)$'in sınıfında ve $xyw = 1$ olan $(x, y, w)$ üçlülerini sayın.
:::

::: exercise exr:ctab-sl2f3 {level=3}
$G = \mathrm{SL}_2(\mathbb{F}_3)$ olsun.

1. $|G| = 24$ olduğunu, $-I$'nın mertebesi $2$ olan tek eleman olduğunu ve $\mathbb{F}_3^2$'nin dört doğrusu üzerindeki etki yoluyla $G/\{\pm I\} \cong A_4$ olduğunu gösterin.
2. $a = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ve $b = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ olsun. $aba^{-1}b^{-1} = -I$ olduğunu gösterin.
3. $G$'nin $7$ sınıfı olduğunu varsayın. İndirgenemez karakterlerinin derecelerinin $1, 1, 1, 2, 2, 2, 3$ olduğunu gösterin.
:::

::: exercise exr:ctab-three-classes {level=3}
$G$, tam olarak üç sınıfı olan sonlu bir grup olsun.

1. $c_2$ ve $c_3$, $\{1\}$ dışındaki iki sınıfın merkezleyenlerinin mertebeleri olsun. $1 = 1/|G| + 1/c_2 + 1/c_3$ olduğunu gösterin.
2. $c_2, c_3 \le |G|$ olan bütün çözümleri bulun.
3. Buradan $G$'nin $C_3$ ya da $S_3$ olduğunu çıkarın.
:::

::: exercise exr:ctab-burnside-method {level=4 source=burnside1911}
Burnside, tabloları $\mathbb{C}$ üzerinde sınıf matrislerinden hesapladı. $G = D_4$, sınıfları da $1$, $\{r^2\}$, $\{r, r^3\}$, $\{s, r^2s\}$ ve $\{rs, r^3s\}$ olsun.

1. $r$ ve $s$'nin sınıflarının $M_r$ ve $M_s$ sınıf matrislerini hesaplayın.
2. $M_r$'nin özdeğerlerinin $2, 2, -2, -2, 0$ olduğunu, dolayısıyla $\mathbb{C}^5$'i doğrulara ayırmadığını gösterin.
3. Özuzaylarını $M_s$ ile ayırın ve $D_4$'ün tablosunu yeniden elde edin.
4. Her grup için, uygun karmaşık $c_i$'lerle bir $\sum_i c_iM_i$ bileşiminin $r$ farklı özdeğeri olduğunu gösterin.
:::

::: exercise exr:ctab-dixon-mod-p {level=4 source=dixon1967}
@alg:ctab-dixon algoritmasını $A_4$ için elle çalıştırın. Sınıflarını $1$, $a$, $b$, $a'$ diye numaralayın; $g = (1\ 2\ 3) \in a$, $(1\ 2)(3\ 4) \in b$ ve $g^{-1} \in a'$ olsun.

1. $e = 6$ olduğunu ve $p = 7$'nin $p \equiv 1 \pmod 6$ ve $p^2 > 48$ olan en küçük asal olduğunu gösterin.
2. $M_a$'nın satırlarının $(0, 1, 0, 0)$, $(0, 0, 0, 4)$, $(0, 3, 0, 0)$, $(4, 0, 4, 0)$ olduğunu gösterin.
3. $M_a$'nın $7$ modülünde özdeğerlerini ve özvektörlerini bulun.
4. Mertebesi $6$ olan eleman olarak $z = 3$ alarak dereceleri ve $7$ modülündeki değerleri geri elde edin.
5. $m_t$ formülünden, bir doğrusal karakterin $g$'deki değerini $\mathbb{Z}[\zeta_6]$'nın bir elemanı olarak geri elde edin.
:::
