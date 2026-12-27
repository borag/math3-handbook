---
title: Zaman hiyerarşisi teoremi
source: content/D14-computational-complexity/01-time-hierarchy/05-tihi-hierarchy.md
source_hash: "e5737195"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:tihi-diagonal içindeki gibi, her $M_i$ makinesi için bir satırı ve her kelime için bir sütunu olan bir tablo alın. Tablonun elemanı, makinenin kelimeyi kabul edip etmediğini söyler. Köşegenin her elemanını değiştirirsek $\{ w : M_w \text{ şunu kabul etmez: } w \}$ kümesini elde ederiz ve bu küme her satırdan farklıdır.

::: figure fig:tihi-diagonal {fig=d14-tihi-diagonal width=0.8}
Örnek olarak, beş makine ve kodları için tablonun bir köşesi. Dolu bir kare “kabul eder”, boş bir kare “kabul etmez” demektir. Çerçeveler köşegeni işaretler ve alttaki satırda karşıt elemanlar vardır.
:::

Bu küme hiç karar verilebilir değildir. Zaman üzerine bir teorem için köşegen makinesi her makineyi bir saatle çalıştırır ve yalnızca cevap zamanında gelirse karşıt cevabı verir.

::: theorem thm:tihi-time-hierarchy (Zaman hiyerarşisi) {lean="none: Mathlib has no time classes"}
$f, g \colon \mathbb{N} \to \mathbb{N}$ fonksiyonları için $f(n) \geq n + 1$ olsun. $g$ zaman kurulabilir olsun ve $f(n) \log f(n) = o(g(n))$ olsun. O zaman $\mathrm{DTIME}(f) \subsetneq \mathrm{DTIME}(g)$ olur. Buna [[time-hierarchy-theorem|**zaman hiyerarşisi teoremi**]] (time hierarchy theorem) denir.
:::

::: proof
Kapsama doğrudur, çünkü $f(n) = O(g(n))$ olur. $O(g(n))$ zamanda çalışan ve bir $B \notin \mathrm{DTIME}(f)$ kümesine karar veren bir $D$ makinesi kurarız.

*Makine.* Uzunluğu $n$ olan bir $w$ girdisinde $D$ makinesi, $\langle w, w \rangle$ ikilisini $O(n)$ adımda bir çalışma şeridine yazar. Girdi şeridinin yerine bu şeridi kullanarak @cor:tihi-universal içindeki $U$ evrensel makinesini, @lem:tihi-clock içindeki saatle, en çok $g(n)$ adım çalıştırır. $U$ durmuş ve reddetmişse $D$ makinesi $w$'yi kabul eder. $U$ kabul etmişse ya da saatin süresi dolmuşsa $D$ makinesi $w$'yi reddeder. Demek ki $D$ her girdide $O(g(n))$ adım içinde durur ve karar verdiği $B$ kümesi $\mathrm{DTIME}(g)$ içindedir.

*Hiçbir hızlı makine $B$'ye karar vermez.* Bir $M$ makinesinin $B$'ye en çok $c_0 \, f(n)$ adımda karar verdiğini varsayalım; burada $c_0 \geq 1$ olsun. $u$ bu makinenin betimlemesi olsun. Her $j \geq 0$ için $w = u10^j$ kelimesi $M$'nin bir kodudur ve uzunluğu $n = |u| + 1 + j$ olur. @eq:tihi-universal-cost gereğince $U$ makinesi $\langle w, w \rangle$ üzerinde, $M$'nin $w$ üzerindeki cevabıyla durur ve bunun için gereken adım sayısı en çok şudur:
$$ c \, n + c_u \bigl( 1 + c_0 f(n) \log (c_0 f(n)) \bigr) \leq C \, f(n) \log f(n) $$
Bu, bütün büyük $n$ değerleri için böyledir. $C$ sabiti $u$'ya ve $c_0$'a bağlıdır ama $j$'ye bağlı değildir. $f(n) \log f(n) = o(g(n))$ olduğundan, sağ tarafın $g(n)$'den küçük olduğu bir $j$ vardır. Bu $j$ için saatin süresi dolmaz, dolayısıyla $D$ makinesi $w$'yi ancak ve ancak $M$ makinesi $w$'yi reddediyorsa kabul eder. Ama $D$ ve $M$ aynı $B$ kümesine karar verir; bu bir çelişkidir.
:::

