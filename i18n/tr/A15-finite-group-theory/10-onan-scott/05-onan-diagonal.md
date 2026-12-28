---
title: Köşegen tip
source: content/A15-finite-group-theory/10-onan-scott/05-onan-diagonal.md
source_hash: "34b97b57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $T$ sonlu ve değişmeli olmayan bir basit grup, $k \ge 2$ ve $N = T^k$'dir. $N$'nin bir tam köşegen alt grubunu nokta sabitleyeni olarak alıyor ve hangi daha büyük grupların ilkel olduğunu soruyoruz.

## Noktalar ve kaide

$D = \{(t, \dots, t) : t \in T\}$ standart köşegen ve $X = N/D$ onun yan kümelerinin kümesi olsun. $(t_1, \dots, t_k)D$ yan kümesi için $[t_1, \dots, t_k]$ yazarız. Demek ki
$$
[t_1, \dots, t_k] = [t_1s, \dots, t_ks] \qquad \text{şunlar için: } s \in T ,
$$ {#eq:onan-points}
ve $X$'in $|T|^{k-1}$ noktası vardır. $N$ grubu soldan çarpmayla etki eder. Her noktanın, son terimi $1$ olan tam olarak bir adı vardır, bu yüzden $X$'i $T^{k-1}$ kümesi olarak düşünebiliriz.

$k = 2$ için $[t_1, t_2] = [t_1t_2^{-1}, 1]$ noktası, $T$'nin $x = t_1t_2^{-1}$ elemanıdır. O zaman $(a, b) \in T^2$, $x$'i $axb^{-1}$'e gönderir. Bu, @ex:prim-two-minimal örneğindeki etkidir.

$k = 3$ için $[x, y, 1]$ noktaları, kenarları $T$ ve $T$ olan bir kare oluşturur. $T^3$'ün birinci çarpanı $x$'i, ikincisi $y$'yi değiştirir. Üçüncü çarpan $[x, y, 1]$'i $[x, y, s] = [xs^{-1}, ys^{-1}, 1]$'e gönderir. Noktaları üçüncü bir doğru ailesi boyunca hareket ettirir, bkz. @fig:onan-diagonal. Burada hiçbir çarpan özel değildir: @eq:onan-points tanımı bütün koordinatları aynı biçimde ele alır.

::: figure fig:onan-diagonal {fig=a15-onan-diagonal width=0.55}
$k = 3$ için $[x, y, 1]$ noktaları bir kare olarak. Her noktadan üç doğru geçer; bunlar $T^3$'ün üç çarpanının yörüngeleridir. Birinci çarpan noktaları yatay doğrular üzerinde, ikincisi düşey doğrular üzerinde hareket ettirir. Üçüncüsü onları, $xy^{-1}$'in sabit olduğu doğrular üzerinde hareket ettirir. Kareden üstten çıkan eğik bir doğru alttan devam eder. Resim, $T$ yerine mertebesi 7 olan devirli grupla çizilmiştir.
:::

## En büyük grup

$X$'in hangi permütasyonları $N$'yi normaller? İki tür açıktır. $T$'nin bir $a$ otomorfizması $[t_1, \dots, t_k]$'yi $[a(t_1), \dots, a(t_k)]$'ye gönderir. Bir $\sigma \in S_k$ permütasyonu, @eq:sdp-shuffle içindeki gibi, $i$ yerindeki terimi $\sigma(i)$ yerine götürür. İkisi de $[1, \dots, 1]$ noktasını sabit bırakır. $N$ ile birlikte bir grup üretirler. Bunun elemanları şu biçimdedir:
$$
[t_1, \dots, t_k] \mapsto [n_1a(t_{\sigma^{-1}(1)}), \dots, n_ka(t_{\sigma^{-1}(k)})] , \qquad n_i \in T, \ a \in \operatorname{Aut}(T), \ \sigma \in S_k .
$$ {#eq:onan-diagonal-action}

::: definition def:onan-diagonal (Köşegen tip) {lean="none: not in Mathlib"}
$X$'in bütün @eq:onan-diagonal-action permütasyonlarının grubu *en büyük köşegen gruptur* ve $W(T, k)$ ile gösterilir. $T$, sonlu ve değişmeli olmayan bir basit grup ve $k \ge 2$ olsun. $T^k$ ile $W(T, k)$ arasındaki bir gruba permütasyon izomorf olan ilkel bir $G$ grubuna **köşegen tipli ilkel grup** (primitive group of diagonal type) denir. $G$'nin köşegen tipli olduğunu da söyleriz.
:::

::: proposition prop:onan-normalizer (Kaidenin normalleyeni) {lean="none: not in Mathlib"}

1. $N = T^k$ grubu $X$ üzerinde sadık olarak etki eder ve $\operatorname{Sym}(X)$ içindeki merkezleyeni $1$'dir.
2. $W(T, k)$, $N$'nin $\operatorname{Sym}(X)$ içindeki normalleyenidir.
3. $x = [1, \dots, 1]$'in $W(T, k)$ içindeki sabitleyeni $\operatorname{Aut}(T) \times S_k$'dir. Demek ki $W(T, k)$'nin mertebesi $|T|^k \cdot |\operatorname{Out}(T)| \cdot k!$'dir ve $W(T, k)/N \cong \operatorname{Out}(T) \times S_k$'dir.
:::

::: proof
1. $N$'nin etkisinin çekirdeği, $N$'nin $D$ içindeki bir $R$ normal alt grubudur. $(t, \dots, t) \in R$ ise $(u, 1, \dots, 1)$ ile komütatörü $([t, u], 1, \dots, 1)$'dir. Bu, $R \le D$'dedir, dolayısıyla $k \ge 2$ olduğundan $1$'dir. Demek ki $t \in Z(T) = 1$'dir. @thm:prim-centralizer gereğince $N$'nin $\operatorname{Sym}(X)$ içindeki merkezleyeni $N_N(D)/D$'ye izomorftur ve bu, @lem:onan-self-normalizing gereğince $1$'dir.
2. $M$ normalleyen olsun. @eq:onan-diagonal-action içinde $n_i = 1$ olan dönüşümler $N$ üzerinde eşlemeyle $(t_i) \mapsto (a(t_{\sigma^{-1}(i)}))$ otomorfizmaları olarak etki eder. Demek ki $W(T, k) \le M$'dir. Öbür yön için: $M$, $N$ üzerinde eşlemeyle etki eder ve 1. madde gereğince çekirdek $1$'dir. $N$ geçişli olduğundan $M = NM_x$'tir. $g \in M_x$ olsun. @thm:gfit-power gereğince $g$, $a_i \in \operatorname{Aut}(T)$ ve $\sigma \in S_k$ olmak üzere $N$ üzerinde $(t_i) \mapsto (a_i(t_{\sigma^{-1}(i)}))$ olarak etki eder. $g$, $x$'i sabit bıraktığından $N_x = D$'yi normaller. Demek ki $(a_1(t), \dots, a_k(t))$ her $t \in T$ için $D$'dedir ve $a_1 = \dots = a_k$'dir. Dolayısıyla $g$, $N$ üzerinde $W(T, k)$'nin bir elemanıyla aynı biçimde etki eder. Çekirdek $1$ olduğundan $g$ bu elemandır. Demek ki $M_x \le W(T, k)$'dir.
3. 2\. maddenin ispatı gereğince sabitleyen $(a, \sigma)$ ikililerinden oluşur. Farklı ikililer $N$ üzerinde farklı biçimlerde etki eder ve $a$ ile $\sigma$ değişmelidir. Demek ki sabitleyen $\operatorname{Aut}(T) \times S_k$'dir. $W(T, k)$'nin mertebesi $|X|$ ile onun mertebesinin çarpımı, yani $|T|^{k-1}|\operatorname{Aut}(T)| \, k!$'dir ve $|\operatorname{Aut}(T)| = |T| \cdot |\operatorname{Out}(T)|$'dir. $D$, sabitleyenin içinde $\operatorname{Inn}(T)$ grubudur. $W(T, k) = NW(T, k)_x$ olduğundan bölüm grubu $(\operatorname{Aut}(T) \times S_k)/\operatorname{Inn}(T)$'dir.
:::

Demek ki kaidesi ve etkisi bu olan bir grubu, küçük $\operatorname{Out}(T) \times S_k$ grubunun bir alt grubu belirler. Ne zaman ilkeldir?

## Hangi köşegen gruplar ilkeldir

$N \le G \le W(T, k)$ olsun. $G$ grubu $N$'nin $T_1, \dots, T_k$ çarpanlarını permüte eder ve bu bir $G \to S_k$ homomorfizması verir. $P$ bunun görüntüsü, yani *üst grup* olsun.

::: theorem thm:onan-diagonal (Köşegen tipli ilkel gruplar) {lean="none: not in Mathlib"}
$k \ge 2$ ve $T^k \le G \le W(T, k)$ olsun ve $P \le S_k$, $G$'nin üst grubu olsun. O zaman $G$ ancak ve ancak şu koşullardan biri sağlanıyorsa $X$ üzerinde ilkeldir:

1. $P$, $\{1, \dots, k\}$ üzerinde ilkeldir.
2. $k = 2$ ve $P = 1$'dir.

1\. durumda $N = T^k$ grubu $G$'nin tek minimal normal alt grubudur. 2. durumda iki çarpan, minimal normal alt gruplardır. İki durumda da $\operatorname{Soc}(G) = N$'dir.
:::

@lem:onan-maximal-invariant gereğince $D$ ile $N$ arasındaki $G_x$-değişmez alt grupları bulmalıyız. Scott lemması bunları $\{1, \dots, k\}$'nin bölüntülerine çevirir.

::: proof
$\{1, \dots, k\}$'nin bir $\Pi$ bölüntüsü için şöyle alalım:
$$
D_\Pi = \{(t_1, \dots, t_k) \in T^k : t_i = t_j \text{ eğer } i \text{ ve } j \text{ şunun aynı bloğundaysa: } \Pi\} .
$$ {#eq:onan-partition-group}

*$D$ ile $N$ arasındaki alt gruplar $D_\Pi$ gruplarıdır.* $D \le J \le N$ olsun. O zaman $J$ bir alt direkt çarpımdır, çünkü $D$ öyledir. @lem:onan-scott gereğince $J$, bir $\Pi$ bölüntüsünün $\Delta$ blokları için $J_\Delta$ tam köşegen alt gruplarının bir çarpımıdır. Her $t \in T$ için $D$'nin elemanları, sabit $(t)_{i \in \Delta}$ ailesinin $J_\Delta$'da olduğunu gösterir. Böyle $|T|$ aile vardır ve $|J_\Delta| = |T|$'dir. Demek ki $J_\Delta$ sabit ailelerden oluşur ve $J = D_\Pi$'dir. Farklı bölüntüler farklı gruplar verir.

*$G_x$'in etkisi.* Bir $(a, \sigma) \in G_x$ elemanı $D_\Pi$'yi $D_{\sigma(\Pi)}$'ye gönderir. $N$ geçişli olduğundan $G = NG_x$'tir ve $G_x$, çarpanların $G$ ile aynı permütasyonlarını verir. Demek ki $D_\Pi$ ancak ve ancak $P$, $\Pi$'yi koruyorsa $G_x$-değişmezdir. @lem:onan-maximal-invariant gereğince $G$ ancak ve ancak $P$ yalnızca iki aşikâr bölüntüyü koruyorsa ilkeldir. Bunlar, $D$ için tek bloklu bölüntü ve $N$ için tek tek noktalara bölüntüdür.

*1. durum.* $P$ geçişliyse koruduğu bölüntüler onun blok sistemleridir. Demek ki koşul $P$'nin ilkel olduğunu söyler.

*2. durum.* $P$ geçişli olmasın. $k = 2$ için $P = 1$'dir ve $\{1, 2\}$'nin yalnızca iki aşikâr bölüntüsü vardır. Demek ki $G$ ilkeldir. $k \ge 3$ için $P$'nin koruduğu, aşikâr olmayan bir bölüntü veririz. $P$'nin en az iki noktalı bir $O$ yörüngesi varsa $O$ bloğunu, geri kalanında tek tek noktaları alın. $O$ bütün küme olmadığından bu aşikâr değildir. Bütün yörüngeler tek noktalıysa $P = 1$'dir ve $\{1, 2\}$'yi, geri kalanında tek tek noktaları alırız.

*Kaide.* @prop:onan-normalizer önermesinin 1. maddesi gereğince $C_G(N) = 1$'dir. 1. durumda $P$ grubu geçişlidir. $G$'nin $N$ içindeki bir normal alt grubu bazı çarpanların çarpımıdır (@thm:prim-minimal-normal), bu yüzden $1$ ya da $N$'dir. Dolayısıyla $N$ bir minimal normal alt gruptur. Bir başkası $N$'yi merkezlerdi, bu yüzden yoktur. 2. durumda iki çarpan da $G$'de normaldir ve basittir, dolayısıyla minimal normal alt gruplardır. @thm:prim-two-minimal gereğince en çok iki tane vardır.
:::

İki nokta üzerindeki aşikâr grup geçişli değildir, bu yüzden 2. durum 1. duruma gerçek bir istisnadır. İki nokta üzerindeki $S_2$ grubu ilkeldir, dolayısıyla $k = 2$ için $T^2$ ile $W(T, 2)$ arasındaki her $G$ grubu ilkeldir. $k = 3$ için $P$ grubu $A_3$ ya da $S_3$ olmalıdır. $k = 4$ için $A_4$ ya da $S_4$ olmalıdır. $k$ sayısı asal olmak zorunda değildir.

::: example ex:onan-a5-sixty (60 nokta üzerinde beş grup)
$T = A_5$ ve $k = 2$ olsun; demek ki $|X| = 60$'tır. Noktalar $A_5$'in elemanlarıdır. $\operatorname{Out}(T) \times S_2 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$'dir. Bu grubun beş alt grubu vardır, dolayısıyla beş $G$ grubu vardır ve hepsi ilkeldir. $W(T, 2)$ grubunu $x \mapsto axb^{-1}$ dönüşümleri, $\tau \colon x \mapsto (1\ 2)x(1\ 2)$ ve çarpanların yerlerini değiştiren $\iota \colon x \mapsto x^{-1}$ üretir.

| Grup | Mertebe | Minimal normal alt gruplar | Rank |
| --- | --- | --- | --- |
| $N = A_5 \times A_5$ | 3600 | 2 | 5 |
| $N\langle \tau \rangle$ | 7200 | 2 | 4 |
| $N\langle \iota \rangle$ | 7200 | 1 | 5 |
| $N\langle \tau\iota \rangle$ | 7200 | 1 | 4 |
| $W(A_5, 2) = N\langle \tau, \iota \rangle$ | 14 400 | 1 | 4 |

Rank, $1$ noktasının sabitleyeninin yörüngelerinin sayısıdır. $N$ için bunlar $A_5$'in eşlenik sınıflarıdır: birim eleman, mertebesi 2 olan 15, mertebesi 3 olan 20 eleman ve mertebesi 5 olan 12'şer elemanlı iki sınıf. $\tau$ dönüşümü son ikisinin yerlerini değiştirir. $A_5$'in her elemanı tersiyle eşleniktir, bu yüzden $\iota$ her sınıfı kendisine gönderir. Beş gruptan herhangi ikisi permütasyon izomorf değildir. Böyle bir izomorfizma $N$'yi normallerdi, dolayısıyla $W(A_5, 2)$'de olurdu. Ama $W(A_5, 2)/N$ bölüm grubu değişmelidir ve onun içinde eşleme her alt grubu kendisine gönderir. Program, mertebeleri, rankları ve tipleri `TestDiagonalPairs` içinde doğrular.
:::

::: example ex:onan-cube (Kaidesi $A_5^3$ olan gruplar)
$k = 3$ için derece $60^2 = 3600$'dür. $T^3$ grubu ilkel değildir, iki çarpanın yer değiştirmesiyle birlikte de ilkel değildir. Üç çarpanın bir devri onu ilkel yapar. Bu türden en küçük ilkel grup, mertebesi $216\,000 \cdot 3 = 648\,000$ olan $T^3 \rtimes \mathbb{Z}/3$'tür. `TestDegree3600` testi bu ifadeleri Bölüm 1'in iki yöntemiyle kontrol eder.
:::

::: check chk:onan-diagonal
1. Köşegen tipli ilkel bir grubun en küçük derecesi nedir?
2. $T = A_5$ ve $k = 4$ olsun ve üst grup, mertebesi 4 olan devirli grup olsun. $G$'nin ilkel olmadığını gösteren bir bölüntü verin.
3. $W(A_6, 2)$'nin mertebesini bulun.
:::
