---
title: "Küçük grupların tabloları"
source: content/A8-representations-of-finite-groups/04-character-tables/04-ctab-small.md
source_hash: "14a62535"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Devirli gruplar ve direkt çarpımlar

$G = C_n = \langle g \rangle$ ve $\zeta = e^{2\pi i/n}$ olsun. Her sınıfın tek bir elemanı vardır ve @thm:rgal-abelian-degree-one gereğince $n$ indirgenemez karakterin hepsi doğrusaldır. Bir doğrusal karakter $g$'deki değeriyle belirlidir; bu değer bir $n$. birim köküdür. Demek ki karakterler $j = 0, \dots, n - 1$ için $\chi_j(g^k) = \zeta^{jk}$'dir ve tablo $(\zeta^{jk})_{j,k}$ matrisidir. Ağırlıklı tablosu $U = n^{-1/2}(\zeta^{jk})$, ayrık Fourier dönüşümünün matrisidir.

İki grubun çarpımının tablosu, tabloların bir çarpımıdır. $G$'nin $\chi$ ve $H$'nin $\psi$ karakterleri için $\chi \times \psi$, $G \times H$ üzerindeki $(g, h) \mapsto \chi(g)\psi(h)$ fonksiyonu olsun.

::: proposition prop:ctab-direct-product (Direkt çarpımlar) {lean="none: the proof needs that the products of the irreducible characters of two groups are all the irreducible characters of their direct product, which is left to a later pass"}
$G \times H$'nin indirgenemez karakterleri, $\chi \in \operatorname{Irr}(G)$ ve $\psi \in \operatorname{Irr}(H)$ olmak üzere $\chi \times \psi$'lerdir ve bunlar ikişer ikişer farklıdır.
:::

::: proof
$\chi$ ve $\psi$, $V$ üzerindeki $\rho$'nun ve $W$ üzerindeki $\sigma$'nın karakterleri olsun. O zaman $(g, h) \mapsto \rho(g) \otimes \sigma(h)$, $G \times H$'nin $V \otimes W$ üzerindeki bir temsilidir ve $\operatorname{tr}(A \otimes B) = \operatorname{tr}A \operatorname{tr}B$'dir. Demek ki $\chi \times \psi$ bir karakterdir. $G \times H$ üzerinden toplam, toplamların bir çarpımına ayrılır, dolayısıyla
$$ \langle \chi \times \psi, \chi' \times \psi' \rangle_{G \times H} = \langle \chi, \chi' \rangle_G\,\langle \psi, \psi' \rangle_H . $$
Bu yüzden $\chi \times \psi$'ler ortonormaldir, dolayısıyla indirgenemez ve ikişer ikişer farklıdır. $G \times H$'de eşleme her çarpan üzerinde ayrı ayrı etki eder, bu yüzden $G \times H$'nin sınıfları, sınıfların $C \times D$ çarpımlarıdır. Bunların sayısı $\chi \times \psi$ karakterlerinin sayısıdır ve @thm:chor-basis başka karakter olmadığını gösterir.
:::

Demek ki $G \times H$'nin tablosu iki tablonun Kronecker çarpımıdır. @exr:ctab-klein, $C_2 \times C_2$'nin tablosunu bu yolla yazar.

## Dihedral gruplar

$D_n = \langle r, s : r^n = s^2 = 1,\ srs^{-1} = r^{-1} \rangle$, mertebesi $2n$ olan grup olsun. $sr^ks^{-1} = r^{-k}$ ve $r(r^ks)r^{-1} = r^{k+2}s$ olduğundan sınıflar şunlardır.

- $n$ tek sayı ise: $\{1\}$, $1 \le k \le (n-1)/2$ için $\{r^k, r^{-k}\}$ çiftleri ve $n$ yansımanın hepsi. Bunlar $(n + 3)/2$ sınıftır.
- $n$ çift sayı ise: $\{1\}$, $\{r^{n/2}\}$, $1 \le k < n/2$ için $\{r^k, r^{-k}\}$ çiftleri, $r^{2k}s$ yansımaları ve $r^{2k+1}s$ yansımaları. Bunlar $n/2 + 3$ sınıftır.

$srs^{-1}r^{-1} = r^{-2}$ komütatörü $D_n' = \langle r^2 \rangle$ olduğunu gösterir. $n$ tek sayı ise bu, indeksi $2$ olan $\langle r \rangle$'dir ve iki doğrusal karakter $s$'yi $\pm 1$'e, $r$'yi $1$'e gönderir. $n$ çift sayı ise indeksi $4$'tür ve dört doğrusal karakter $r$ ile $s$'yi birbirinden bağımsız olarak $\pm 1$'e gönderir.

