---
title: Çözümler
source: content/D3-graph-theory/08-turan/solutions.md
source_hash: "c23c0c8e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tur-mantel
1. $\operatorname{ex}(5, K_3) = \lfloor 25/4 \rfloor = 6$ ve tek ekstremal çizge $K_{2,3}$'tür.
2. $\deg v \le \alpha$ adımında: $N(v)$ kümesi bağımsızdır, çünkü içindeki hiçbir ayrıt $v$ ile bir üçgen kapatmaz.
3. @prop:tur-triangle-count en az $10 \cdot (40 - 36)/18 = 20/9 > 2$ üçgen verir, yani en az üç üçgen vardır.
:::

::: answer chk:tur-turan
1. $t_3(7) = 21 - 3 - 2 \cdot 1 = 16$, parçalar $3, 2, 2$ olduğunda. $t_4(7) = 21 - 3 \cdot 1 = 18$, parçalar $2, 2, 2, 1$ olduğunda.
2. $T_r(n)$ çizgesinin en büyük parçalarından birinden bir köşe çıkarın. Geriye kalan $T_r(n - 1)$'dir ve çıkarılan köşenin $n - \lceil n/r \rceil$ komşusu vardı.
3. $u$, $v$ ile komşuysa $u$, $N(v)$ içindedir ve kendisine bağlanamaz. Ayrıca yeni çizgenin bir kliği hem $u$'yu hem $v$'yi içerebilir ve o zaman $v$, $u$'nun yerini alamaz.
:::

::: answer chk:tur-more-proofs
1. Sınır $\frac{1}{n+1} + \frac{n}{2}$'dir, oysa $\alpha(K_{1,n}) = n$. Dereceler birbirinden çok uzakken sınır zayıftır.
2. $n = rq$ iken her derece $n - q$'dur, bu yüzden sınır $\frac{n}{n - q + 1}$'dir. Parçalar en büyük bağımsız kümelerdir, yani $\alpha = q$ ve sınır en çok $q$'dur.
3. Bir ayrıtın iki ucuna $\frac{1}{2}$ koyun. $\omega(C_5) = 2$ olduğundan @thm:tur-motzkin-straus, en büyük değerin $\frac{1}{4}$ olduğunu söyler.
:::

::: answer chk:tur-stability
1. İspat, $C$'nin kirişi olmadığını ve $w$'den geçen döngünün $C$'den kısa olmadığını kullanır. İkisi de uzunluğu tek sayı olan en kısa döngüyü ister.
2. Petersen çizgesinin çevresi 5'tir, yani üçgeni yoktur ve 5-döngüleri iki parçalı olmadığını gösterir. En küçük derecesi $3 \le 2 \cdot 10/5 = 4$'tür.
3. $C_5 = v_1 \dots v_5$ alın ve $v_1$ ile $v_3$'e bağlı bir $w$ köşesi ekleyin.
:::

::: answer chk:tur-bipartite
1. $\operatorname{ex}(n, K_{1,t}) \le \frac{(t-1)n}{2}$ sonucunu verir. $K_{1,t}$ içermeyen bir çizgede bütün dereceler en çok $t - 1$'dir ve $(t-1)$-düzenli bir çizge sınıra ulaşır.
2. Noktalar $100, 010, 001, 110, 101, 011, 111$'dir. Ayrıtlar şunlardır: $100, 010, 001$ üçgeni, $100$-$011$, $010$-$101$, $001$-$110$ ayrıtları ve $111$'den üç mutlak nokta $110, 101, 011$'e giden ayrıtlar. Toplam dokuz ayrıt.
3. Sıfırdan farklı iki vektör yalnızca biri ötekinin katıysa bağımlıdır ve o zaman aynı noktayı belirtirler.
:::