Seçimlerin sırası önemlidir. Önce $M$ makinesi ile $c_u$ ve $c_0$ sabitleri gelir. Ondan sonra aynı makinenin uzun bir kodunu alırız. Yalnızca bir kod olsaydı saat fazla kısa kalabilirdi.

::: example ex:tihi-own-code (Köşegen makinesi kendi kodu üzerinde)
$D$ de bir makinedir, dolayısıyla kendisinin de $w = u10^j$ kodları vardır. $D$ böyle bir kelimede ne yapar? $U$ makinesi $D$'yi $w$ üzerinde benzetmeye başlar. $U$ saatin süresi içinde bir cevapla bitirseydi $D$ makinesi $w$ üzerinde karşıt cevabı verirdi. Ama $U$, $D$'nin $w$ üzerinde verdiği cevabı verir. Demek ki saatin süresi her $j$ için dolar ve $D$ kendi kodlarının hepsini reddeder. Nedeni basittir: $D$, $U$'yu çalıştırmak için yaklaşık $g(n)$ adım harcar, bu yüzden $U$'nun $D$'yi benzetmek için $g(n)$ adımdan fazlasına ihtiyacı vardır.
:::

Örneğin son sınırı kurulabilir bir sınıra yuvarlarsak $\mathrm{DTIME}(n^2) \neq \mathrm{DTIME}(n^{2.01})$ olur. Demek ki $\mathrm{P}$ içinde en büyük üs yoktur (@exr:tihi-p-not-fixed).

## P ve EXP

::: definition def:tihi-exp (Üstel zaman) {lean="none: Mathlib has no time classes"}
$$ \mathrm{E} = \bigcup_{c \geq 1} \mathrm{DTIME}(2^{cn}) , \qquad \mathrm{EXP} = \bigcup_{k \geq 1} \mathrm{DTIME}(2^{n^k}) . $$
Bir $p$ polinomu için bir makinenin $2^{p(n)}$ zamanda karar verdiği kümelerin sınıfına [[complexity-class-exp|**EXP sınıfı**]] (class EXP) denir.
:::

$\mathrm{E}$ sınıfı $\mathrm{EXP}$ sınıfından küçüktür (@exr:tihi-e-exp). $\mathrm{EXP}$ polinom zamanda indirgemeler altında kapalıdır, çünkü $p$ ve $q$ polinomları için $2^{q(p(n))}$ yine bu biçimde bir sınırdır. Ama $\mathrm{E}$ kapalı değildir (@exr:tihi-e-not-closed).

::: corollary cor:tihi-p-exp (P, EXP değildir) {lean="none: Mathlib has no time classes"}
$\mathrm{P} \subsetneq \mathrm{EXP}$.
:::

::: proof
$\mathrm{P} \subseteq \mathrm{DTIME}(2^n)$ olur. $4^n = 2^n \cdot 2^n$ fonksiyonu @prop:tihi-constructible gereğince zaman kurulabilirdir ve $2^n \log 2^n = n \, 2^n = o(4^n)$ olur. @thm:tihi-time-hierarchy gereğince $\mathrm{DTIME}(4^n)$ içinde olan ama $\mathrm{DTIME}(2^n)$ içinde olmayan bir küme vardır. Bu küme $\mathrm{EXP}$ içindedir ve $\mathrm{P}$ içinde değildir.
:::

İspattaki $B$ kümesi yapay görünür. Ama doğal bir soru da o kadar zordur: bir makine, ikili tabanda yazılmış verilen bir süre içinde kabul eder mi? $K \in \mathrm{EXP}$ ise ve her $A \in \mathrm{EXP}$ için $A \le_p K$ ise $K$ kümesine $\mathrm{EXP}$ *için tam* ya da EXP-tam denir.

::: proposition prop:tihi-exp-complete (EXP-tam bir küme) {lean="none: Mathlib has no time classes"}
Şu küme
$$ K_{\mathrm{EXP}} = \{ \langle \langle \alpha, x \rangle, \operatorname{bin}(t) \rangle : M_\alpha \text{ şunu kabul eder: } x \text{, süre en çok } t \text{ adım} \} $$
EXP-tamdır ve $\mathrm{P}$ içinde değildir.
:::

