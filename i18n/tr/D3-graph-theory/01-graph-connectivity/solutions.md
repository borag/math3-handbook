---
title: Çözümler
source: content/D3-graph-theory/01-graph-connectivity/solutions.md
source_hash: "ff895e4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kcon-separators
1. Ortak köşe çizgeyi bağlantısız yapar, bu yüzden $\kappa = 1$. Her ayrıt bir üçgenin üzerindedir, bu yüzden hiçbir ayrıt köprü değildir ve $\kappa' = 2 = \delta$.
2. $Q_3$'ü, mükemmel bir eşlemeyle birleşen iki 4-döngü $C$ ve $C'$ olarak ayırın. Çıkarılan iki köşenin ikisi de $C$ içindeyse $C'$ döngüsü bütün kalır ve $C$'nin kalan her köşesi onunla eşleşir. Her birinden biri çıkarılırsa $C$ ve $C'$ yola dönüşür ve dört eşleme ayrıtından en çok ikisi kaybolur. Böylece $\kappa(Q_3) \ge 3 = \delta$.
3. $k$'den fazla köşe olması tanımın bir parçasıdır. @thm:kcon-whitney-inequality ile $\delta \ge k$ olur, bu yüzden el sıkışma lemması en az $(k + 1)k/2$ ayrıt verir.
:::

::: answer chk:kcon-blocks
1. $P_5$'in blokları dört ayrıtıdır ve üç iç köşesi kesim köşesidir. İkinci çizgenin blokları iki üçgendir ve ortak köşeleri onun kesim köşesidir.
2. Bir yol: $a, b, c, d$ üzerindeki uçurtma, sonra $d$, $d, e, f, g$ üzerindeki 4-döngü, sonra $f$, $fh$ köprüsü, sonra $h$ ve $h, i, j$ üzerindeki üçgen.
3. $e$ köşesi ve çocuğu $k$, çünkü $\mathrm{low}(k) = 5 = \mathrm{pre}(e)$. Kök $a$'nın yalnızca bir çocuğu vardır.
:::

::: answer chk:kcon-ears
1. $6 - 4 + 1 = 3$ yolu vardır, yani iki kulak: örneğin $1\,2\,3\,1$ döngüsü, $1\,4\,2$ kulağı ve $3\,4$ kulağı.
2. Ortak köşe bir kesim köşesidir. Üçgenlerden biri $P_0$, öbürü kapalı bir kulaktır.
3. $5$, $6$, $8$ ve $9$ köşeleri. $7$ köşesinin derecesi 3'tür.
:::

::: answer chk:kcon-three-connected
1. Evet. Parçalar $a_1, a_2, a_3$ ve $b_1, b_2, b_3$ ise $a_1b_1$ daraltması, $a_2\,b_2\,a_3\,b_3$ 4-döngüsüne komşu bir merkez verir, yani $W_4$ tekerleğini.
2. On ikisinin hepsi. $x, y$ köşeleri, $Q_3$'ün bir eşlemeyle birleşen iki 4-döngü $C$ ve $C'$ olarak ayrılışında $C$ içinde olsun, $z$ de üçüncü bir köşe olsun. $z \in C$ ise $C$'nin kalan son köşesi, tamamı duran $C'$ döngüsündeki bir köşeyle eşleşir. $z \in C'$ ise $C - \{x, y\}$ bir ayrıt, $C' - z$ bir yoldur ve $C - \{x, y\}$'ten çıkan iki eşleme ayrıtından biri $z$'yi içermez. Böylece hiçbir $\{x, y, z\}$ kümesi $Q_3$'ü ayırmaz ve @lem:kcon-bad-contraction uygulanır.
3. $v$'nin dış döngü üzerindeki bir komşusunun komşuları $h$, $v$ ve bir dış döngü köşesi daha olur ve $h$ ile $v$ tek bir köşe olur.
:::

::: answer chk:kcon-menger
1. $000\,100\,110\,111$, $000\,010\,011\,111$ ve $000\,001\,101\,111$.
2. Diğer köşelerden oluşan hiçbir küme komşu köşeleri ayırmaz, çünkü $xy$ ayrıtı, böyle hiçbir kümenin kesişmediği bir yoldur.
3. Örneğin $0\,1\,3$, $0\,2\,4$, $0\,9\,7\,5$ ve $0\,8\,6$.
:::

