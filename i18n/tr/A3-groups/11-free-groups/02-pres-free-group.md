---
title: Serbest grup
source: content/A3-groups/11-free-groups/02-pres-free-group.md
source_hash: "435e491a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a$ ve $b$ harflerindeki indirgenmiş kelimeler bir grup oluşturur: iki kelimeyi çarpmak için birini ötekinin ardına yazın ve indirgeyin. Bu grup, bir harfin kendi ters harfiyle sadeleşmesi dışında hiçbir kuralı sağlamaz. Bu yüzden onda geçerli olan her kural her grupta geçerlidir ve $a$ ile $b$'yi bir gruba gönderen her fonksiyon bir homomorfizmaya genişler.

## Tanım

::: definition def:pres-free-group (Serbest grup)
$S$ bir küme olsun. $S$ üzerindeki **serbest grup** (free group) $F(S)$, $S$'deki indirgenmiş kelimelerin kümesidir ve çarpımı $u \cdot v = \operatorname{red}(u v)$ ile verilir. $S = \{a_1, \dots, a_k\}$ ise $F_k$ de yazarız ve $k$ sayısına $F_k$'nin rankı denir.
:::

::: lean def:pres-free-group
:::

::: proposition prop:pres-free-is-group (Serbest grup bir gruptur)
$F(S)$ bir gruptur. Birim elemanı boş kelimedir ve $x_1 \cdots x_n$ kelimesinin tersi $x_n^{-1} \cdots x_1^{-1}$ kelimesidir.
:::

::: proof
İndirgenmiş $u, v, w$ için hem $(u \cdot v) \cdot w = \operatorname{red}(\operatorname{red}(u v) w)$ hem de $u \cdot (v \cdot w) = \operatorname{red}(u \operatorname{red}(v w))$, $u v w$ kelimesinin indirgenmiş biçimleridir. @thm:pres-reduced-unique gereğince bunlar eşittir. Boş kelime $1$, $1 \cdot u = u \cdot 1 = u$ eşitliğini sağlar. $u = x_1 \cdots x_n$ için $x_1 \cdots x_n x_n^{-1} \cdots x_1^{-1}$ kelimesi ortadan dışa doğru $1$'e indirgenir, öteki sıradaki kelime de öyle.
:::

::: lean prop:pres-free-is-group
:::

$s \in S$ elemanını uzunluğu 1 olan $s$ kelimesiyle özdeşleriz, böylece $S \subseteq F(S)$ olur. O zaman indirgenmiş bir $x_1 \cdots x_n$ kelimesi, $F(S)$ içinde $x_1 \cdot x_2 \cdots x_n$ çarpımıdır, dolayısıyla $S$, $F(S)$'yi üretir. Bundan sonra noktayı bırakır ve $F(S)$ içindeki çarpımı $uv$ diye yazarız.

*Tek harf.* Tek bir $a$ harfindeki indirgenmiş kelimeler $n \in \mathbb{Z}$ için $a^n$ kelimeleridir, çünkü $a$ ve $a^{-1}$ indirgenmiş bir kelimede birlikte bulunamaz. Çarpım $a^m a^n = a^{m+n}$ olur. Böylece $a^n \mapsto n$ ile $F_1 \cong \mathbb{Z}$ elde edilir.

*İki harf.* $F_2$ içinde $ab$ ve $ba$ elemanları farklı indirgenmiş kelimelerdir, bu yüzden $F_2$ değişmeli değildir. $a$ elemanının mertebesi sonsuzdur ve $1$ dışındaki her eleman için de böyledir (@exr:pres-torsion-free).

## Cayley çizgesi bir ağaçtır

$F_2$'nin $a$ ve $b$ üreteçlerine göre Cayley çizgesini çizin (@def:cos-cayley-graph). Her $w$ köşesinin dört komşusu vardır: $wa$, $wa^{-1}$, $wb$ ve $wb^{-1}$. $1$'den başlayıp hiç doğrudan geri dönmeyen bir yürüyüş, indirgenmiş bir kelime okur ve bu kelimenin adlandırdığı elemanda biter. İki farklı indirgenmiş kelime iki farklı elemanı adlandırır. Bu yüzden geri dönmeyen bir yürüyüş, daha önce uğradığı bir köşeye bir daha uğramaz ve çizgenin döngüsü yoktur. @prop:cos-cayley-connected gereğince çizge bağlantılıdır, dolayısıyla @fig:pres-opening içindeki gibi bir ağaçtır. Aynısı $F_k$ için de geçerlidir: Cayley çizgesi, her köşesinin $2k$ komşusu olan bir ağaçtır.

## Evrensel özellik

::: theorem thm:pres-universal (Evrensel özellik)
$G$ bir grup ve $f : S \to G$ herhangi bir fonksiyon olsun. Öyle tek bir $\varphi : F(S) \to G$ homomorfizması vardır ki her $s \in S$ için $\varphi(s) = f(s)$ olur.
:::

