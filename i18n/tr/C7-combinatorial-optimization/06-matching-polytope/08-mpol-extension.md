---
title: "Daha çok bilinmeyenle daha az eşitsizlik"
source: content/C7-combinatorial-optimization/06-matching-polytope/08-mpol-extension.md
source_hash: "daf2dabd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\lvert x_1 \rvert + \dots + \lvert x_{10} \rvert \le 1$ koşulu kaç eşitsizlik gerektirir? Yalnızca on bilinmeyenle, $\pm x_1 \pm \dots \pm x_{10} \le 1$ içindeki işaretlerin her seçimi için bir tane gerekir. Bunlar $2^{10} = 1024$ tanedir ve her biri bir fasettir. Şimdi daha çok bilinmeyene izin verin. $p_i, q_i \ge 0$ ve $\sum_i (p_i + q_i) = 1$ olmak üzere $x_i = p_i - q_i$ yazın. Politopun her noktası bu biçimdedir ve bu biçimdeki her nokta politoptadır. Demek ki 20 eşitsizlik ve birkaç denklem yeter.

Politop, boyutu daha yüksek bir uzaydaki bir cismin gölgesidir ve gölgenin cisimden çok daha fazla faseti vardır. Mükemmel eşleme politopu da küçük bir şeyin gölgesi olabilir mi?

## Genişletme karmaşıklığı

