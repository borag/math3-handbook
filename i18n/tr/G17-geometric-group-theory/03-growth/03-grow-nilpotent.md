---
title: Nilpotent gruplar
source: content/G17-geometric-group-theory/03-growth/03-grow-nilpotent.md
source_hash: "2b24296b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değişmeli bir grupta bir kelimenin harflerini sıralayabiliriz. $s_1, \dots, s_k$ harfleriyle yazılmış $n$ uzunluğunda bir kelime, $0 \leq e_j \leq n$ olmak üzere $s_1^{e_1} \cdots s_k^{e_k}$ biçimine gelir, dolayısıyla $b(n) \leq (n + 1)^k$ olur. Heisenberg grubunda sıralamanın bir bedeli vardır. $yx = xyz^{-1}$ olduğundan, $y$ ile $x$'in her yer değiştirmesi geride bir $z^{-1}$ harfi bırakır. Ama $z$ her şeyle değişmelidir, bu yüzden bedel yalnızca $z$'nin bir kuvvetidir (@fig:grow-letters).

::: figure fig:grow-letters {fig=g17-grow-letters width=0.95}
$H(\mathbb{Z})$ içindeki $yxyxxy$ kelimesi ve sıralanmış biçimi. (a) $x$ harfleri sola gider. İki çizginin her kesişmesi bir $yx = xyz^{-1}$ yer değiştirmesidir ve bunlardan $5$ tane vardır. Dolayısıyla $yxyxxy = x^3y^3z^{-5}$. (b) Aynı kelimeler, $(p, q)$ düzleminde yollar olarak. İki yol arasındaki alan $5$'tir.
:::

Nilpotent bir grupta aynı yöntem işe yarar, ama daha çok turu vardır. Yer değiştirmeler komütatörler üretir, komütatörlerle yapılan yer değiştirmeler de daha uzun komütatörler üretir. $\gamma_{i+1} = [G, \gamma_i]$ olmak üzere $G = \gamma_1 \supseteq \gamma_2 \supseteq \dots$ alt merkezî serisi bunun ne zaman bittiğini söyler: $G$'nin sınıfı ancak ve ancak $\gamma_{c+1} = 1$ ise en çok $c$'dir (@def:solv-lower-central, @prop:solv-lower-upper).

::: theorem thm:grow-nilpotent (Nilpotent grupların büyümesi)
Sonlu üreteçli her nilpotent grup polinom büyümelidir.
:::

::: proof
$G$'nin sınıfı en çok $c$ olsun. $T_1 = S$ olsun ve $T_{i+1}$, $s \in S$ ve $t \in T_i$ olmak üzere bütün $[s, t]$ ve $[s, t]^{-1}$ elemanlarının kümesi olsun. $T_i$'nin elemanlarına *ağırlığı* $i$ *olan harfler* deriz. Her $T_i$ sonlu ve simetriktir, $T_i \subseteq \gamma_i$ olur ve $i > c$ için $T_i = \{ 1 \}$ olur.