::: answer chk:kcon-directed
1. $1 \to 2 \to 3 \to 4 \to 1$ döngüsü. @eq:kcon-directed-handshake içindeki iki toplam da $4 = \lvert A(D) \rvert$ eder.
2. İlk yol $s\,a\,b\,t$'dir. Sonraki arama $s$'den $c$ ve $b$'ye gider, $ba$ boyunca $a$'ya döner ve $d$'ye devam eder, ama $t$'ye varmaz. Böylece $X = \{s, a, b, c, d\}$ olur ve yalnızca $bt$ yayı bu kümeden çıkar.
3. En küçük ayrıt kesiminin bir tarafında $0$ köşesi bulunur. En küçük ayırıcı küme $0$'ı içerebilir.
:::

::: answer chk:kcon-mader
1. Burada $\gamma = 4$ ve zengin bir alt çizge $4(n_H - 2)$'den fazla ayrıt ister. Bu sayı $n_H = 4, 5, 6$ için $\binom{n_H}{2}$'yi aşar, $n_H = 7$ için ise $K_7$'yi zorunlu kılar. Böylece $H = K_7$ olur ve bu 6-bağlantılıdır.
2. $n_H \ge 2k + 1$ verir ve $H - v$, $H_1$ ile $H_2$'yi $H$'nin minimalliği için aday yapar. Bu olmasaydı $k \ge 2$ için $K_1$ zengin olurdu, çünkü $0 > \gamma(1 - k)$.
:::

## Alıştırmalar

::: solution exr:kcon-small-values
Listenin sırasıyla: $\kappa = \kappa' = \delta = 2$; $\kappa = \kappa' = \delta = 3$; $\kappa = \kappa' = \delta = 3$; $d$ kesim köşesinden ve $fh$ köprüsünden $\kappa = \kappa' = 1$, ve $\delta = 2$; ve $\kappa = \kappa' = \delta = 4$.
:::

::: solution exr:kcon-blocks-example
Kesim köşeleri $3, 4, 5, 6, 7$'dir ve köprüler $34$, $67$ ve $5\,10$'dur. Bloklar $\{1, 2, 3\}$, $\{3, 4\}$, $\{4, 5, 6\}$, $\{5, 10\}$, $\{6, 7\}$ ve $\{7, 8, 9\}$'dur. Ağaçta $\{4, 5, 6\}$ bloku $4$, $5$ ve $6$ ile birleşir ve bunlar sırasıyla $\{3, 4\}$, $3$, $\{1, 2, 3\}$'e, $\{5, 10\}$'a ve $\{6, 7\}$, $7$, $\{7, 8, 9\}$'a götürür. Yaprak bloklar $\{1, 2, 3\}$, $\{5, 10\}$ ve $\{7, 8, 9\}$'dur.
:::

::: solution exr:kcon-cube-ears
$12 - 8 + 1 = 5$ yolu vardır, örneğin $P_0 = 000\,001\,011\,010\,000$, $P_1 = 000\,100\,101\,001$, $P_2 = 010\,110\,111\,011$, $P_3 = 100\,110$ ve $P_4 = 101\,111$.
:::

::: solution exr:kcon-cube
@thm:kcon-whitney-inequality $\kappa(Q_d) \le d$ verir. $\kappa(Q_d) \ge d$ için $d$ üzerinden tümevarım kullanın, $Q_1 = K_2$ ile. $Q'$ ve $Q''$, $Q_{d-1}$'in iki kopyası olsun ve $S$ en çok $d - 1$ köşe içersin. $S$ iki kopyaya da değiyorsa her biri en çok $d - 2$ köşe kaybeder ve tümevarımla bağlantılı kalır. $S$'ye en çok $d - 1 < 2^{d-1}$ eşleme ayrıtı değer, bu yüzden biri iki parçayı birleştirir. $S$, $Q'$ içindeyse $Q''$ bütündür ve $Q' - S$'nin her köşesi onunla eşleşir.
:::