::: answer chk:tur-erdos-stone
1. $\chi(W_5) = 4$, çünkü 5-döngü üç renk, merkez de dördüncü bir renk ister. Dolayısıyla $\pi(W_5) = \frac{2}{3}$. $Q_3$ iki parçalıdır, yani $\pi(Q_3) = 0$.
2. $\chi(K_{3,3,3}) = 3$, bu yüzden $\operatorname{ex}(n, K_{3,3,3}) = (\frac{1}{2} + o(1)) \frac{n^2}{2}$ ve limit $\frac{1}{4}$'tür.
3. Bir ayrıtı eksik $K_4$'ün bir üçgeni vardır ve $\chi = 3$'tür.
:::

## Alıştırmalar

::: solution exr:tur-small
$n = 1, \dots, 8$ için: $t_2(n) = 0, 1, 2, 4, 6, 9, 12, 16$; $t_3(n) = 0, 1, 3, 5, 8, 12, 16, 21$; $t_4(n) = 0, 1, 3, 6, 9, 13, 18, 24$.
:::

::: solution exr:tur-saturated
$n \ge r$ olduğundan ve parça boyutları en çok 1 farklı olduğundan hiçbir parça boş değildir. Yeni ayrıt, bir parçadaki $u$ ile $v$'yi birleştirsin. Öbür $r - 1$ parçanın her birinden bir köşe alın. $u$ ve $v$ ile birlikte bir $K_{r+1}$ oluştururlar.
:::

::: solution exr:tur-path-caro-wei
İki uç köşenin derecesi 1, öbür $n - 2$ köşenin derecesi 2'dir, bu yüzden sınır $1 + \frac{n-2}{3} = \frac{n+1}{3}$'tür. Oysa $\alpha(P_n) = \lceil n/2 \rceil$. $n = 8$ için sınır 3, $\alpha = 4$'tür.
:::

::: solution exr:tur-triangle-count
Yeni ayrıt $A$ tarafının içindeki $uv$ olsun. Çizgenin geri kalanı iki parçalı olduğundan her üçgen $uv$'yi kullanmak zorundadır. Üçgenin üçüncü köşesi $u$ ile $v$'nin ortak bir komşusudur ve bunlar öbür taraftaki $n/2$ köşedir. @prop:tur-triangle-count $(n^2 + 4)/(3n)$ verir, yaklaşık $n/3$.
:::

::: solution exr:tur-path-p4
$H$, $P_4$ içermeyen bağlantılı bir çizge olsun. $H$'nin bir döngüsü varsa bu döngü bir üçgendir, çünkü daha uzun bir döngü $P_4$ içerir. $H$'nin başka köşesi de yoktur, çünkü üçgene bağlı bir köşe $P_4$ verir. $H$ bir ağaçsa herhangi iki ayrıt bir köşe paylaşır, yani $H$ bir yıldızdır. Demek ki $k$ köşeli bir bileşenin en çok $k$ ayrıtı vardır ve eşitlik yalnızca $K_3$ için olur. Bu yüzden $3 \mid n$ ise $\operatorname{ex}(n, P_4) = n$'dir ve yalnızca ayrık üçgenlerle ulaşılır. Aksi hâlde bir bileşen yıldızdır ve $\operatorname{ex}(n, P_4) = n - 1$'dir, ayrık üçgenlerle ve bir yıldızla ulaşılır.
:::

::: solution exr:tur-mantel-cs
$e(G) \le n^2/4$ içindeki eşitlik, @eq:tur-cs-degrees içinde de eşitliği zorunlu kılar, yani bütün dereceler $2e(G)/n = n/2$'ye eşittir. Ayrıca her $uv$ ayrıtı için $\deg u + \deg v = n$ olur, bu yüzden $N(u)$ ve $N(v)$, $V$'yi $n/2$ boyutlu iki kümeye ayırır. İkisi de bağımsızdır. $x \in N(u)$ köşesinin $N(u)$ içinde komşusu yoktur, yani $N(x) \subseteq N(v)$ ve $|N(x)| = n/2$ olduğundan $N(x) = N(v)$'dir. Aynı şekilde $N(v)$'nin her köşesi $N(u)$'nun hepsiyle komşudur.
:::

