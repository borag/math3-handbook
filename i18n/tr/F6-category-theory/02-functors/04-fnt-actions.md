---
title: Grup etkileri funktör olarak
source: content/F6-category-theory/02-functors/04-fnt-actions.md
source_hash: "6ba79b4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küçük bir kategoriden çıkan bir funktör, o kategorinin başka bir kategoride çizilmiş resmidir. Küçük kategori bir grup olduğunda resim bir grup etkisidir. Küçük kategori kısmi sıralı bir küme olduğunda resim, aralarında dönüşümler bulunan bir küme ailesidir. Bu kısım ikisini de funktör olarak okur.

## Etkiler

$G$ bir grup olsun ve $\mathsf{B}G$, tek nesnesi $\ast$ olan kategorisi olsun (@ex:cat-monoid-category). Bir $F \colon \mathsf{B}G \to \mathsf{Set}$ funktörü, bir $X = F(\ast)$ kümesi verir ve her $g \in G$ için bir $F(g) \colon X \to X$ dönüşümü verir.

::: proposition prop:fnt-actions (Etkiler funktördür)
$G$ bir grup olsun. Bir $F \colon \mathsf{B}G \to \mathsf{Set}$ funktörü, $G$'nin $X = F(\ast)$ kümesi üzerindeki bir etkisiyle aynı şeydir (A3, @def:act-action): etki $g \cdot x = F(g)(x)$ ile verilir, funktör ise $F(g) = (x \mapsto g \cdot x)$ ile verilir.
:::

::: proof
Bir funktörün yasaları $F(1) = 1_X$ ve $F(gh) = F(g) \circ F(h)$ eşitlikleridir. Bunlar $x$ üzerine uygulandığında $1 \cdot x = x$ ve $(gh) \cdot x = g \cdot (h \cdot x)$ olur. Bunlar bir etkinin iki aksiyomudur. Her $F(g)$ birebir örtendir ve tersi $F(g^{-1})$'dir. Bunu @prop:fnt-preserves-iso verir.
:::

::: lean prop:fnt-actions
:::

@fig:fnt-action, $S_3$'ün $\{1, 2, 3\}$ üzerindeki etkisini bu biçimde çiziyor. Funktör tek nesneyi üç noktalı kümeye, her elemanı da kendisi olan permütasyona gönderir.

::: figure fig:fnt-action {fig=f6-fnt-action width=0.85}
$S_3$'ün üç nokta üzerindeki etkisi, bir $\mathsf{B}S_3 \to \mathsf{Set}$ funktörü olarak. Solda: tek nesne $\ast$ ve altı morfizmasından ikisi, $s = (1\,2)$ ve $t = (1\,2\,3)$. Sağda: $\ast$'ın görüntüsü olan $\{1, 2, 3\}$ kümesi. $s$ siyah, $t$ vurgu renginde noktaların dönüşümü olarak çizilmiştir. Program $F(gh) = F(g) \circ F(h)$ eşitliğini $36$ çiftin hepsi için kontrol eder.
:::

Aynı okuma başka hedeflerle de işler.

