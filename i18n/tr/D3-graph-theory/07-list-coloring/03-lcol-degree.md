---
title: Dereceleri kadar uzun listeler
source: content/D3-graph-theory/07-list-coloring/03-lcol-degree.md
source_hash: "405553c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açgözlü boyama, her $v$ köşesinde $d(v) + 1$ büyüklüğünde bir liste ister. $d(v)$ büyüklüğünde bir liste ne zaman yeter? Brooks teoremi bu soruyu eşit listeler için yanıtlar. Bu kısımda listeler için yanıt aynıdır ve ispat, kullandığı Bölüm 5'teki Brooks teoreminin ispatından daha kısadır.

## Bir köşede fazladan yer

Her $v$ için $|L(v)| \ge d(v)$ olan her $L$ liste ataması için $G$ çizgesi $L$-boyanabilirse, $G$ çizgesine [derece-seçilebilir]{.idx} denir. İlk sonuç, bir köşenin listesinin daha uzun olmasının yeterli olduğunu söyler.

::: lemma lem:lcol-slack (Bir uzun liste yeter) {lean="none: Mathlib has no list coloring; the induction is long"}
$G$ bağlantılı bir çizge olsun. $L$ de, her $v$ için $|L(v)| \ge d(v)$ olan ve bir $r$ köşesi için $|L(r)| > d(r)$ olan bir liste ataması olsun. O zaman $G$, $L$-boyanabilir.
:::

::: proof
Köşeleri $r$'ye olan uzaklığın azalan sırasına göre dizin, böylece $r$ en sona gelsin. Köşeleri bu sırayla açgözlü olarak boyayın. $v \ne r$ olsun. $v$'den $r$'ye giden en kısa bir yol, $v$'nin $r$'ye daha yakın olan bir komşusuyla başlar ve bu komşu $v$'den sonra gelir. Bu yüzden $v$ boyanırken $v$'nin en çok $d(v) - 1$ komşusu renkli olur ve $v$'nin listesinde boş bir renk kalır. $r$ köşesinin renkli $d(r)$ komşusu vardır ve listesinde $d(r)$'den çok renk vardır.
:::

Bu, D1'deki @prop:col-brooks-nonregular ispatıdır, yalnız renkler yerine listeler kullanılır. Brooks teoreminin zor durumu düzenli bir çizgedir, çünkü orada hiçbir köşede fazladan yer yoktur.

## Derece-seçilebilir çizgeler

İki tür çizge derece-seçilebilir değildir. $K_n$ tam çizgesinde $\{1, \dots, n - 1\}$ listelerinin büyüklüğü $d(v) = n - 1$'dir ve $K_n$'nin $n - 1$ renkle boyaması yoktur. Uzunluğu tek sayı olan bir döngüde $\{1, 2\}$ listelerinin büyüklüğü $d(v) = 2$'dir ve uzunluğu tek sayı olan bir döngü 2-boyanamaz. Bölüm 5'ten hatırlayın: Gallai ağacı, her bloğu ya tam çizge ya da uzunluğu tek sayı olan bir döngü olan bağlantılı bir çizgedir.

::: theorem thm:lcol-degree-choosable (Derece-seçilebilir çizgeler) {lean="none: needs Gallai trees and list coloring; the proof is long"}
Bağlantılı bir çizge ancak ve ancak Gallai ağacı değilse derece-seçilebilirdir. Özel olarak, tam çizge de uzunluğu tek sayı olan bir döngü de olmayan 2-bağlantılı bir çizge derece-seçilebilirdir.
:::

Bunu Erdős, Rubin ve Taylor ispatladı [@erdos1979], O. V. Borodin de bunu bağımsız olarak buldu. Biz ikinci cümleyi, yani 2-bağlantılı çizgeler için olanı ispatlıyoruz. Genel durum, blokları kesim köşelerindeki renklerin dikkatli seçimiyle birleştirir. Bir Gallai ağacındaki kötü listeler de bloklarının kötü listelerini birleştirir.

::: proof
$G$ 2-bağlantılı olsun, ne tam çizge ne de uzunluğu tek sayı olan bir döngü olsun ve her $v$ için $|L(v)| \ge d(v)$ olsun. Listeleri kısaltabiliriz, o hâlde her $v$ için $|L(v)| = d(v)$ olsun.

