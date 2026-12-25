---
title: "Kan genişlemesi olarak eşlenikler"
source: content/F6-category-theory/11-kan-extensions/04-kan-adjoints.md
source_hash: "a8225472"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım eşlenik funktörlerin Kan genişlemesi olduğunu ve sol eşleniklerin sol Kan genişlemelerini koruduğunu gösterir.

## Eşlenikler

::: theorem thm:kan-adjoints (Eşlenikler Kan genişlemeleridir)
$F \colon \mathcal{C} \to \mathcal{D}$, birimi $\eta \colon 1_{\mathcal{C}} \Rightarrow G F$ ve kobirimi $\varepsilon \colon F G \Rightarrow 1_{\mathcal{D}}$ olmak üzere $G \colon \mathcal{D} \to \mathcal{C}$'nin sol eşleniği olsun. Her $A \colon \mathcal{C} \to \mathcal{E}$ funktörü için $(A G, A \eta)$ ikilisi, $A$'nın $F$ boyunca bir sol Kan genişlemesidir. Özel olarak şunlar geçerlidir:
$$ G \cong \operatorname{Lan}_F 1_{\mathcal{C}} , \qquad F \cong \operatorname{Ran}_G 1_{\mathcal{D}} , $$ {#eq:kan-adjoints}
burada birim $\eta$, kobirim $\varepsilon$'dur.
:::

::: proof
$S \colon \mathcal{D} \to \mathcal{E}$ bir funktör, $\alpha \colon A \Rightarrow S F$ olsun. $\beta F \circ A \eta = \alpha$ olan $\beta$ dönüşümü $\beta_Y = S(\varepsilon_Y) \circ \alpha_{G(Y)}$'dir. @thm:adj-unit-counit teoremindeki iki üçgen özdeşliği, bunun @eq:kan-left eşitliğini sağladığını ve bunu sağlayan tek dönüşüm olduğunu gösterir; @exr:kan-prove-adjoints bunu ayrıntısıyla yazar. $A = 1_{\mathcal{C}}$ için bu, @eq:kan-adjoints içindeki birinci yarıdır. İkinci yarı, $G^{\mathrm{op}} \dashv F^{\mathrm{op}}$ eşlenikliği için dual ifadedir.
:::

::: lean thm:kan-adjoints
:::

Teoremdeki gibi her $A$ funktörünün koruduğu bir Kan genişlemesine mutlak denir. @eq:kan-adjoints içindeki ikinci yarının bir karşıtı geçerlidir. Bir $G \colon \mathcal{D} \to \mathcal{C}$ funktörünün bir sol eşleniği, ancak ve ancak $\operatorname{Ran}_G 1_{\mathcal{D}}$ var ve $G$ onu koruyor ise vardır ve o zaman sol eşlenik $\operatorname{Ran}_G 1_{\mathcal{D}}$'dir [@maclane1998, Kısım X.7].

Kategori olarak kısmi sıralı bir kümede bir kolimit bir en küçük üst sınırdır. Demek ki @eq:kan-pointwise ve @eq:kan-adjoints, bir Galois bağlantısının (@def:adj-galois) üst eşleniği için $G(y) = \max \{ x : F(x) \le y \}$ formülünü verir. @fig:kan-adjoints içindeki resim bunu bir $F$ için hesaplar.

::: figure fig:kan-adjoints {fig=f6-kan-adjoints width=0.95}
$F(x) = \lceil x/3 \rceil$ Galois bağlantısı için, bir sol Kan genişlemesi olarak bir sağ eşlenik. Solda: $P = \{0, 1, 2, 3, 4, 5, 6\}$ ve $Q = \{0, 1, 2\}$ zincirleri, mürekkeple $F \colon P \to Q$ ve vurgu renginde sağ eşleniği $G(y) = 3 y$. Sağda: $(F \downarrow 1) = \{x : F(x) \le 1\} = \{0, 1, 2, 3\}$ virgül kategorisi. En büyük elemanı $3$'tür, dolayısıyla $P$'deki kolimiti $3 = G(1)$'dir. $84$ tane monoton $L \colon Q \to P$ fonksiyonu arasında $G$, bütün $x$'ler için $x \le L(F(x))$ olanların en küçüğüdür; bu, $\operatorname{Lan}_F(1_P)$'nin evrensel özelliğidir. $36$ tane monoton $R \colon P \to Q$ fonksiyonu arasında $F$, bütün $y$'ler için $R(G(y)) \le y$ olanların en büyüğüdür, dolayısıyla $F = \operatorname{Ran}_G(1_Q)$ olur.
:::

İki eşleniklik daha iki örnek daha verir.

1. *Serbest monoidler.* $F \colon \mathsf{Set} \to \mathsf{Mon}$ bir kümeyi kelimelerinin serbest monoidine göndersin ve $U$ unutkan funktör olsun. O zaman $U \cong \operatorname{Lan}_F 1_{\mathsf{Set}}$ olur ve $X \to U F(X)$ birimi, bir harfi uzunluğu $1$ olan kelimeye gönderir.
2. *Üsteller.* @prop:adj-exponential gereğince $\mathsf{Set}$ üzerinde $- \times Y \dashv (-)^Y$'dir. Demek ki $(-)^Y \cong \operatorname{Lan}_{- \times Y} 1_{\mathsf{Set}}$ ve $- \times Y \cong \operatorname{Ran}_{(-)^Y} 1_{\mathsf{Set}}$ olur.

## Sol eşlenikler sol Kan genişlemelerini korur

::: proposition prop:kan-preserve (Sol eşlenikler sol Kan genişlemelerini korur)
$(L, \eta)$, $F \colon \mathcal{C} \to \mathcal{E}$'nin $K \colon \mathcal{C} \to \mathcal{D}$ boyunca bir sol Kan genişlemesi, $A \colon \mathcal{E} \to \mathcal{E}'$ de bir sol eşlenik olsun. O zaman $(A L, A \eta)$, $A F$'nin $K$ boyunca bir sol Kan genişlemesidir. Dual olarak, sağ eşlenikler sağ Kan genişlemelerini korur.
:::

::: proof
$B$, birimi $\nu$ ve kobirimi $\mu$ olmak üzere $A$'nın sağ eşleniği olsun. Bir $S \colon \mathcal{D} \to \mathcal{E}'$ funktörü için üç birebir örten fonksiyonun bileşkesini alın: önce $A L \Rightarrow S$'den $L \Rightarrow B S$'ye $\beta \mapsto B \beta \circ \nu L$, sonra $F \Rightarrow B S K$'ye $(L, \eta)$ için @eq:kan-left, sonra $A F \Rightarrow S K$'ye $\gamma \mapsto \mu S K \circ A \gamma$. Bileşke, $\mu$'nün doğallığı ve $\mu A \circ A \nu = 1$ üçgen özdeşliği gereğince, $\beta$'yı şuna gönderir:
$$ \mu S K \circ A B \beta K \circ A \nu L K \circ A \eta = \beta K \circ \mu A L K \circ A \nu L K \circ A \eta = \beta K \circ A \eta , $$
Demek ki $\beta \mapsto \beta K \circ A \eta$ birebir örten bir fonksiyondur; bu, $(A L, A \eta)$ için @eq:kan-left özelliğidir.
:::

::: lean prop:kan-preserve
:::

Üç örnek aşağıdadır.

1. *Kolimitler.* @prop:kan-limits ile birlikte önerme, @thm:adj-preserves-limits teoremindeki gibi, bir sol eşleniğin kolimitleri koruduğunu söyler.
2. *$\mathsf{Set}$'te çarpımlar.* $- \times Y$ funktörü bir sol eşleniktir. Demek ki her $F \colon \mathcal{C} \to \mathsf{Set}$ için $(\operatorname{Lan}_K F) \times Y$, $F \times Y$'nin $K$ boyunca bir sol Kan genişlemesidir.
3. *Serbest Abel grupları.* $\mathbb{Z}[-] \colon \mathsf{Set} \to \mathsf{Ab}$ funktörü unutkan funktörün sol eşleniğidir. Demek ki bir $X$ $H$-kümesi için $\mathbb{Z}[G \times_H X]$ permütasyon modülü, $\mathbb{Z}[X]$'in $\mathsf{B}H \to \mathsf{B}G$ boyunca sol Kan genişlemesidir; bu, indüklenmiş temsildir.

## Bütün kavramlar Kan genişlemesidir

Mac Lane, kitabının bir kısmına “Bütün kavramlar Kan genişlemesidir” adını verdi [@maclane1998, Kısım X.7]. Bu kitap beş örnekle karşılaştı.

1. Kolimitler ve limitler, $\mathcal{C} \to \mathsf{1}$ boyunca Kan genişlemeleridir (@prop:kan-limits).
2. Eşlenik funktörler, birim funktörlerin Kan genişlemeleridir (@thm:kan-adjoints).
3. Temsil edilebilir funktörler ve Yoneda lemması. Yerel olarak küçük bir $\mathcal{C}$'nin bir $c$ nesnesi bir $c \colon \mathsf{1} \to \mathcal{C}$ funktörüdür ve $(c \downarrow d)$, $\mathcal{C}(c, d)$ üzerindeki ayrık kategoridir. Demek ki @eq:kan-pointwise, $\operatorname{Lan}_c \{\ast\} = \operatorname{Hom}(c, -)$ verir ve @eq:kan-left, $\operatorname{Hom}(c, -) \Rightarrow S$ dönüşümlerinin $S(c)$'nin elemanlarına karşılık geldiğini söyler; bu, kovaryant Yoneda lemmasıdır (@cor:yon-covariant).
4. İndüklenmiş ve koindüklenmiş $G$-kümeleri, $\mathsf{B}H \to \mathsf{B}G$ boyunca Kan genişlemeleridir (@sec:kan-induced).
5. @sec:kan-density kısmındaki yoğunluk teoremi, ön demetlerin birim funktörünün, Yoneda gömmesinin yine Yoneda gömmesi boyunca bir Kan genişlemesi olduğunu söyler.

::: check chk:kan-adjoints
1. @fig:kan-adjoints içindeki Galois bağlantısı için $(\operatorname{Ran}_G 1_Q)(4)$'ü noktasal formülle hesaplayın ve $F(4)$ ile karşılaştırın.
2. $\Delta \colon \mathsf{Set} \to \mathsf{Set} \times \mathsf{Set}$ köşegen funktörü çarpım funktörünün sol eşleniğidir. Çarpım funktörünü $1_{\mathsf{Set}}$'in $\Delta$ boyunca bir sol Kan genişlemesi olarak yazın ve birimini verin.
3. $\mathcal{C}$, $0 < 1$ kısmi sıralı kümesi olsun ve $c = 1$ olsun. $\operatorname{Lan}_c \{\ast\}$'ı iki nesnede de hesaplayın.
:::