$1 \le j < n/2$ için $\rho_j(r) = \operatorname{diag}(\zeta^j, \zeta^{-j})$ olsun ve $\rho_j(s)$ iki taban vektörünün yerlerini değiştirsin. Bu matrisler bağıntıları sağlar ve karakter şudur:
$$ \psi_j(r^k) = 2\cos(2\pi jk/n), \qquad \psi_j(r^ks) = 0 . $$
$\psi_j(r^k) = \zeta^{jk} + \zeta^{-jk}$ yazalım. O zaman $|\psi_j(r^k)|^2 = 2 + \zeta^{2jk} + \zeta^{-2jk}$ olur ve $\zeta^{2j} \ne 1$ olduğundan son iki terimin $k$ üzerinden toplamı $0$'dır. Demek ki $\langle \psi_j, \psi_j \rangle = 2n/2n = 1$ olur ve $\psi_j$ indirgenemezdir. Bu aralıktaki farklı $j$'ler için $\psi_j(r) = 2\cos(2\pi j/n)$ değerleri farklıdır. Sayım artık tamamdır: $n$ tek sayı ise $2 + (n-1)/2$, $n$ çift sayı ise $4 + (n/2 - 1)$ karakter. İkisi de sınıf sayısına eşittir. Kontrol olarak, kareler $2 + 4(n-1)/2 = 2n$ ve $4 + 4(n/2 - 1) = 2n$ verir.

$\varphi = (1 + \sqrt{5})/2$, $\varphi^2 = \varphi + 1$ eşitliğini sağlayan altın oran olsun. O zaman $2\cos(2\pi/5) = \varphi - 1$ ve $2\cos(4\pi/5) = -\varphi$ olur. @fig:ctab-dihedral, $D_5$ ve $D_6$'nın tablolarını gösterir.

::: figure fig:ctab-dihedral {fig=a8-ctab-dihedral width=0.95}
Solda: $D_5$'in tablosu; sınıflar $1$, $\{r, r^4\}$, $\{r^2, r^3\}$ ve beş yansımadır. Derecesi $2$ olan iki satır, $r$ ve $r^2$'de $\varphi - 1$ ve $-\varphi$ değerlerini iki ayrı sırayla alır. Sağda: $D_6$'nın tablosu; dört doğrusal satır ve derecesi $2$ olan iki satır vardır.
:::

## Mertebesi 8 olan iki grup

$D_4$ ve $Q_8$ grupları, mertebesi $8$ olan ve değişmeli olmayan iki gruptur (@thm:cls-order-eight). Tabloları aynıdır.

::: proposition prop:ctab-d4-q8 (D4 ve Q8'in tablosu ortaktır) {lean="none: the statement is a computation with a concrete character table, which is left to a later pass"}
$D_4$ ve $Q_8$ grupları izomorf değildir. Sınıf temsilcilerinin $1 \leftrightarrow 1$, $r^2 \leftrightarrow -1$, $r \leftrightarrow i$, $s \leftrightarrow j$, $rs \leftrightarrow k$ eşlemesi altında karakter tabloları eşittir.
:::

::: proof
$D_4$ grubunun mertebesi $2$ olan beş elemanı vardır: $r^2$ ve dört yansıma. $Q_8$ grubunun ise böyle tek bir elemanı vardır: $-1$. Demek ki izomorf değildirler.

$G$ iki gruptan biri, $z$ de $r^2$ ya da $-1$ elemanı olsun. Her iki durumda da $Z(G) = \{1, z\}$'dir ve sınıflar $\{1\}$, $\{z\}$ ve üç $\{x, zx\}$ sınıfıdır. $G/Z(G)$ bölüm grubunun mertebesi $4$'tür ve $r$ ile $s$'nin, ya da $i$ ile $j$'nin, görüntüleri mertebesi $2$ olan iki farklı elemandır. $C_4$ devirli grubunun mertebesi $2$ olan tek bir elemanı vardır, bu yüzden bölüm grubu $C_2 \times C_2$'dir. Bu grup değişmelidir, dolayısıyla $G' \subseteq Z(G)$'dir; $G$ değişmeli olmadığından $G' \ne 1$'dir. Bu yüzden $G' = Z(G)$'dir ve @prop:ctab-derived gereğince $G$'nin dört doğrusal karakteri vardır. Bunlar $C_2 \times C_2$'nin dört karakterinin yükseltmeleridir ve sınıfların eşlemesi altında birbirine karşılık gelir.

Beşinci karakter $\psi$ için $\psi(1)^2 = 8 - 4$'tür, dolayısıyla $\psi(1) = 2$'dir. Kısım 4.2'nin formülüyle, dört doğrusal $\lambda$ üzerinden $\psi(g) = -\frac{1}{2}\sum_\lambda \lambda(g)$ olur. $z$'de her $\lambda$, $1$'dir, dolayısıyla $\psi(z) = -2$'dir. $g \notin Z(G)$'de bu toplam, $C_2 \times C_2$'nin dört karakterinin $1$'den farklı bir elemandaki değerlerinin toplamıdır ve sütun ortogonalliği gereğince $0$'dır. Demek ki $\psi$ iki grup için de $2, -2, 0, 0, 0$ değerlerini alır.
:::

@fig:ctab-d4-q8 ortak tabloyu gösterir. $D_4$ için $\psi$'yi karenin düzlemi verir. $Q_8$ için $\psi$'yi $i \mapsto \operatorname{diag}(i, -i)$ ve $j \mapsto \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ matrisleri verir; burada $k \mapsto \begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix}$'dir.