::: proof
$f$'yi harflere $f(s^{-1}) = f(s)^{-1}$ ile genişletin. Her $w = x_1 \cdots x_n$ kelimesi için $G$ içinde $\Phi(w) = f(x_1) \cdots f(x_n)$ alın. Bir temel indirgeme bir $x x^{-1}$ çiftini siler ve $G$ içinde $f(x) f(x^{-1}) = e$ olduğundan $\Phi(w)$ değişmez. Dolayısıyla $\Phi(w) = \Phi(\operatorname{red}(w))$ olur. $\varphi$, $\Phi$'nin indirgenmiş kelimelerdeki hâli olsun. O zaman
$$ \varphi(u v) = \Phi(\operatorname{red}(u v)) = \Phi(u v) = \Phi(u) \Phi(v) = \varphi(u) \varphi(v), $$
yani $\varphi$, $\varphi(s) = f(s)$ olan bir homomorfizmadır. $S$ üzerinde uyuşan iki homomorfizma, $S$'nin ürettiği grupta da uyuşur ve bu grup $F(S)$'dir.
:::

::: lean thm:pres-universal
:::

Teorem, $F(S)$'nin $S$'nin elemanları arasında, bir grupta bozulan hiçbir bağıntıyı sağlamadığını söyler. Örneğin $F_2$ içinde $a b a^{-1} b^{-1} \neq 1$ olur ve $a \mapsto (1\ 2)$, $b \mapsto (1\ 3)$ iken bu eleman $S_3$ içinde $(1\ 2)(1\ 3)(1\ 2)(1\ 3) \neq e$ elemanına gider.

::: proposition prop:pres-every-group (Her grup bir serbest grubun bölüm grubudur)
$G$, bir $T$ alt kümesi tarafından üretilen bir grup olsun. O zaman $F(T)$'nin bir $N$ normal alt grubu için $G \cong F(T)/N$ olur. Özel olarak, $k$ elemanla üretilen her grup $F_k$'nin bir bölüm grubudur.
:::

::: proof
@thm:pres-universal gereğince $\varphi(t) = t$ olan bir $\varphi : F(T) \to G$ homomorfizması vardır. Görüntüsü $T$'yi içeren bir alt gruptur, yani $G$'dir. Birinci izomorfizma teoremi (@thm:hom-first-isomorphism) uyarınca $G \cong F(T)/\ker \varphi$ olur.
:::

::: lean prop:pres-every-group
:::

## Rank

$F_2$, $F_3$'e izomorf mudur? Cevap hayırdır ve homomorfizmaları saymak bunu ispatlar.

::: proposition prop:pres-rank (Rank iyi tanımlıdır)
$S$ ve $T$ sonlu kümeler için $F(S) \cong F(T)$ ise $|S| = |T|$ olur.
:::

::: proof
@thm:pres-universal gereğince $F(S) \to \mathbb{Z}/2$ homomorfizmaları $S \to \mathbb{Z}/2$ fonksiyonlarına karşılık gelir ve bunların sayısı $2^{|S|}$'dir. Bir $\alpha : F(S) \to F(T)$ izomorfizması, $F(T) \to \mathbb{Z}/2$ homomorfizmalarından $F(S) \to \mathbb{Z}/2$ homomorfizmalarına giden $\psi \mapsto \psi \circ \alpha$ ile birebir örten bir fonksiyon verir. Dolayısıyla $2^{|S|} = 2^{|T|}$ ve $|S| = |T|$ olur.
:::

::: lean prop:pres-rank
:::

İkinci bir ispat değişmelileştirmeyi kullanır. $F(S)$'nin değişmelileştirmesi serbest Abel grubu $\mathbb{Z}^{|S|}$'dir (@exr:pres-abelianize-free) ve izomorf grupların değişmelileştirmeleri izomorftur. $\mathbb{Z}^n$'nin rankı @thm:fab-rank-invariant ile iyi tanımlıdır. Aynı fikir, $F_k$'nin $k$'den az elemanla üretilemeyeceğini de gösterir: $m$ üreteci olan bir grubun $\mathbb{Z}/2$'ye en çok $2^m$ homomorfizması vardır.

::: check chk:pres-free-group
1. $F_2$ içinde $(a b^{-1})(b a^2)$ ve $(a b)^{-1}$ elemanlarını hesaplayın.
2. $\varphi : F_2 \to \mathbb{Z}/6$, $\varphi(a) = 2$ ve $\varphi(b) = 3$ olan homomorfizma olsun. $\varphi(a^3 b a^{-1} b)$ değerini bulun. $\varphi$ örten midir?
3. $F_3$'ün Cayley çizgesinde $1$'e uzaklığı 2 olan kaç köşe vardır?
:::