Önce bir $uv$ ayrıtı için $L(u) \ne L(v)$ olsun. O zaman iki listeden birinde, ötekinde bulunmayan bir renk vardır. Uçları, $\alpha \in L(u) \setminus L(v)$ olacak biçimde adlandırın. $u$'ya $\alpha$ rengini verin ve $\alpha$'yı $u$'nun komşularının listelerinden çıkarın. $G - u$ çizgesinde $u$'nun her $w$ komşusu en çok bir renk ve tek bir ayrıt kaybetmiştir, bu yüzden $|L(w) \setminus \{\alpha\}| \ge d_{G-u}(w)$ olur. Öteki köşeler listelerini ve derecelerini korur. $v$ köşesi hiç renk kaybetmez, çünkü $\alpha \notin L(v)$, ama $uv$ ayrıtını kaybeder. Böylece $v$'nin $G - u$ içindeki listesi derecesinden daha uzundur. $G$ 2-bağlantılı olduğu için $G - u$ bağlantılıdır. $r = v$ ile @lem:lcol-slack gereğince $G - u$ çizgesinin yeni listelerden bir boyaması vardır ve $c(u) = \alpha$ ile bu, $G$'nin bir $L$-boyamasıdır.

Şimdi her $uv$ ayrıtı için $L(u) = L(v)$ olsun. $G$ bağlantılı olduğundan bütün listeler tek bir $S$ kümesidir. O zaman her $v$ için $d(v) = |S|$ olur, yani $G$, $k = |S|$ ile $k$-düzenlidir ve bir $L$-boyaması, $S$'nin $k$ rengiyle yapılan bir uygun boyamadır. Brooks teoremi (@thm:vcol-brooks) gereğince böyle bir boyama vardır, çünkü $G$ bağlantılıdır, tam çizge değildir ve uzunluğu tek sayı olan bir döngü değildir.
:::

İspat listelere göre ikiye ayrılır. Bir ayrıt boyunca farklı olan listeler, fazladan yeri olan bir köşe verir. Her yerde aynı olan listeler tek bir paletten ibarettir ve Brooks teoremi devreye girer. Brooks teoreminin liste biçimi teoremden çıkar.

::: corollary cor:lcol-list-brooks (Listeler için Brooks teoremi) {lean="none: rests on thm:lcol-degree-choosable"}
$G$, tam çizge de uzunluğu tek sayı olan bir döngü de olmayan bağlantılı bir çizge olsun. O zaman $\operatorname{ch}(G) \le \Delta(G)$.
:::

::: proof
Bütün listelerin büyüklüğü $\Delta = \Delta(G) \ge d(v)$ olsun. Bir köşede $d(v) < \Delta$ ise @lem:lcol-slack bir boyama verir. O hâlde $G$ $\Delta$-düzenli olsun. @thm:lcol-degree-choosable gereğince $G$'nin Gallai ağacı olmadığını göstermek yeter. Bir Gallai ağacı olduğunu ve en az iki bloğu bulunduğunu varsayalım. Bir $B$ yaprak bloğu tek bir $z$ kesim köşesi içerir. $B$'nin öteki köşelerinin bütün komşuları $B$ içindedir, $z$'nin ise $B$ dışında da komşuları vardır. $B$ bir $K_t$ tam çizgesiyse, $B$'nin $z$ dışındaki köşelerinin derecesi $t - 1$'dir ve $z$'nin derecesi daha büyüktür. $B$, uzunluğu tek sayı olan bir döngüyse aynı durum 2 derecesiyle geçerlidir. İki durum da düzenlilikle çelişir. Demek ki düzenli bir Gallai ağacının tek bloğu vardır ve bu blok tam çizge ya da uzunluğu tek sayı olan bir döngüdür. $G$ ikisi de değildir.
:::

Sonucun ispatı, kesim köşeli çizgeler için ispatsız verdiğimiz tam teoremi kullanır. 2-bağlantılı çizgeler için ispat olduğu gibi tamdır.

::: check chk:lcol-degree
1. $P_3$ yol çizgesinde $|L(v)| = d(v)$ olan ve hiçbir boyamaya izin vermeyen listeler verin. Bu neden @thm:lcol-degree-choosable ile uyumludur?
2. $K_4$, $K_4 - e$, $C_5$ ve Petersen çizgesinden hangileri derece-seçilebilirdir?
3. @thm:lcol-degree-choosable ispatının ilk durumunda $G - u$ neden bağlantılıdır ve bu neden önemlidir?
:::