::: solution exr:kcon-leaf-block
@prop:kcon-blocks-meet ile, kesim köşesi olmayan bir $u$ köşesi, tüm ayrıtlarıyla birlikte tek bir blokta bulunur. Bir yaprak blok, $c$ kesim köşesiyle $cu$ ayrıtı olsaydı $u$'nun derecesi 1 olurdu. Bu yüzden bir yaprak blokun en az üç köşesi vardır ve 2-bağlantılıdır. Kesim köşeleri ağacın yaprakları değildir, bu yüzden ağacın en az iki yaprak bloku vardır. Son kısmı, bir ayrıtla birleşen iki üçgen gösterir.
:::

::: solution exr:kcon-line-graph
$L(G')$'de $x'x$'ten $yy'$'ye bir yol, ardışık ayrıtların bir uç paylaştığı $x'x, e_1, \dots, e_{r-1}, yy'$ dizisidir. Burada $e_1$'in ucu $x$, $e_{r-1}$'in ucu $y$'dir, bu yüzden $e_1, \dots, e_{r-1}$, $G$'de $x$'ten $y$'ye bir yol içerir. Tersine, $G$'de $x$'ten $y$'ye bir yol aynı biçimde $L(G')$'de bir yol verir. Böylece $L(G')$'nin iç ayrık yolları $G$'nin ayrıt ayrık yollarını verir ve bunun karşıtı da geçerlidir. $G$'nin bir ayrıt kümesi, ancak ve ancak $L(G')$'de $x'x$'ten $yy'$'ye giden her yolu keserse $x$'ten $y$'ye giden her yolu keser. $x'x$ ve $yy'$ komşu olmadığından, @thm:kcon-menger teoreminin $L(G')$'deki 2. maddesi, $G$'deki @thm:kcon-menger-edge teoremidir.
:::

::: solution exr:kcon-diameter-two
$\delta = \delta(G)$ olsun, en küçük ayrıt kesimi $[X, \overline{X}]$'in $k < \delta$ ayrıtı olduğunu varsayalım ve $a = \lvert X \rvert$ alalım. $X$'in bir köşesinin $X$ içinde en çok $a - 1$ komşusu vardır, bu yüzden $\overline{X}$ içinde en az $\delta - a + 1$ komşusu vardır. $a \le \delta$ ise kesimin en az $a(\delta - a + 1) \ge \delta$ ayrıtı vardır, çünkü $a(\delta - a + 1) - \delta = (a - 1)(\delta - a) \ge 0$. Böylece $\lvert X \rvert > \delta > k$ olur ve aynı biçimde $\lvert \overline{X} \rvert > k$. Kesimin $k$ ayrıtı her tarafta en çok $k$ köşeye değer. Bu yüzden bir $x \in X$ ve bir $y \in \overline{X}$ köşesinin kesimin karşı tarafında komşusu yoktur ve ortak komşuları da yoktur, bu bir çelişkidir.
:::

::: solution exr:kcon-dirac-sharp
@sec:kcon-separators kısmındaki örnekle $\kappa(K_{k,k+1}) = k$ olur. Bir döngü iki parça arasında dönüşümlü gider, bu yüzden her parçada en çok $k$ köşesi vardır.
:::

::: solution exr:kcon-block-tree
Blok-kesim köşesi çizgesi iki parçalıdır, bu yüzden $r \ge 2$ ve $B_i$ blokları farklıdır; $c_i \in B_i \cap B_{i+1}$ ve $B_{r+1} = B_1$. $H = B_1 \cup \dots \cup B_r$ ve $w \in H$ olsun. $B_i - w$ parçaları bağlantılıdır ve $w = c_i$ olmadıkça ardışık parçalar $c_i$'de buluşur. En çok bir bağı kopuk, bağlantılı parçalardan oluşan bir halka bağlantılıdır, bu yüzden $H - w$ bağlantılıdır. Böylece $H$ bağlantılıdır ve kesim köşesi yoktur. $B_2$'nin en az iki köşesi vardır ve $B_1$ ile yalnızca $c_1$'i paylaşır, bu yüzden $H$, $B_1$'den büyüktür. Bu, $B_1$'in maksimalliğiyle çelişir.
:::

