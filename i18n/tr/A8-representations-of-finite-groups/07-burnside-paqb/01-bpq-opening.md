---
title: "Mertebeler hakkında bir teorem"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/01-bpq-opening.md
source_hash: "eb4b8ede"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir grup, her biri bir sonrakinde normal olan ve bölüm grupları değişmeli olan bir alt gruplar zinciri varsa çözülebilirdir (A3, @def:solv-solvable). Çözülebilir bir basit grup, mertebesi asal olan devirli bir gruptur (A3, @lem:solv-simple). Demek ki $A_5$ basit grubu çözülebilir değildir. Değişmeli olmayan bir basit grubun mertebesi hangi sayılar olabilir? Bu kısım Burnside'ın yanıtını ve ispatının planını verir.

Bölüm boyunca $G$ sonlu bir gruptur ve karakterler, $\mathbb{C}$ üzerinde sonlu boyutlu temsillerin karakterleridir.

## İki asal yetmez

$p$ ve $q$ asalları için, mertebesi $p^a$ olan bir grup nilpotenttir, dolayısıyla çözülebilirdir (A3, @prop:solv-p-group-nilpotent ve @prop:solv-nilpotent-solvable). A3 ayrıca, mertebesi $pq$ ve $p^2q$ olan grupların çözülebilir olduğunu sayarak ispatladı (A3, @cor:solv-pq). İki asalın genel durumu Sylow sayımlarıyla çözülmez. Bunu Burnside teoremi sonuca bağlar: $p$ ve $q$ asalları için, mertebesi $p^aq^b$ olan her grup çözülebilirdir. A3 onu @thm:solv-burnside olarak ifade etti, Kısım 7.5 ise @thm:bpq-burnside olarak ispatlar.

@lem:solv-simple ile birlikte teorem, değişmeli olmayan bir basit grubun mertebesinin en az üç farklı asal çarpanı olduğunu söyler. Bu sınır iyileştirilemez, çünkü $A_5$'in mertebesi $2^2 \cdot 3 \cdot 5$'tir. @fig:bpq-orders teoremin kaç mertebeyi kapsadığını gösterir.

::: figure fig:bpq-orders {fig=a8-bpq-orders width=0.95}
$1$'den $1000$'e kadar olan sayılar, her birinde $40$ sayı bulunan $25$ satırda. Gölgeli bir hücre, en çok iki farklı asal çarpanı olan bir $p^aq^b$ sayısıdır ve bunlardan $702$ tane vardır. Mertebesi böyle bir sayı olan her grup çözülebilirdir. $298$ beyaz hücredeki sayıların üç ya da daha fazla asal çarpanı vardır. Değişmeli olmayan basit grupların beş mertebesi, $60$, $168$, $360$, $504$ ve $660$, işaretlenmiştir.
:::

## İspatın planı

$a, b \ge 1$ olmak üzere $|G| = p^aq^b$ olsun. İspatın bir adımı grup teorisinden, bir adımı karakterlerden gelir.

1. $Q$ bir Sylow $q$-alt grubu olsun ve $g \ne 1$, $Q$'nun merkezinde bulunsun. $C_G(g)$ merkezleyeni $Q$'yu içerir, dolayısıyla $g$'nin sınıfının büyüklüğü $p^a$'yı böler.
2. Büyüklüğü $p^k > 1$ olan bir sınıfı bulunan bir grup basit değildir (@thm:bpq-prime-power-class).

2\. adım, @thm:ctab-column-orthogonality teoremindeki sütun ortogonalliğinden başlar. $g \ne 1$ için bu, şunu verir:
$$ \sum_{\chi \in \operatorname{Irr}(G)} \chi(1)\chi(g) = 0 . $$
Aşikâr karakterin katkısı $1$'dir. $p \nmid \chi(1)$ olan öteki terimler sıfır olursa $-1/p$, $\frac{\chi(1)}{p}\chi(g)$ sayılarının bir toplamıdır. Sol taraf bir kesirdir. Sağ taraf daha geniş bir anlamda bir tam sayıdır ve çelişki budur. Argümanı iki araç kesinleştirir.

1. Bütün karakter değerlerini içeren ve $\mathbb{Q}$ ile kesişimi yalnızca $\mathbb{Z}$ olan bir sayılar halkası. Bunlar Kısım 7.2'nin cebirsel tam sayılarıdır.
2. $\chi(g)$'nin sıfır olması için bir neden. $|C|$ ile $\chi(1)$ aralarında asal ise $\chi(g) = 0$ ya da $|\chi(g)| = \chi(1)$ olur. Bu, Kısım 7.4'teki Burnside'ın sınıf lemmasıdır.

$S_4$'ün tablosu bu toplamı iş başında gösterir. $(1\ 2\ 3)$'ün sınıfında $8 = 2^3$ eleman vardır ve dereceler $1, 1, 2, 3, 3$'tür. Derecesi $3$ olan karakterler $(1\ 2\ 3)$'te sıfırdır ve toplam $1 + 1 + 2 \cdot (-1) + 0 + 0 = 0$'dır. Burada işaret karakteri için $|\operatorname{sgn}(g)| = 1 = \operatorname{sgn}(1)$ olur ve bunun nedeni, $S_4$'ün $A_4$ normal alt grubunun bulunmasıdır.

::: check chk:bpq-opening
1. $60$'ın altındaki hangi mertebelerin üç farklı asal çarpanı vardır?
2. $S_4$'te $(1\ 2)(3\ 4)$'ün sınıfında $3$ eleman vardır. $\sum_\chi \chi(1)\chi(g) = 0$ sütun toplamını orada kontrol edin. $3 \nmid \chi(1)$ olan hangi $\chi$ karakterleri için $|\chi(g)| = \chi(1)$ olur?
3. $a \ge 2$ olmak üzere mertebesi $p^a$ olan bir grubun basit olmadığını, merkezi kullanarak gösterin.
:::