::: example ex:fnt-actions (Bir gruptan çıkan funktörler)
1. Bir $\mathsf{B}G \to \mathsf{Vect}_K$ funktörü, bir $V$ uzayı ve her $g$ için $V$'nin bir doğrusal izomorfizması olan $\rho(g)$'yi verir. Burada $\rho(gh) = \rho(g)\rho(h)$ olur. Bu, $G$'nin doğrusal bir temsilidir, yani bir $G \to \mathrm{GL}(V)$ homomorfizmasıdır. $V = K^n$ için bu bir $G \to \mathrm{GL}_n(K)$ homomorfizmasıdır.
2. Bir $\mathsf{B}G \to \mathsf{Top}$ funktörü, $G$'nin bir uzay üzerindeki homeomorfizmalarla etkisidir. $\mathbb{Z}$'nin $\mathbb{R}$ üzerinde ötelemelerle etki etmesi buna örnektir.
3. Bir $\mathsf{B}\mathbb{Z} \to \mathsf{Set}$ funktörü, $F(1)$ birebir örten fonksiyonuyla belirlenir, çünkü $F(n) = F(1)^n$ olur. Yani bu, bir kümeden ve onun bir birebir örten fonksiyonundan oluşur. Bir $\mathsf{B}(\mathbb{N}, +) \to \mathsf{Set}$ funktörü ise bir küme ve onun kendisine giden tek bir dönüşümüdür. Bu dönüşümün birebir örten olması gerekmez.
4. Bir $\mathsf{B}G \to \mathsf{B}H$ funktörü, @ex:fnt-functors örneğinin madde 4'üne göre bir $G \to H$ homomorfizmasıdır. Bir $\mathsf{B}G \to \mathsf{Grp}$ funktörü, $G$'nin bir $N$ grubu üzerindeki otomorfizmalarla etkisidir. Bu, bir $N \rtimes G$ yarı direkt çarpımının verisidir.
:::

## Kümelerin diyagramları

$P$, bir kategori olarak görülen kısmi sıralı bir küme olsun. Bir $F \colon P \to \mathsf{Set}$ funktörü, her $p \in P$ için bir $F(p)$ kümesi verir ve $p \le q$ olduğunda bir $F(p) \to F(q)$ dönüşümü verir. Yasalar şunu söyler: $p \le p$ için dönüşüm birim dönüşümdür. $p \le r$ için dönüşüm, $p \le q$ ve $q \le r$ için dönüşümlerin bileşkesidir. Yani $F(p)$'den $F(r)$'ye giden dönüşüm yollarının hepsi aynı dönüşümü verir.

::: example ex:fnt-diagrams (Kısmi sıralı bir kümeden çıkan funktörler)
1. Olağan sıralamasıyla $\mathbb{N}$ kısmi sıralı kümesi. Bir $\mathbb{N} \to \mathsf{Set}$ funktörü, kümelerden ve dönüşümlerden oluşan bir dizidir:
$$ X_0 \xrightarrow{f_0} X_1 \xrightarrow{f_1} X_2 \xrightarrow{f_2} \cdots , $$
çünkü $m \le n$ için dönüşüm $f_{n-1} \circ \dots \circ f_m$ bileşkesi olmalıdır. Dönüşümlerden oluşan her dizi bu yolla bir funktör verir.
2. $\mathsf{2}$ kategorisi. Bir $\mathsf{2} \to \mathsf{Set}$ funktörü tek bir $X_0 \to X_1$ dönüşümüdür.
3. Bir $X$ uzayının açık kümelerinin, kapsamayla sıralanmış kısmi sıralı kümesi. $U$'yu $U \to \mathbb{R}$ sürekli fonksiyonlarının kümesine, $V \subseteq U$'yu da $U$'dan $V$'ye kısıtlamaya gönderen kural sırayı tersine çevirir. Bu yüzden o, bu kısmi sıralı kümenin karşıtından $\mathsf{Set}$'e giden bir funktördür. Bölüm 12 böyle bir funktöre ön demet der.
:::

Her durumda, küçük bir $\mathcal{I}$ kategorisinden çıkan bir funktör, hedefte $\mathcal{I}$ biçiminde bir diyagramdır. Bölüm 5 bu tür diyagramların limitlerini alır.

::: check chk:fnt-actions
1. $G$'nin kendi üzerindeki sol çarpma etkisini hangi $\mathsf{B}G \to \mathsf{Set}$ funktörü verir? Eşleme ile etkisini hangisi verir?
2. Bir $\mathsf{B}(\mathbb{Z}/2) \to \mathsf{Set}$ funktörü, hangi ek yapıya sahip bir kümedir?
3. $F \colon \mathbb{N} \to \mathsf{Set}$ için $F(n) = \{0, 1, \dots, n\}$ olsun ve dönüşümler içerme dönüşümleri olsun. $2 \le 5$ için dönüşüm nedir?
:::