::: solution exr:kcon-closed-ears
@prop:conn-bridge-cycle gereğince bağlantılı bir çizgenin ancak ve ancak her ayrıtı bir döngü üzerindeyse köprüsü yoktur. $H$ köprüsüz bağlantılı bir çizge olsun. $a$'dan $b$'ye bir $P$ kulağının ayrıtları, $P$'nin $H$'de $b$'den $a$'ya bir yolla oluşturduğu döngü üzerindedir ve kapalı kulak bir döngüdür. Böylece kulak ve kapalı kulak eklemek, bir çizgeyi bağlantılı ve köprüsüz tutar.

Tersine, $G$ 2-ayrıt-bağlantılı olsun. Kapalı kulak ayrışımı olan en büyük $H$ alt çizgesini alın; her ayrıt bir döngü üzerinde olduğundan böyle bir alt çizge vardır. $G$'nin $H$'nin iki köşesi arasındaki bir ayrıtı $H$ içindedir. $V(H) \ne V(G)$ ise $u \in H$ ve $v \notin H$ olan bir $uv$ ayrıtı alın. Bu ayrıt köprü değildir, bu yüzden $G - uv$'de $v$'den $u$'ya bir yol vardır. Bu yolu $H$ içindeki ilk $w$ köşesine kadar izleyin. Önüne $uv$ konunca, $w \ne u$ ise bu bir kulak, $w = u$ ise kapalı bir kulaktır. Bu, $H$ seçimiyle çelişir.
:::

::: solution exr:kcon-robbins
$uv$ bir köprü olsun, $u$'dan $v$'ye yönlendirilmiş olsun ve $C$, $G - uv$'nin $v$'yi içeren bileşeni olsun. $C$ ile geri kalan arasındaki tek yay $C$'ye girer, bu yüzden hiçbir yönlü yol $C$'den çıkmaz.

Tersine, @thm:kcon-closed-ears ile bir kapalı kulak ayrışımı alın. $P_0$'ı döngü boyunca yönlendirin ve sonraki her kulağı ya da kapalı kulağı bir uçtan öbürüne yönlü bir yol olarak yönlendirin. $H$ güçlü ve $P$, $a$'dan $b$'ye bir kulak ise, $P$'nin her iç köşesine $a$'dan ulaşılır ve o köşe $P$ boyunca $b$'ye ulaşır. Böylece $H \cup P$ güçlüdür.
:::

::: solution exr:kcon-halin-two
Bir $P_0, \dots, P_k$ kulak ayrışımı alın. $k = 0$ ise $G$ bir döngüdür. $k \ge 1$ ve $P_k$ bir $e$ ayrıtı ise $P_0, \dots, P_{k-1}$, $G - e$ çizgesinin bir kulak ayrışımıdır ve bu çizge 2-bağlantılı olur. Bu yüzden $P_k$'nin bir iç köşesi vardır ve derecesi 2'dir.
:::

::: solution exr:kcon-edge-mader
Seçilen $H$ için $n_H \ge 2$ olur, çünkü $K_1$ koşulu sağlamaz. $H$'nin bir ayrıt kesimi $[X, \overline{X}]$'in en çok $k - 1$ ayrıtı olduğunu varsayalım. $X$ ve $\overline{X}$ ile üretilen alt çizgelerin köşe sayısı $H$'ninkinden azdır, bu yüzden koşulu sağlamazlar. O zaman
$$ m_H \le (k - 1)(\lvert X \rvert - 1) + (k - 1)(\lvert \overline{X} \rvert - 1) + (k - 1) = (k - 1)(n_H - 1) , $$
bu bir çelişkidir. En az $2k - 2$ ortalama derece $m \ge (k - 1)n > (k - 1)(n - 1)$ verir. Bu, @thm:kcon-mader teoremindeki $4k$ değerinin yaklaşık yarısıdır.
:::

