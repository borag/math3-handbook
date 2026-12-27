---
title: "Jenerik serbestlik ve açık dönüşümler"
source: content/G13-schemes/11-flat-morphisms/04-flm-generic.md
source_hash: "3c8a7c94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tabanın hemen hemen tamamı iyidir

Bir aile özel noktalarda kötü olabilir. Sıradaki teorem, taban bir tamlık şeması ise kötü noktaların bir öz kapalı alt kümede bulunduğunu söyler.

::: theorem thm:flm-generic-freeness (Jenerik serbestlik) {lean="none: Mathlib has no generic freeness"}
$A$ bir Noether tamlık bölgesi, $B$ sonlu tipli bir $A$-cebiri ve $M$ sonlu üreteçli bir $B$-modülü olsun. O zaman, $M_a$ serbest bir $A_a$-modülü olacak biçimde, sıfırdan farklı bir $a \in A$ vardır.
:::

Bu özelliğe **jenerik serbestlik** (generic freeness) denir. Bir taban sonsuz olabilir ve boş olabilir: $M_a = 0$ için modül, rankı $0$ olan serbest modüldür. $A = k[t]$ ve $M = B = k[t, y]/(ty)$ için $a = t$ alın. O zaman $M_t = k[t, 1/t]$, rankı $1$ olan serbest modüldür.

::: proof
$M_a$, $A_a$ üzerinde serbest ise sıfırdan farklı her $b$ için $M_{ab}$, $A_{ab}$ üzerinde serbesttir. Bunu, sonlu sayıda kez daha küçük bir açık kümeye geçmek için kullanabiliriz.

*Bir tamlık bölgesine indirgeme.* $B$ halkası Noether halkasıdır. @prop:pdec-ass-finite gereğince $M$'nin, bölüm modülleri $\mathfrak{q}_i$ asalları için $B/\mathfrak{q}_i$ olan sonlu bir alt modüller zinciri vardır. $a$, $B/\mathfrak{q}_i$ modülleri için uygun olan elemanların çarpımı olsun. Bir serbest modülün bir serbest modülle genişlemesi parçalanır ve toplam serbesttir. Demek ki $M_a$ serbesttir. Bu yüzden $M = B$ olduğunu ve $B$'nin bir tamlık bölgesi olduğunu varsayabiliriz.

*Tümevarım.* $A \to B$ birebir değilse sıfırdan farklı bir $a$, $B$'de $0$'dır ve $B_a = 0$'dır. $A \subseteq B$ olsun, $K$, $A$'nın kesirler cismi ve $e$, $B$'nin kesirler cisminin $K$ üzerindeki aşkınlık derecesi olsun. $e$ üzerine tümevarım kullanıyoruz ve teoremi, bütün $A'$ Noether tamlık bölgeleri ve $A'$ üzerinde sonlu tipli, derecesi daha küçük olan $B' \supseteq A'$ tamlık bölgeleri için varsayıyoruz.

@lem:mph-generic-structure gereğince $A$'yı bir $A_a$ ile ve $B$'yi $B_a$ ile, $B$ bir $P = A[t_1, \dots, t_n] \subseteq B$ polinom halkası üzerinde sonlu bir cebir olacak biçimde değiştirebiliriz. O zaman $n = e$'dir. $B$'nin kesirler cisminin $P$'ninki üzerinde bir tabanı olan $b_1, \dots, b_r \in B$ elemanları seçin. Bu mümkündür, çünkü birinci cismin her elemanı, $B$'nin bir elemanının $P \setminus 0$'ın bir elemanına oranıdır.
$$ P^r \to B, \qquad (p_i) \mapsto \sum p_ib_i $$
dönüşümü birebirdir. $Q$ onun koçekirdeği olsun. $Q$ sonlu üreteçli bir $P$-modülüdür ve elemanlarının her biri $P$'nin sıfırdan farklı bir elemanı tarafından sıfırlanır. Demek ki $Q$ için bir zincirin $P/\mathfrak{p}_j$ bölüm modüllerinde $\mathfrak{p}_j \neq 0$'dır.

Bir $\mathfrak{p}_j$'yi ele alın. $\mathfrak{p}_j \cap A \neq 0$ ise sıfırdan farklı bir $a \in A$ için $(P/\mathfrak{p}_j)_a = 0$'dır. $\mathfrak{p}_j \cap A = 0$ ise $t_1, \dots, t_e$'nin $P/\mathfrak{p}_j$'deki görüntüleri $K$ üzerinde sıfırdan farklı bir polinomu sağlar. Demek ki $P/\mathfrak{p}_j$'nin $K$ üzerindeki aşkınlık derecesi $e$'den küçüktür ve tümevarım varsayımı uygulanır. $e = 0$ için $P = A$'dır ve yalnızca birinci durum ortaya çıkar. Demek ki sıfırdan farklı öyle bir $a$ vardır ki bütün $(P/\mathfrak{p}_j)_a$'lar $A_a$ üzerinde serbesttir ve o zaman $Q_a$ serbesttir. $0 \to P_a^r \to B_a \to Q_a \to 0$ dizisi parçalanır ve $P_a^r$, $A_a$ üzerinde serbesttir. Demek ki $B_a$ serbesttir.
:::

::: corollary cor:flm-generic-flat (Jenerik düzlük) {lean="none: the proof needs generic freeness, which Mathlib does not have"}
$S$ bir Noether tamlık şeması ve $X \to S$ sonlu tipli bir morfizma olsun. O zaman, $X_V \to V$ düz olacak biçimde, boş olmayan bir $V \subseteq S$ açık kümesi vardır.
:::