::: figure fig:ctab-d4-q8 {fig=a8-ctab-d4-q8 width=0.95}
Solda: kare, $r$ çeyrek dönüşü ve bir $s$ yansıma ekseni. Ortada: iki satır sınıf adı taşıyan, $D_4$ ve $Q_8$ için tek bir tablo. Sağda: $ij = k$, $jk = i$ ve $ki = j$ olan $i, j, k$ birimleri.
:::

## A4 grubu

$C_{S_4}((1\ 2\ 3)) = \langle (1\ 2\ 3)\rangle \subseteq A_4$ olduğundan @prop:alt-class-split gereğince $A_4$'ün sekiz $3$-devri, büyüklüğü $4$ olan iki sınıfa ayrılır: $(1\ 2\ 3)$'ün ve $(1\ 3\ 2)$'nin sınıfları. $\{1\}$ ve iki transpozisyonun üç çarpımıyla birlikte $A_4$'ün dört sınıfı vardır. $V_4$ Klein dörtlü grubu normaldir ve $A_4/V_4 \cong C_3$, $(1\ 2\ 3)$'ün görüntüsüyle üretilir. $\omega = e^{2\pi i/3}$ olsun. $C_3$'ün üç karakteri $\chi_1 = 1$'e ve $\chi_2((1\ 2\ 3)) = \omega$ ile $\chi_3((1\ 2\ 3)) = \omega^2$ olan $\chi_2$ ve $\chi_3$'e yükseltilir. İkisi de $V_4$ üzerinde $1$'dir.

Son karakter $\psi$ için $\psi(1)^2 = 12 - 3 = 9$'dur, dolayısıyla $\psi(1) = 3$'tür. Kısım 4.2'nin formülü $\psi(g) = -\frac{1}{3}(1 + \chi_2(g) + \chi_3(g))$ verir. Bu, $(1\ 2\ 3)$'te $-\frac{1}{3}(1 + \omega + \omega^2) = 0$, $(1\ 2)(3\ 4)$'te $-1$'dir. Demek ki $\psi = 3, 0, -1, 0$'dır. Bu, $S_4$'ün $\pi - 1$ karakterinin $A_4$'e kısıtlamasıdır ve düzgün bir dörtyüzlünün dönmeleri onu $\mathbb{R}^3$ üzerinde verir. @fig:ctab-a4 tabloyu gösterir.

::: figure fig:ctab-a4 {fig=a8-ctab-a4 width=0.95}
Solda: birim çember üzerinde birimin küpkökleri $1, \omega, \omega^2$. Sağda: $A_4$'ün tablosu. $1$ dışındaki iki doğrusal satır, $3$-devirlerin iki sınıfı üzerinde $\omega$ ve $\omega^2$ değerlerini alır; derecesi $3$ olan satır $3, 0, -1, 0$'dır.
:::

::: check chk:ctab-small
1. $D_8$'in kaç sınıfı ve derecesi $2$ olan kaç karakteri vardır?
2. $C_6 \cong C_2 \times C_3$'ün, satırların ve sütunların sırası farkıyla, $\zeta^{jk}$ formülüyle aynı tabloyu verdiğini gösterin.
3. $A_4$'ün hangi elemanları tersleriyle eşlenik değildir?
:::