::: solution exr:kcon-whitney-sharp
$H_1$ ve $H_2$, $K_{c+1}$'in kopyaları olsun. $H_1$'de $x_1, \dots, x_b$ köşelerini, $H_2$'de $u_1, \dots, u_a$ köşelerini seçin. $i \le a$ için $x_iu_i$ ayrıtlarını ve $a < i \le b$ için $x_iu_a$ ayrıtlarını ekleyin. $b \le c$ olduğundan $H_1$'in en az bir köşesinin derecesi $c$ olarak kalır, bu yüzden $\delta = c$. $\{u_1, \dots, u_a\}$ kümesi ayırır ve $b$ yeni ayrıt bir ayrıt kesimi oluşturur, bu yüzden $\kappa \le a$ ve $\kappa' \le b$. $a$'dan az köşeli bir küme ya da $b \le c$'den az ayrıtlı bir küme, iki kopyayı da bağlantılı bırakır ve $i \le a$ için $x_iu_i$ ayrıtlarından birini ya da yeni ayrıtlardan birini dışarıda bırakır. Böylece $\kappa = a$ ve $\kappa' = b$.
:::

::: solution exr:kcon-fewer-pairs
Komşu olmayan her ikilinin yerel sayısı en az $k$'dir. $S$, $k$ köşeli bir ayırıcı küme olsun ve $i$, $v_i \notin S$ olan en küçük indis olsun, yani $i \le k + 1$. $G - S$'nin başka bir bileşenindeki bir $w$ köşesinin indisi $i$'den büyüktür; $w$, $v_i$'ye komşu değildir ve $\kappa(v_i, w) \le k$.

`Kappa` içinde `best` değişkeni hiçbir zaman $k$'nin altına düşmez. Dış döngüyü `for s := 0; s < n && s <= best; s++` olarak değiştirin; burada `s`, $v_{s+1}$ anlamına gelir. Döngü $s = i - 1$'e ulaşır ve o zaman `best` değeri $k$ olur, bu yüzden $s = k$'den sonra durur. `Local` en çok $(k + 1)n$ kez çalışır.
:::

::: solution exr:kcon-konig-menger
Parçaları $A$ ve $B$ olan iki parçalı bir çizgede $A$-$B$ yolları ayrıtlardır. Ayrık $A$-$B$ yolları bir eşleme oluşturur ve $A$'yı $B$'den ayıran bir küme bir köşe örtüsüdür. Böylece @thm:kcon-menger teoreminin 1. maddesi Kőnig teoremidir.

Hall teoremi için $C$ bir köşe örtüsü ve $S = A \setminus C$ olsun. O zaman $N(S) \subseteq C \cap B$, bu yüzden Hall koşuluyla $\lvert C \rvert \ge \lvert A \rvert - \lvert S \rvert + \lvert N(S) \rvert \ge \lvert A \rvert$. Kőnig teoremi $\lvert A \rvert$ ayrıtlı bir eşleme verir.
:::

::: solution exr:kcon-goring-directed
$D/e$'deki yollardan $D$'deki yollara geçiş bozulur. Yönlü bir yol $v_e$'ye $y$'ye giren bir yayla girip $x$'ten çıkan bir yayla çıkabilir. $D$'de bu yolun $y$'den $x$'e bir yaya ihtiyacı vardır ve böyle bir yay olmayabilir.

$D'$ kurun: her $v$ köşesini $v^{-}$ ve $v^{+}$ olarak $v^{-}v^{+}$ yayıyla bölün ve her $uv$ yayını $u^{+}v^{-}$ yapın. $a \in A$ için $sa^{-}$ yaylarıyla $s$'yi ve $b \in B$ için $b^{+}t$ yaylarıyla $t$'yi ekleyin. $v^{-}$'den çıkan ya da $v^{+}$'ya giren tek yay $v^{-}v^{+}$'dır. Bu yüzden $s$'den $t$'ye yay ayrık yollar ayrık köşe kümelerinden geçer ve $D$'de ayrık yönlü $A$-$B$ yolları verir.

@thm:kcon-menger-directed ile, bu yolların en büyük sayısı kadar yayı olan bir $F$ kümesi $s$'den $t$'ye her yolu keser. $v^{-}v^{+}$ yerine $v$, $u^{+}v^{-}$ yerine $u$, $sa^{-}$ yerine $a$ ve $b^{+}t$ yerine $b$ koyun. $D$'nin yönlü bir $A$-$B$ yolu, $D'$'de $s$'den $t$'ye bir yol verir. Bu yol $F$'nin bir yayını kullanır, bu yüzden bu yayın yerine geçen köşeden geçer. Böylece yeni küme $A$'yı $B$'den ayırır.
:::