::: proof
$S = \operatorname{Spec} A$ alabiliriz. $X$'i sonlu sayıda $\operatorname{Spec} B_i$ afin açık kümesiyle örtün. $(B_i)_{a_i}$, $A_{a_i}$ üzerinde serbest olacak biçimde $a_i \neq 0$ elemanları alın ve $a$ bunların çarpımı olsun. O zaman $V = D(a)$ uygundur.
:::

İndirgenmiş bir taban gerekir. $\varepsilon^2 = 0$ olmak üzere $S = \operatorname{Spec} k[\varepsilon]$ ve $X = \operatorname{Spec} k$ için boş olmayan biricik açık küme $S$'dir ve $k$, $k[\varepsilon]$ üzerinde düz değildir: $(\varepsilon) \to k[\varepsilon]$ kapsamasını $k$ ile tensörlemek $k \to k$ sıfır dönüşümünü verir.

## Düz morfizmalar açıktır

::: theorem thm:flm-open (Düz morfizmalar açıktır)
$S$ bir yerel Noether şeması ve $f : X \to S$, yerel olarak sonlu tipli olan düz bir morfizma olsun. O zaman her $U \subseteq X$ açık kümesi için $f(U)$, $S$'de açıktır.
:::

::: proof
$U$ kümesi, $S$'nin afin açık kümelerinin içine giden afin açık kümelerin bir birleşimidir ve $f(U)$ görüntülerin birleşimidir. $f$'nin bir açık kümeye kısıtlaması düzdür. Demek ki $A$ Noether ve $B$, $A$ üzerinde sonlu tipli olmak üzere, $X = U = \operatorname{Spec} B$ ve $S = \operatorname{Spec} A$ olduğunu varsayabiliriz.

Chevalley teoremi (@thm:mph-chevalley) gereğince $f(X)$ inşa edilebilirdir. Demek ki tümleyeni $Z = S \setminus f(X)$ de inşa edilebilirdir. $Z$'nin özelleşme altında kararlı olduğunu öne sürüyoruz. $\mathfrak{p}_0 \in Z$ ve $\mathfrak{p}_1 \supseteq \mathfrak{p}_0$ olsun. $\mathfrak{p}_1$, $B$'nin bir $\mathfrak{q}_1$ asalının görüntüsü olsaydı, aşağı inme (@thm:flt-going-down) gereğince bir $\mathfrak{q}_0 \subseteq \mathfrak{q}_1$, $\mathfrak{p}_0$'ın üzerinde olurdu. Bu, $\mathfrak{p}_0 \in Z$ ile çelişir. Demek ki $\mathfrak{p}_1 \in Z$'dir. Bir Noether şemasının özelleşme altında kararlı olan inşa edilebilir bir kümesi kapalıdır (@exr:mph-specialization). Demek ki $f(X)$ açıktır.
:::

::: lean thm:flm-open
:::

Noether varsayımı iki kez kullanılır: Chevalley teoreminde ve son adımda. Herhangi bir taban için $f$'nin düz ve yerel olarak sonlu sunumlu olması yeter [@grothendieck1965, Théorème 2.4.6]. Bunu ispatlamıyoruz.

::: example ex:flm-open (Açık ve açık değil)
1. $k = \mathbb{R}$ ve $f$, $(x, y) \mapsto xy$ olsun. Burada teoremi gerçek noktalarda da görebilirsiniz. Orijin çevresindeki $r$ yarıçaplı açık diskin görüntüsü, açık olan $\{ t : \lvert t \rvert < r^2/2 \}$ kümesidir (@fig:flm-open).
2. Patlatmanın $(x, u) \mapsto (x, xu)$ haritası düz değildir. $\mathbb{A}^2_k$'nin görüntüsü orijinden ve $x = 0$ doğrusunun dışındaki noktalardan oluşur. Orijini içerir, ama orijinin hiçbir açık komşuluğunu içermez.
3. $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ morfizması düzdür ve $\{(0)\}$ görüntüsü açık değildir. Morfizma sonlu tipli değildir.
:::

Gerçek resimler yanıltabilir. $\mathbb{R}$ üzerindeki doğrunun $x \mapsto x^2$ morfizması düz ve açıktır, ama gerçek noktaların görüntüsü $t \ge 0$ yarı doğrusudur. $t < 0$ olan noktalar, kalan sınıfı cismi $\mathbb{C}$ olan noktaların görüntüleridir.

::: figure fig:flm-open {fig=g13-flm-open width=0.95}
Solda: $(x, y) \mapsto xy$ dönüşümü bir açık diski bir açık aralığın üzerine gönderir. Sağda: $(x, u) \mapsto (x, xu)$ dönüşümü $\lvert x \rvert, \lvert u \rvert < 1$ açık karesini iki açık üçgenin ve bunların ortak köşesinin üzerine gönderir. Bu görüntü açık değildir.
:::

::: check chk:flm-generic
1. $\mathbb{Z}$-modülü $\mathbb{Z}[x]/(6x^2 - 6x)$ için, @thm:flm-generic-freeness teoremindeki gibi bir $a \neq 0$ bulun. Rank nedir?
2. $A = \mathbb{Z}$ üzerinde $M = \mathbb{Q}$ olsun. $M_a$ bir $a \neq 0$ için serbest midir? Teoremin hangi varsayımı eksiktir?
3. $S$ bağlantılı ve yerel Noether ve $X \neq \varnothing$ olmak üzere, yerel olarak sonlu tipli ve ayrıca kapalı olan düz bir morfizmanın örten olduğunu gösterin.
4. $\operatorname{Spec}\mathbb{Z}[x]/(x^2 + 1) \to \operatorname{Spec}\mathbb{Z}$ açık mıdır?
:::
