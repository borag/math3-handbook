---
title: Brooks teoremi
source: content/D1-discrete-mathematics/13-colorings-planar/04-brooks-theorem.md
source_hash: "5e0f35d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam çizgeler ve tek uzunlukta döngüler, açgözlü $\chi(G) \le \Delta(G) + 1$ sınırına ulaşır. $\Delta(G) + 1$ renk gerektiren başka çizgeler var mı? R. L. Brooks 1941'de, çizge bağlantılı olduğu sürece böyle çizgelerin olmadığını ispatladı [@brooks1941]. Teoremini ifade edeceğiz, önemli bir özel durumunu ispatlayacağız ve tam ispatı notlarda anılan kitaplara bırakacağız.

## İfade

::: theorem thm:brooks (Brooks teoremi)
$G$ bağlantılı bir çizge olsun. $G$ ne bir tam çizge ne de tek uzunlukta bir döngü ise şu eşitsizlik geçerlidir:
$$ \chi(G) \le \Delta(G) . $$ {#eq:col-brooks}
:::

İki istisnanın ikisine de ihtiyacımız var. $K_n$ için $\Delta = n - 1$ ve $\chi = n$ olur. Tek uzunlukta bir döngü için $\Delta = 2$ ve $\chi = 3$ olur. Teorem, açgözlü sınıra ulaşan bağlantılı çizgelerin yalnızca bunlar olduğunu söyler.

$\Delta \le 2$ için teorem kolaydır: $\Delta \le 1$ olan bağlantılı bir çizge $K_1$ ya da $K_2$'dir, $\Delta = 2$ olan bağlantılı bir çizge ise bir yol ya da bir döngüdür. Yani asıl içerik $\Delta \ge 3$ durumundadır.

## Bir özel durum

Bir köşenin derecesi $\Delta(G)$'den küçükse, açgözlü algoritma için iyi bir sıra bulmak kolaydır. Fikir şudur: bu köşeyi en son boyayın ve diğer her köşeyi, komşularından biri henüz boyanmamışken boyayın.

::: proposition prop:col-brooks-nonregular (Düzenli olmayan çizgeler için Brooks)
$G$, derecesi $\Delta(G)$'den küçük bir $r$ köşesi olan bağlantılı bir çizge olsun. O zaman $\chi(G) \le \Delta(G)$ olur.
:::

::: proof
$\Delta = \Delta(G)$ olsun ve $d(v)$, $v$'den $r$'ye olan uzaklığı göstersin. $G$ bağlantılı olduğu için bu uzaklık sonludur. Köşeleri uzaklığa göre azalan sırayla dizin: $r$'den daha uzak olan bir köşe daha önce gelsin ve $r$ en sona konsun. Açgözlü algoritmayı bu sırayla çalıştırın.

$v \ne r$ olan bir köşe alın. $v$'den $r$'ye giden en kısa yol, $d(u) = d(v) - 1$ olan bir $u$ komşusuna giden bir ayrıtla başlar. Bu $u$, sırada $v$'den sonra gelir, dolayısıyla $v$ boyanırken henüz boyanmamıştır. Böylece $v$'nin en çok $\deg(v) - 1 \le \Delta - 1$ komşusu $v$'den önce boyanmıştır ve açgözlü algoritma $v$'ye en çok $\Delta$ numaralı bir renk verir. $r$ köşesi en son gelir ve $\deg(r) \le \Delta - 1$ komşusu vardır, bu yüzden o da en çok $\Delta$ numaralı bir renk alır.
:::

İspattaki sıra, $r$'den başlayan bir genişlik öncelikli arama ağacının köşelerinin tersten okunmuş hâlidir. Her köşe, ağaçtaki ebeveyni hâlâ boşken boyanır. Bu fikir, tam teoremin ispatının da başlangıcıdır. Düzenli bir çizge için ispat, son köşeyi ve onun iki komşusunu özenle seçer, böylece bu iki komşu aynı rengi alır. O zaman son köşe en çok $\Delta - 1$ renk görür. L. Lovász'a ait bu ispatı [@west2001, Kısım 5.1] ya da [@diestel2017, Kısım 5.2] içinde okuyabilirsiniz.

::: example ex:col-brooks-examples (Brooks teoremi iş başında)
1. Petersen çizgesi bağlantılıdır, 3-düzenlidir, tam çizge değildir ve döngü değildir. Bu yüzden @thm:brooks gereğince $\chi \le 3$ olur. Çizgede bir 5-döngüsü de olduğu için $\chi = 3$ olur.
2. $W_5$ tekerleği bağlantılıdır ve $\Delta = 5$'tir. Dış döngüdeki köşelerin derecesi $3 < 5$'tir. @prop:col-brooks-nonregular, $\chi(W_5) \le 5$ verir. Gerçek değer 4'tür, yani sınır keskin olmak zorunda değildir.
3. $Q_3$ küp çizgesi 3-düzenlidir ve $\chi = 2$'dir. Bu, $\Delta = 3$'ün çok altındadır.
:::

::: pitfall pit:col-brooks-connected (Brooks teoreminin varsayımlarını okuyun)
Teorem bağlantılı çizgeler hakkındadır. İki bileşeni olan, biri üçgen diğeri uzun bir yol olan bir çizgede $\Delta = 2$'dir ve bu çizge 3 renk gerektirir. Bu bir çelişki değildir: üçgen, tam bir bileşendir. Ayrıca istisna, tek uzunlukta bir döngünün kendisidir, böyle bir döngü içeren bir çizge değildir: $W_5$ tekerleği bir 5-döngüsü içerir, yine de teorem ona uygulanır.
:::

::: check chk:col-brooks
1. @thm:brooks, $K_5$ olmayan bağlantılı 4-düzenli bir çizge hakkında ne söyler?
2. @prop:col-brooks-nonregular neden $C_5$ döngüsüne uygulanmaz?
3. $\Delta = 3$ ve $\chi = 4$ olan bağlantılı bir çizge verin.
:::
