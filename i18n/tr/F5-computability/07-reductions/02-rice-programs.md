---
title: Programlar hakkında sorular
source: content/F5-computability/07-reductions/02-rice-programs.md
source_hash: "39bef584"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir derleyici, bir programın her girdi için durup durmadığını ya da iki programın aynı fonksiyonu hesaplayıp hesaplamadığını söyleyen bir testten yarar görürdü. Bu kısım, bu testlerin hiçbirinin var olmadığını gösterir. İki ispat da tek bir program ailesini kullanır.

$P_c$, $(e, y)$ girdisinde $\Phi(e, e)$ hesabını çalıştıran ve sonra $0$ çıktısını veren iki girdili program olsun. $g(e) = s^1_1(c, e)$ olsun. O zaman $P_{g(e)}$ programı $y$ girdisinde $P_e$ programını $e$ üzerinde çalıştırır, döndürdüğü değeri yok sayar ve $0$ çıktısını verir. Yani her $y$ için şu geçerlidir:
$$ \varphi_{g(e)}(y) \simeq \begin{cases} 0 & \text{eğer } e \in K, \\ \text{tanımsız} & \text{eğer } e \notin K, \end{cases} $$ {#eq:rice-g}
$g$ fonksiyonu ilkel özyinelemeli ve birebirdir (@thm:halt-smn, @exr:halt-smn-length). $g$, $P_e$ programının bir girdide durup durmadığı sorusunu, $P_{g(e)}$ programının bütün girdilerde ya da en az bir girdide durup durmadığı sorusuna çevirir.

::: proposition prop:rice-totality (Tamlık karar verilemez)
$\mathrm{Tot} = \{ e : \varphi_e \text{ tam bir fonksiyondur} \}$ kümesi için $K \le_1 \mathrm{Tot}$ olur. Dolayısıyla $\mathrm{Tot}$ karar verilebilir değildir.
:::

::: proof
@eq:rice-g eşitliğinden, $e \in K$ ise $\varphi_{g(e)}$ tamdır, $e \notin K$ ise hiçbir yerde tanımlı değildir. Yani $e \in K \iff g(e) \in \mathrm{Tot}$ olur ve $g$ bir bir-bir indirgemedir. @prop:rice-down ve @thm:halt-halting ispatı tamamlar.
:::

::: lean prop:rice-totality
:::

Bu, @exr:halt-total-set sorusunu yanıtlar. Bölüm 8, $\mathrm{Tot}$ kümesinin $K$ kümesinden daha zor olduğunu gösterir: $\mathrm{Tot}$ kümesinden $K$ kümesine giden bir indirgeme yoktur.

::: proposition prop:rice-equivalence (Denklik karar verilemez)
Aynı tek argümanlı fonksiyonu hesaplayan program ikililerinin kümesi $\mathrm{Eq} = \{ \pi(a, b) : \varphi_a = \varphi_b \}$ için $K \le_1 \mathrm{Eq}$ olur. Dolayısıyla $\mathrm{Eq}$ karar verilebilir değildir.
:::

::: proof
Boş program $P_0$ hemen durur ve $R_0 = 0$ olur, yani $\varphi_0$ sabit $0$ fonksiyonudur. @eq:rice-g eşitliğinden, ancak ve ancak $e \in K$ ise $\varphi_{g(e)} = \varphi_0$ olur. Yani $e \mapsto \pi(g(e), 0)$ fonksiyonu $K$ kümesini $\mathrm{Eq}$ kümesine indirger. $g$ ve $\pi$ birebir olduğundan bu fonksiyon da birebirdir.
:::

::: lean prop:rice-equivalence
:::

Bu ispattaki $P_0$ programı basittir. Bu yüzden “bu program sabit $0$ fonksiyonunu hesaplıyor mu?” testi bile var olamaz. Bir denklik testi, argümanlardan biri $0$ olarak sabitlenerek bu soruyu yanıtlardı.

Aynı $g$ daha fazla soruyu çözer. @eq:rice-g eşitliğinden, ancak ve ancak $P_{g(e)}$ programı $0$ girdisinde durursa $e \in K$ olur; bu da ancak ve ancak $W_{g(e)}$ boş değilse ve ancak ve ancak $\varphi_{g(e)}$ sabit $0$ fonksiyonuysa olur. Yani $g$, $K$ kümesinden şu kümelerin her birine giden bir bir-bir indirgemedir:
$$ \{ e : \varphi_e(0) \downarrow \}, \qquad \{ e : W_e \neq \emptyset \}, \qquad \{ e : \varphi_e = \varphi_0 \} $$
ve bunların hiçbiri karar verilebilir değildir. Birincisi @exr:halt-zero-input alıştırmasıdır. Hiçbir girdide durmayan programların kümesi $E = \{ e : W_e = \emptyset \}$ için $g$, $e \in K \iff g(e) \notin E$ verir. Dolayısıyla $K \le_1 \mathbb{N} \setminus E$ olur ve $E$ de karar verilebilir değildir.

Her ispat aynı biçimdeydi: önce $P_e$ programının $e$ üzerindeki çalışmasını bekleyen, sonra sorulan özellikte birbirinden ayrılan iki davranıştan birini sergileyen bir program. Sonraki kısım bu örüntüyü tek bir teoreme dönüştürür.

::: check chk:rice-programs
1. $g$ fonksiyonunu kullanarak $K$ kümesinden $\{ e : \varphi_e(7) = 0 \}$ kümesine bir bir-bir indirgeme yazın.
2. $\{ e : P_e \text{ en çok } 10 \text{ komuta sahiptir} \}$ kümesi karar verilebilir mi?
3. @prop:rice-equivalence ispatı, $\{ \pi(a, b) : W_a = W_b \}$ kümesinin de karar verilebilir olmadığını gösterir mi?
:::