::: solution exr:tur-caro-wei-equality
$K_{k_1}, \dots, K_{k_j}$ kliklerinin ayrık birleşimi için iki taraf da $j$'ye eşittir. Karşıt yön için $v$ en küçük dereceli köşe olsun, derecesi $d$ olsun ve $G' = G - N[v]$ alalım, burada $N[v] = N(v) \cup \{v\}$. $N[v]$'nin her köşesinin derecesi en az $d$'dir, yani sınıra en çok $\frac{1}{d+1}$ katar ve bu $d + 1$ köşe birlikte en çok 1 katar. $G'$ içindeki dereceler $G$ içindekilerden büyük değildir. Böylece tümevarımla şunu elde ederiz:
$$ \alpha(G) \ge 1 + \alpha(G') \ge 1 + \sum_{x \in G'} \frac{1}{\deg_{G'} x + 1} \ge \sum_{x \in G} \frac{1}{\deg_G x + 1} . $$
Eşitlik varsa $N[v]$'nin her köşesinin derecesi $d$'dir ve $N(v)$'yi $G'$'ye bağlayan ayrıt yoktur. Demek ki $N[v]$, bütün derecelerin $|N[v]| - 1$ olduğu bir bileşendir, yani bir kliktir. Eşitlik $G'$ için de geçerlidir ve tümevarım ispatı tamamlar.
:::

::: solution exr:tur-turan-unique
$G$, $K_{r+1}$ içermesin, $t_r(n)$ ayrıtı olsun ve $n > r$ olsun. $A$'yı @thm:tur-turan ispatındaki gibi alın. Oradaki bütün eşitsizlikler eşitliktir. Yani $A$ dışındaki her köşe, $A$'nın tek bir köşesi dışındaki bütün köşelerine bağlıdır ve $e(G - A) = t_r(n - r)$'dir. $A = \{a_1, \dots, a_r\}$ olsun ve $Q_i$, $a_i$'ye bağlı olmayan dış köşelerin kümesi olsun. $Q_i$'nin herhangi iki köşesi komşu değildir, yoksa $A \setminus \{a_i\}$ ile birlikte bir $K_{r+1}$ oluştururlar. Yani $G - A$, parçaları $Q_i$ olan tam $r$ parçalı çizgenin bir alt çizgesidir. Bu çizgenin @prop:tur-edge-count gereğince en çok $t_r(n - r)$ ayrıtı vardır, bu yüzden $G - A$ ona eşittir ve $Q_i$'lerin boyutları en çok 1 farklıdır. Böylece $G$, parçaları $Q_i \cup \{a_i\}$ olan tam $r$ parçalı çizgedir ve $T_r(n)$'dir.
:::

::: solution exr:tur-motzkin-straus
$f$, kapalı ve sınırlı $\Delta$ kümesinde süreklidir, yani bir maksimumu vardır. Sıfırdan farklı en az girdiye sahip bir maksimum nokta $x$ alın. Destekteki $u$ ve $v$ köşelerinin komşu olmadığını varsayalım. $-x_u \le s \le x_v$ için $g(s) = f(x + s(e_u - e_v))$ olsun. $f$'nin hiçbir terimi $x_u x_v$, $x_u^2$ ya da $x_v^2$ içermez, bu yüzden $g$, $s$'de doğrusaldır. Aralığın bir ucu $g \ge f(x)$ verir, yani orası bir maksimum noktadır ve bir girdisi daha azdır. Bu bir çelişkidir. Demek ki $K$ desteği, $k \le \omega$ köşeli bir kliktir. O zaman $f(x) = \frac{1}{2}\big(1 - \sum_{v \in K} x_v^2\big)$ olur ve Cauchy-Schwarz $\sum_{v \in K} x_v^2 \ge \frac{1}{k}$ verir. Böylece $f(x) \le \frac{1}{2}(1 - \frac{1}{k}) \le \frac{1}{2}(1 - \frac{1}{\omega})$.
:::

::: solution exr:tur-odd-girth
@thm:tur-andrasfai ispatını, uzunluğu tek sayı olan en kısa döngü $C$ ile izleyin; bu döngünün uzunluğu $\ell \ge 2k + 1 \ge 5$ olsun. Döngünün kirişi yoktur ve $C$ dışındaki her köşenin $C$ üzerinde aynı argümanla en çok iki komşusu vardır. Yani $\sum_{v \in C} \deg v \le 2n$. Ama toplam $\ell \cdot \frac{2n}{2k+1} \ge 2n$'den büyüktür. $C_{2k+1}$ çizgesinin, parçaları $t$ boyutlu olan şişirilmesinde uzunluğu tek sayı olan en kısa döngünün uzunluğu $2k + 1$'dir ve her derece $2t = \frac{2n}{2k+1}$'dir.
:::

::: solution exr:tur-polarity
$x \cdot z = 0$ olan $z$'ler 2 boyutlu bir alt uzay oluşturur, sıfırdan farklı $p^2 - 1$ vektörü vardır, yani $p + 1$ nokta oluşturur. $x$'in komşuları, $x$'in kendisi dışındaki bu noktalardır. Dolayısıyla $x$ mutlaksa $\deg x = p$, değilse $p + 1$'dir. $x_1^2 + x_2^2 + x_3^2 = 0$ denkleminin sıfırdan farklı $p^2 - 1$ çözümü vardır ve bunlar $p + 1$ nokta oluşturur. Yani $p + 1$ mutlak nokta vardır ve şu eşitlik geçerlidir:
$$ 2 e(\operatorname{ER}_p) = (p + 1)\, p + p^2 (p + 1) = p (p + 1)^2 . $$
:::

::: solution exr:tur-reiman
$\sum_v \binom{\deg v}{2}$ toplamı, ortak komşusu $v$ olan $\{a, b\}$ ikililerini, böyle her $v$ için bir kez sayar. $C_4$ yoksa bir ikilinin en çok bir ortak komşusu vardır, bu yüzden toplam en çok $\binom{n}{2}$'dir. @eq:tur-cs-degrees gereğince $\sum_v (\deg v)^2 \ge 4m^2/n$, dolayısıyla $4m^2/n - 2m \le n(n-1)$. $m$ için bu ikinci dereceden eşitsizlik $m \le \frac{n}{4}(1 + \sqrt{4n - 3})$ verir. $n = p^2 + p + 1$ için $4n - 3 = (2p + 1)^2$'dir, yani sınır $\frac{1}{2}(p+1)(p^2 + p + 1)$'dir. $\operatorname{ER}_p$ çizgesi sınırın yalnızca $\frac{p+1}{2}$ altında kalır.
:::

::: solution exr:tur-erdos-stone-paper
Makale, boyutu $n$'nin yinelenen logaritması gibi büyüyen parçalar bulur. $r$ üzerindeki tümevarımı, büyük bir tam $r$ parçalı çizge alır ve onun bütün parçalarının büyük kısımlarına bağlı çok sayıda köşe arar. Sonraki çalışmalar boyutu $\log n$ mertebesine çıkardı.
:::

::: solution exr:tur-andrasfai-paper
Teorem, @rem:tur-andrasfai-general içindeki teoremdir. Keskin çizgeler, $C_5$'in, parçaları $a$ boyutlu olan bir şişirilmesini, her birinin boyutu $3a$ olan $r - 2$ parçalı bir Turán çizgesine bağlar.
:::

::: solution exr:tur-motzkin-straus-paper
Makale Turán teoremini @sec:tur-more-proofs içindeki gibi türetir. Maksimuma, desteği klik olmayan noktalarda da ulaşılabilir. $a b c$ yolu için her $(s, \frac{1}{2}, \frac{1}{2} - s)$ noktası $f = \frac{1}{4}$ verir.
:::

::: solution exr:tur-kst-paper
$K_{s,t}$ içermeyen, $n$ köşeli bir $G$ çizgesinin komşuluk matrisinde 1'lerden oluşan $s \times t$ boyutunda bir blok yoktur. Köşegen 0 olduğundan böyle bir bloğun satır ve sütun kümeleri ayrık olurdu, yani bir $K_{s,t}$ verirdi. Matrisin $2e(G)$ tane 1'i vardır ve makalenin sütunlar üzerinden @thm:tur-kst sayımıyla ispatlanan sınırı teoremi verir.
:::