::: proof
*Küme $\mathrm{EXP}$ içindedir.* $m$ girdinin uzunluğu olsun. O zaman $t < 2^m$ ve $|\alpha| \leq m$ olur. Bir makine $M_\alpha$'yı $x$ üzerinde $t$ adım boyunca doğrudan benzetir. $M_\alpha$'nın bütün şeritlerini, her birini $M_\alpha$'nın ulaşabileceği $2t + 1$ hücreyle, bir çalışma şeridinde art arda tutar. Bir adım için bu hücrelerin üzerinden her şerit için bir kez geçer ve $\alpha$ tablosuna bakar. Bu, bir $p$ polinomu için en çok $p(m) \, t$ adım tutar. Demek ki benzetmenin tamamı en çok $p(m) \, t^2 \leq p(m) \, 4^m$ adım tutar ve küme $\mathrm{E}$ içinde bile yer alır.

*$\mathrm{EXP}$ içindeki her küme ona indirgenir.* $M_\alpha$ makinesi $A$'ya $c \, 2^{n^k}$ zamanda karar versin. $2^a \geq c$ olacak şekilde bir $a$ tam sayısı seçin ve $q(n) = n^k + a$ olsun. $x \mapsto \langle \langle \alpha, x \rangle, 1 \, 0^{q(|x|)} \rangle$ dönüşümünün ikinci parçası $2^{q(n)} \geq c \, 2^{n^k}$ sayısının ikili yazımıdır. Demek ki $x \in A$ ancak ve ancak görüntü $K_{\mathrm{EXP}}$ içinde ise doğrudur. Bu yazımın yalnızca $q(n) + 1$ basamağı vardır, dolayısıyla bir makine görüntüyü polinom zamanda yazar.

*Küme $\mathrm{P}$ içinde değildir.* $\mathrm{P}$ içinde olsaydı @prop:npc-p-closed gereğince $\mathrm{EXP}$ sınıfının her kümesi $\mathrm{P}$ içinde olurdu. Bu, @cor:tihi-p-exp gereğince yanlıştır.
:::

F5'teki sınırlı durma probleminde (@prop:pnp-bounded-halting-decidable) süre birli tabanda, $1^t$ kelimesi olarak yazılır ve küme $\mathrm{P}$ içindedir. İkili tabanda girdi üstel olarak daha kısadır. D12'deki NP-tam problemlerin zor olduğunu bilmiyoruz ama $K_{\mathrm{EXP}}$ için bunu biliyoruz.

## Köşegenin gerektirdikleri

@thm:tihi-time-hierarchy için verilen ispat, makineler hakkında dört olgu kullanır.

1. Bütün makinelerin bir listesi vardır ve her makine bu listede her büyük uzunlukta kodlarla bulunur.
2. Bir $U$ makinesi bunların hepsini @eq:tihi-universal-cost sınırı içinde benzetir ve $c_u$ sabiti bir makinenin bütün kodları için aynıdır.
3. $g$ sınırı kendi süresi içinde hesaplanabilir, dolayısıyla bir saat vardır.
4. Bir makinenin cevabı karşıtına çevrilebilir: $q_{\mathrm{acc}}$ ile $q_{\mathrm{rej}}$ durumlarının yerini değiştirin.

$f$ ile $g$ arasındaki uzaklık ikinci olgudan gelir. Bellek için bir benzetme yalnızca sabit bir çarpan tutar ve Bölüm 3'te $f = o(g)$ koşulu yeterlidir. Üçüncü olgu @sec:tihi-gap gereğince atılamaz, dördüncüsü ise tahmin eden makineler için yanlıştır.

İspat $M$ makinesini çalıştırır ve içine bakmaz. Bu yüzden bütün makineler aynı kâhini alırsa ispat doğru kalır ve Bölüm 9, bu türden hiçbir ispatın $\mathrm{P} = \mathrm{NP}$ olup olmadığını karara bağlayamayacağını gösterir.

::: check chk:tihi-hierarchy
1. @thm:tihi-time-hierarchy, $(n^2, n^2 \log n)$, $(n^2, n^2 \log^2 n)$, $(2^n, 2^{n+5})$ sınır ikililerinden hangileri için sınıfların farklı olduğunu gösterir? Yuvarlanmış değerleri kurulabilir kabul edin.
2. Saatin süresi dolduğunda $D$ makinesi neden reddeder? O durumda kabul etseydi ispat işler miydi?
3. $K_{\mathrm{EXP}} \in \mathrm{E}$ olduğunu ve $\mathrm{E}$ içinde EXP-tam bir küme bulunduğunu gösterin. Bu, $\mathrm{E} \neq \mathrm{EXP}$ ile çelişir mi?
:::