*Adım 1: $\gamma_i$, $T_i \cup T_{i+1} \cup \dots \cup T_c$ tarafından üretilir.* Her $i$ için $T_i$'nin görüntülerinin $\gamma_i/\gamma_{i+1}$ grubunu üretmesi yeterlidir, çünkü o zaman $\gamma_i = \langle T_i \rangle \gamma_{i+1} = \langle T_i, T_{i+1} \rangle \gamma_{i+2}$ olur ve bu, $\gamma_{c+1} = 1$ olana kadar böyle sürer. $i = 1$ için bu doğrudur. Bunun $i$ için doğru olduğunu varsayalım. $g, g' \in G$ ve $t, t' \in \gamma_i$ için şunlar geçerlidir:
$$ [gg', t] = g [g', t] g^{-1} \cdot [g, t] , \qquad [g, tt'] = [g, t] \cdot t [g, t'] t^{-1} . $$ {#eq:grow-commutators}
$\gamma_{i+1}/\gamma_{i+2}$ grubu $G/\gamma_{i+2}$ içinde merkezîdir. Bu yüzden $\gamma_{i+2}$ modülünde eşlenik almaları atabiliriz ve $[g, t]$, $g$'ye göre de $t$'ye göre de çarpımsaldır. $t \in \gamma_{i+1}$ için orada aşikârdır. Dolayısıyla $\gamma_{i+1}/\gamma_{i+2}$, $s \in S$ ve $t \in T_i$ olmak üzere $[s, t]$ elemanlarının görüntüleri tarafından üretilir.

*Adım 2: sıralama.* $S = \{ s_1, \dots, s_k \}$ olsun ve $g$, $S$ üzerinde $n \geq 1$ uzunluğunda bir kelimeyle verilsin. Önce bütün $s_1$ harflerini birbiri ardına sol uca taşıyalım. Sonra bütün $s_2$ harflerini, $s_1$ harflerinin arkasında durana kadar sola taşıyalım ve böyle devam edelim. Bir $s \in S$ harfi, ağırlığı $j$ olan bir $u$ harfinin üzerinden geçtiğinde şunu kullanırız:
$$ u s = s \, u \, [u^{-1}, s^{-1}] . $$ {#eq:grow-exchange}
Son çarpan $[s^{-1}, u^{-1}]^{-1}$ elemanıdır. Bu, ağırlığı $j + 1$ olan bir harftir ve $u$'nun sağında durur. Sonunda şunu elde ederiz:
$$ g = s_1^{e_1} s_2^{e_2} \cdots s_k^{e_k} \, h , \qquad 0 \leq e_j \leq n , $$
burada $h$, ağırlığı en az $2$ olan harflerin bir çarpımıdır. Ağırlığı $1$ olan hiçbir harf oluşmaz ya da kaybolmaz, bu yüzden bir harfin yerine taşınması en çok $n$ kez olur.

*Adım 3: sayma.* $l_j$, kelimedeki ağırlığı $j$ olan harflerin sayısı olsun. Başlangıçta $l_1 = n$ ve $j \geq 2$ için $l_j = 0$ olur. Bir taşıma her harfin üzerinden en çok bir kez geçer, bu yüzden $l_{j+1}$ sayısını en çok $l_j$ kadar artırır. Her an $l_j \leq n^j$ olduğunu iddia ediyoruz. Bu, $j = 1$ için doğrudur. $j$ için geçerliyse, en çok $n$ tane olan taşımaların her biri $l_{j+1}$ sayısını en çok $n^j$ kadar artırır, dolayısıyla $l_{j+1} \leq n^{j+1}$ olur. Ağırlığı $c$'den büyük olan harfler $1$'dir ve onları sileriz. Dolayısıyla $h$'de en çok $n^2 + \dots + n^c \leq cn^c$ harf vardır.

*Adım 4: tümevarım.* Sınıfı en çok $c$ olan sonlu üreteçli bir nilpotent grubun polinom büyümeli olduğunu $c$ üzerinde tümevarımla gösterelim. $c \leq 1$ için $h = 1$ ve $b_G(n) \leq (n + 1)^k$ olur. $c \geq 2$ olsun. Adım 1 gereğince $\gamma_2$ grubu, sonlu simetrik $T = T_2 \cup \dots \cup T_c$ kümesi tarafından üretilir. Sınıfı en çok $c - 1$'dir: alt merkezî serisinin $i$ numaralı terimi $\gamma_{i+1}$ içinde kalır; bu, $[\gamma_2, \gamma_{i+1}] \subseteq \gamma_{i+2}$ olduğundan $i$ üzerinde tümevarımla görülür. Dolayısıyla öyle $C, d$ sayıları vardır ki bütün $m \geq 1$ için $b_{\gamma_2}(m) \leq C m^d$ olur. Adım 2 ve 3 şunu verir:
$$ b_G(n) \leq (n + 1)^k \, b_{\gamma_2}(cn^c) \leq (2n)^k \, C c^d \, n^{cd} \qquad \text{şu değerler için: } n \geq 1 . $$
:::

Sonlu indeksli nilpotent bir alt grubu olan gruba **sanal nilpotent grup** (virtually nilpotent group) denir. Bu grup sonlu üreteçliyse alt grup da sonlu üreteçlidir ve @prop:grow-invariant gereğince aynı büyüme tipine sahiptir. Dolayısıyla sonlu üreteçli her sanal nilpotent grup polinom büyümelidir.

## Derece

İspattaki sınır, en iyi sınırdan çok uzaktır. $H(\mathbb{Z})$ için $(n + 1)^4 (4n^2 + 1)$ sınırını verir, çünkü $\gamma_2 = \langle z \rangle$ olur. Kesin derece bilinmektedir. Sınıfı $c$ olan nilpotent bir $G$ için $r_i$, sonlu üreteçli değişmeli $\gamma_i/\gamma_{i+1}$ grubunun rankı olsun; yani bu grup sonlu bir kısım farkıyla $\mathbb{Z}^{r_i}$'dir (@thm:fab-structure). O zaman $G$'nin büyüme tipi $n^D$'dir ve buradaki $D$ şudur:
$$ D = \sum_{i=1}^{c} i \, r_i . $$ {#eq:grow-bass}
Bu *Bass ve Guivarc'h formülünü* ispatsız veriyoruz [@bass1972; @guivarch1973]. Adım 3'teki gibi, ağırlığı $i$ olan bir harf $n$ uzunluğunda bir kelimede yaklaşık $n^i$ kez ortaya çıkabilir ve bu, $i$ çarpanını açıklar. Formülü, $r_1 = 2$, $r_2 = 1$ ve $D = 4$ olan Heisenberg grubu için ispatlayalım.

::: proposition prop:grow-heisenberg (Heisenberg grubunun büyümesi)
$H(\mathbb{Z})$'nin $x^{\pm 1}, y^{\pm 1}$ üreteçleri ve bütün $n \geq 1$ için şu geçerlidir:
$$ \frac{n^4}{40000} \leq b(n) \leq 8n^4 . $$
:::

::: proof
*Üst sınır.* $(p, q, r) \in B(n)$ olsun. Bu elemanı veren bir kelimede, $i + j \leq n$ olmak üzere, $i$ tane $x^{\pm 1}$ harfi ve $j$ tane $y^{\pm 1}$ harfi vardır. Dolayısıyla $|p| + |q| \leq n$ olur. Her $y^{\pm 1}$ harfi köşedeki elemanı en çok $i$ kadar değiştirir, bu yüzden $|r| \leq ij \leq \frac14 n^2$ olur. $2n^2 + 2n + 1 \leq 5n^2$ tane $(p, q)$ ikilisi ve $r$'nin en çok $\frac12 n^2 + 1 \leq \frac32 n^2$ değeri vardır. Çarpım $8n^4$'ten küçüktür.

*Alt sınır.* $m \geq 1$ olsun. @prop:wmet-heisenberg-centre gereğince, $|p|, |q| \leq m$ ve $0 \leq r \leq m^2$ olan $x^p y^q z^r$ elemanının uzunluğu en çok $2m + 4m + 4 \leq 10m$'dir. Bu $(p, q, r + pq)$ elemanları birbirinden farklıdır ve bunlardan $(2m + 1)^2 (m^2 + 1) \geq 4m^4$ tane vardır. Dolayısıyla $b(10m) \geq 4m^4$ olur. $n \geq 10$ için $m = \lfloor n/10 \rfloor$ alalım. O zaman $n < 10(m + 1) \leq 20m$ ve $b(n) \geq 4 (n/20)^4 = n^4/40000$ olur. $n < 10$ için alt sınır $1$'den küçüktür.
:::

Bilgisayar daha iyi bir resim verir: $b(n)/n^4$ oranı, $12 \leq n \leq 24$ için $\frac13$ ile $\frac12$ arasındadır ve $n = 24$ için $0.4257$'dir.

::: example ex:grow-unipotent (Dört satır)
$U_4(\mathbb{Z})$, dört satırlı, köşegeninde $1$ ve köşegeninin altında $0$ olan tam sayı matrislerinin grubu olsun. Köşegenin yanındaki elemanlar $\gamma_1/\gamma_2 \cong \mathbb{Z}^3$ verir. Bir sonraki çizgi $\gamma_2/\gamma_3 \cong \mathbb{Z}^2$, köşe de $\gamma_3 \cong \mathbb{Z}$ verir. Dolayısıyla, bir matrisin yalnızca $6$ serbest elemanı olduğu hâlde $D = 1 \cdot 3 + 2 \cdot 2 + 3 \cdot 1 = 10$ olur.
:::

Derece, @prop:grow-invariant gereğince bir kuazi izometri değişmezidir. Dolayısıyla, her ikisinin de üç koordinatı olduğu hâlde $H(\mathbb{Z})$, $\mathbb{Z}^3$ ile kuazi izometrik değildir. $H(\mathbb{Z})$ ve $\mathbb{Z}^4$ grupları aynı büyüme tipine sahiptir, bu yüzden büyüme onları ayırmaz.

::: check chk:grow-nilpotent
1. $y^2x^2$ kelimesini $H(\mathbb{Z})$ içinde sıralayın. Kaç yer değiştirme gerekir?
2. @eq:grow-bass formülüne göre $H(\mathbb{Z}) \times \mathbb{Z}$ grubunun derecesi kaçtır? @prop:grow-heisenberg önermesinden yola çıkarak bir ispat verin.
3. @thm:grow-nilpotent teoreminin ispatı, yalnızca $S$'nin sonlu olduğunu değil, $G$'nin nilpotent olduğunu nerede kullanır?
:::