::: definition def:mpol-extension-complexity (Genişletilmiş formülasyon, genişletme karmaşıklığı) {lean="none: not in Mathlib"}
$P \subseteq \mathbb{R}^d$ bir politop olsun. $P$'nin bir **genişletilmiş formülasyon**u (extended formulation), $x \in \mathbb{R}^d$ ve $y \in \mathbb{R}^k$ bilinmeyenleri olan öyle bir
$$ Cx + Dy = e, \qquad Fx + Gy \le h $$ {#eq:mpol-extended-system}
sistemidir ki $P$, bir $y$'nin $x$ ile birlikte sistemi çözdüğü bütün $x$'lerin kümesidir. *Büyüklüğü*, eşitsizliklerinin sayısıdır. $P$'nin bir genişletilmiş formülasyonunun en küçük büyüklüğüne $P$'nin **genişletme karmaşıklığı** (extension complexity) denir ve $\operatorname{xc}(P)$ ile gösterilir.
:::

$P$'nin fasetleri, afin örtüsünün denklemleriyle birlikte, hiç $y$ içermeyen bir genişletilmiş formülasyondur. Bir karışımın ağırlıkları da öyledir: $v_1, \dots, v_q$, $P$'nin köşeleriyse $x = \sum_j \lambda_j v_j$, $\sum_j \lambda_j = 1$ ve $\lambda \ge 0$ alın. Demek ki $\operatorname{xc}(P)$ en çok fasetlerin sayısı ve en çok köşelerin sayısı kadardır.

## Gevşekliklerin tablosu

$P = \{x : Ax \le b\}$, $A$'nın satırları $a_1, \dots, a_p$ olan bir politop olsun ve $P$ aynı zamanda $v_1, \dots, v_q$ noktalarının örtüsü olsun. *Gevşeklik matrisi* $S$'nin elemanları $S_{ij} = b_i - a_i v_j \ge 0$'dır. Bunlar, $v_j$ noktasının $i$ numaralı satırdaki eşitlikten ne kadar uzak olduğunu söyler. *Negatif olmayan rank* $\operatorname{rk}_+(S)$, $r$ sütunlu $T$ ve $r$ satırlı $W$ negatif olmayan matrisleriyle $S = TW$ olan en küçük $r$'dir. $T$'nin bir sütunu ile $W$'nin aynı numaralı satırının çarpımı, rankı 1 olan bir matristir. Demek ki $\operatorname{rk}_+(S)$ aynı zamanda, toplamı $S$ olan, rankı 1 olan negatif olmayan matrislerin en küçük sayısıdır.

::: theorem thm:mpol-yannakakis (Yannakakis) {lean="none: not in Mathlib; one example is checked by the Go tests"}
$P = \{x : Ax \le b\}$, $q \ge 1$ olmak üzere $v_1, \dots, v_q$'nun örtüsü olsun ve $Ax \le b$'nin her satırı $P$'nin bir noktasında sıkı olsun. O zaman $\operatorname{xc}(P) = \operatorname{rk}_+(S)$'dir.
:::

::: proof
*Bir çarpanlara ayrılıştan bir formülasyona.* $r = \operatorname{rk}_+(S)$ ile $S = TW$ olsun. $r$ eşitsizliği olan
$$ Ax + Ty = b, \qquad y \ge 0 $$ {#eq:mpol-factor-system}
sistemine bakın. $(x, y)$ bir çözümse $Ax = b - Ty \le b$'dir, bu yüzden $x \in P$'dir. $v_j$ noktası için $y$, $W$'nin $j$ numaralı sütunu olsun. O zaman $Ty$, $S$'nin $j$ numaralı sütunudur ve bu $b - Av_j$'dir. Demek ki $(v_j, y)$ bir çözümdür. Bir çözüme ait olan bütün $x$'lerin kümesi dışbükeydir, her $v_j$'yi içerir ve $P$'nin içindedir. Demek ki bu küme $P$'dir ve $\operatorname{xc}(P) \le r$'dir.

*Bir formülasyondan bir çarpanlara ayrılışa.* @eq:mpol-extended-system, $P$'nin $r$ eşitsizlikli bir genişletilmiş formülasyonu olsun. $a_i x \le b_i$ eşitsizliği onun her $(x, y)$ çözümü için geçerlidir. @cor:pldy-valid gereğince bu eşitsizlik sistemin bir bileşimidir: öyle bir $t_i \ge 0$ satırı ve işaretleri serbest olan bir $u_i$ satırı vardır ki
$$ u_i C + t_i F = a_i, \qquad u_i D + t_i G = 0, \qquad u_i e + t_i h \le b_i . $$
$i$ numaralı satırın sıkı olduğu bir $x \in P$ noktası için bir $(x, y)$ çözümü alın. O zaman $b_i = a_i x = u_i (Cx + Dy) + t_i (Fx + Gy) \le u_i e + t_i h$'dir. Demek ki yukarıdaki son eşitsizlik bir eşitliktir.

Her $j$ için $(v_j, y_j)$ bir çözüm olacak biçimde $y_j$ seçin ve $w_j = h - F v_j - G y_j \ge 0$ koyun. O zaman
$$ t_i w_j = t_i h - (a_i - u_i C) v_j + u_i D y_j = t_i h + u_i e - a_i v_j = b_i - a_i v_j = S_{ij} . $$
Demek ki $S$, satırları $t_i$ olan matris ile sütunları $w_j$ olan matrisin çarpımıdır. İkisi de negatif olmayan matristir ve $r$ aralarındaki sayıdır. O hâlde $\operatorname{rk}_+(S) \le \operatorname{xc}(P)$'dir.
:::

Teoremin sol tarafı sisteme ve noktalara bağlı değildir. Demek ki bir yerde sıkı olan daha çok geçerli satır ya da $P$'nin daha çok noktası, negatif olmayan rankı değiştirmez.

::: pitfall pit:mpol-loose-row (Hiçbir zaman sıkı olmayan bir satır)
$\mathbb{R}^1$'deki $P = \{0\}$ noktasını $x \le 0$, $-x \le 0$ ve $x \le 1$ ile betimleyin. Üçüncü satır hiçbir zaman sıkı değildir. Gevşeklik matrisinin, elemanları 0, 0, 1 olan bir sütunu vardır ve negatif olmayan rankı 1'dir. Ama $x = 0$ denklemi $P$'yi hiçbir eşitsizlik olmadan betimler, bu yüzden $\operatorname{xc}(P) = 0$'dır.
:::

## Beş eşitsizlikle bir altıgen

Bir düzgün altıgenin köşelerini $0, \dots, 5$ diye numaralayın. $i$ numaralı kenar $i$ ve $i + 1$ köşelerini birleştirsin ve birimi, sonraki iki köşenin ona uzaklığı 1 olacak biçimde seçin. Karşıdaki iki köşenin uzaklığı 2'dir. Demek ki $S$'nin ilk satırı $(0, 0, 1, 2, 2, 1)$'dir ve sonraki her satır bir yer kaydırılmıştır. $S$, rankı 1 olan altıdan az negatif olmayan matrisin toplamı mıdır?

```go file=examples/C7/matchpoly/hexagon.go region=hexagon
w = [][]int{ // the five sides of the roof, at the corners 0 to 5
    {0, 1, 0, 0, 1, 0}, // the bottom
    {0, 0, 1, 1, 0, 0}, // the two slopes
    {1, 0, 0, 0, 0, 1},
    {0, 0, 0, 1, 2, 1}, // the two triangles
    {1, 2, 1, 0, 0, 0},
}
t = [][]int{ // each side of the hexagon as a sum of sides of the roof
    {0, 1, 0, 1, 0},
    {0, 0, 1, 1, 0},
    {1, 0, 2, 0, 0},
    {0, 0, 1, 0, 1},
    {0, 1, 0, 0, 1},
    {1, 2, 0, 0, 0},
}
```

`t` ve `w` matrislerinin çarpımı $S$'dir. İlk satır için bunu elle kontrol edin: $(0, 0, 1, 1, 0, 0) + (0, 0, 0, 1, 2, 1) = (0, 0, 1, 2, 2, 1)$. Teorem gereğince beş eşitsizlik yeter. Hangi cismi betimlerler? Altıgeni, $\lvert s \rvert \le 1$ ve $\lvert s \rvert + \lvert t \rvert \le 2$ olan $(s, t)$ koordinatlarına uzatın ve şunu alın:
$$ z \ge 0, \qquad z \le 1 - s, \qquad z \le 1 + s, \qquad t \le 1 + z, \qquad -t \le 1 + z . $$ {#eq:mpol-roof}
Bu, @fig:mpol-extension içindeki gibi, bir dikdörtgenin üzerindeki bir çatıdır. Verilen $s$ için en büyük $z$, $1 - \lvert s \rvert$'dir ve bu, $\lvert t \rvert \le 2 - \lvert s \rvert$ olan bütün $t$'lere izin verir. Demek ki çatının $s$ ve $t$ düzlemindeki gölgesi altıgendir.

::: figure fig:mpol-extension {fig=c7-mpol-extension width=0.8}
Beş yüzlü bir cismin gölgesi olarak bir altıgen. Cisim bir çatıdır: altta bir dikdörtgen, mahyada buluşan iki eğimli yüz ve dışa doğru yatan iki üçgen. Noktalı çizgiler çatının köşelerinden gölgenin köşelerine gider.
:::

Dört eşitsizlik yetmez. Yetseydi $S$ matrisinin $r \le 4$ olan bir çarpanlara ayrılışı olurdu. $r$'yi en küçük seçin; böylece $T$'nin hiçbir sütunu sıfır olmaz. O zaman @eq:mpol-factor-system çözümleri sınırlı bir $Q$ kümesi oluşturur. Çünkü $Q$ bir $(d, g) \ne 0$ yönünde sınırsızsa $g \ge 0$ ve $Ad = -Tg \le 0$'dır. $P$ sınırlı olduğundan $d = 0$'dır ve o zaman $Tg = 0$, $g = 0$ verir. Demek ki $Q$, denklemlerden başka en çok dört eşitsizliği olan bir politoptur. Boyutu 2 olan ve en çok dört kenarı olan bir politopun en çok dört köşesi vardır. Boyut 3 ise her köşe, en çok dört düzlemin üçünün üzerindedir ve bu, dört seçim bırakır. Boyut 4 ya da daha büyükse yalnızca bir köşe olurdu. Ama altıgenin her köşesi $Q$'nun bir köşesinin görüntüsüdür ve altı tane vardır. Demek ki bir düzgün altıgenin genişletme karmaşıklığı 5'tir.

## Küçük ve büyük gölgeler

Bu kitabın politopları için ne biliniyor?

- *Kapsayan ağaçlar.* @thm:spst-tree-polytope sisteminin her köşe kümesi için bir eşitsizliği vardır. Kipp Martin $O(n^3)$ eşitsizlikli bir genişletilmiş formülasyon buldu [@martin1991]. Bu, @exr:mpol-tree-extension alıştırmasıdır.
- *Mükemmel eşlemeler.* Thomas Rothvoss, çift $n$ için $\operatorname{xc}(\operatorname{PM}(K_n)) = 2^{\Omega(n)}$ olduğunu ispatladı [@rothvoss2017]. Demek ki hiçbir küçük doğrusal programın gölgesi mükemmel eşlemeler değildir.
- *Turlar ve kesimler.* Fiorini, Massar, Pokutta, Tiwary ve de Wolf iki sınır ispatladı [@fiorini2015]. $K_n$'nin bütün kesimlerinin örtüsünün genişletme karmaşıklığı $2^{\Omega(n)}$'dir ve $n$ şehirden geçen bütün turların örtüsününki en az $2^{\Omega(\sqrt n)}$'dir. Rothvoss'un çalışması turlar için de $2^{\Omega(n)}$ verir.

Bu üç alt sınırı ispatsız veriyoruz ve hiçbir yerde kullanmıyoruz. Eşlemeler için hızlı bir algoritma vardır ve ihlal edilen eşitsizlikler için hızlı bir arama vardır. Demek ki $\operatorname{xc}$ için bir alt sınır, bir problemin gerektirdiği süre hakkında hiçbir şey söylemez. Yalnızca bir yöntemi dışlar: gölgesi $\operatorname{PM}(K_n)$ olan, polinom büyüklüğünde tek bir doğrusal program.

::: check chk:mpol-extension
1. Her köşenin karşı kenara uzaklığının 1 olduğu bir üçgenin gevşeklik matrisini yazın. Negatif olmayan rankı nedir?
2. $\operatorname{PM}(K_6)$'nın 25 faseti var. Daha az eşitsizliği olan bir genişletilmiş formülasyon bulun.
3. $\mathbb{R}^3$'teki bir küpün genişletme karmaşıklığı en çok kaçtır? $x_1 \ge 0$ ve $x_1 \le 1$ satırları için gevşeklik matrisi neye benzer?
4. @eq:mpol-roof içinde $(1, 1)$ köşesinin üzerinde hangi $(s, t, z)$ noktası bulunur? $(0, 2)$ köşesinin üzerinde hangisi?
:::
