---
title: "Sol ve sağ Kan genişlemeleri"
source: content/F6-category-theory/11-kan-extensions/02-kan-definition.md
source_hash: "28c8da92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Kan genişlemelerini evrensel özellikleriyle tanımlar. Bunların bir kısıtlamanın eşlenikleri olduğunu ve kolimitlerin, limitlerin ve @sec:kan-induced kısmındaki $G$-kümelerinin Kan genişlemesi olduğunu gösterir.

## Tanım

$K \colon \mathcal{C} \to \mathcal{D}$ ve $F \colon \mathcal{C} \to \mathcal{E}$ funktörler olsun. $K$ boyunca kısıtlama, bir $S \colon \mathcal{D} \to \mathcal{E}$ funktörünü $K^\ast S = S \circ K$'ye, bir $\beta \colon S \Rightarrow S'$ doğal dönüşümünü de @def:fnt-horizontal tanımındaki, bileşenleri $\beta_{K(c)}$ olan $K^\ast \beta = \beta K$ kılçıklamasına gönderir. $L \circ K$'nin $F$'ye yakın olduğu bir $L \colon \mathcal{D} \to \mathcal{E}$ funktörü ararız.

::: definition def:kan-left (Sol Kan genişlemesi)
$F$'nin $K$ boyunca bir **sol Kan genişlemesi** (left Kan extension), şu özelliği taşıyan bir $\eta \colon F \Rightarrow L \circ K$ doğal dönüşümü ile birlikte bir $L \colon \mathcal{D} \to \mathcal{E}$ funktörüdür. Her $S \colon \mathcal{D} \to \mathcal{E}$ funktörü ve her $\alpha \colon F \Rightarrow S \circ K$ için şu eşitliği sağlayan tek bir $\beta \colon L \Rightarrow S$ vardır:
$$ \alpha = \beta K \circ \eta . $$ {#eq:kan-left}
$L$ yerine $\operatorname{Lan}_K F$ yazarız ve $\eta$'ya birim deriz.
:::

::: lean def:kan-left
:::

::: definition def:kan-right (Sağ Kan genişlemesi)
$F$'nin $K$ boyunca bir **sağ Kan genişlemesi** (right Kan extension), bir $\varepsilon \colon R \circ K \Rightarrow F$ doğal dönüşümü ile birlikte bir $R \colon \mathcal{D} \to \mathcal{E}$ funktörüdür; öyle ki her $S \colon \mathcal{D} \to \mathcal{E}$ funktörü ve her $\alpha \colon S \circ K \Rightarrow F$ için $\alpha = \varepsilon \circ \beta K$ olan tek bir $\beta \colon S \Rightarrow R$ vardır. $R$ yerine $\operatorname{Ran}_K F$ yazarız ve $\varepsilon$'a kobirim deriz.
:::

::: lean def:kan-right
:::

@fig:kan-left içindeki resim, bir sol Kan genişlemesinin üçgenini ve $\mathcal{D}$'nin, birim olmayan tek bir $0 \to 1$ morfizması bulunan $\mathsf{2}$ kategorisi olduğu bir örneği çizer.

::: figure fig:kan-left {fig=f6-kan-left width=0.95}
$F$'nin $K$ boyunca sol Kan genişlemesi ve $\mathcal{C} = \mathsf{1}$ ile $\mathcal{D} = \mathsf{2}$ olan bir örnek. Solda: $F \colon \mathcal{C} \to \mathcal{E}$ funktörü, $\eta \colon F \Rightarrow (\operatorname{Lan}_K F) K$ dönüşümüyle, $K \colon \mathcal{C} \to \mathcal{D}$ boyunca $\operatorname{Lan}_K F \colon \mathcal{D} \to \mathcal{E}$'ye genişler ve her $\alpha \colon F \Rightarrow S K$, tek bir $\beta$ için $(\beta K) \eta$'dır. Sağda: $0$ nesnesini seçen $K \colon \mathsf{1} \to \mathsf{2}$ ve değeri $A = \{a_1, a_2, a_3\}$ olan $F$ için sol Kan genişlemesi, $0 \to 1$ morfizması üzerinde $A$'nın birim fonksiyonudur. Program evrensel özelliği, kümeleri en çok $3$ elemanlı olan $60$ tane $S \colon \mathsf{2} \to \mathsf{Set}$ funktörünün hepsine karşı kontrol eder. Her durumda iki tarafta da $|S(0)|^3$ dönüşüm vardır.
:::

$(L, \eta)$ ikilisi, $F$'den $K^\ast$ funktörüne bir evrensel oktur (@def:adj-universal-arrow). Demek ki $F$'nin $K$ boyunca iki sol Kan genişlemesi $(L, \eta)$ ve $(L', \eta')$, $\beta K \circ \eta = \eta'$ olan tek bir $\beta \colon L \Rightarrow L'$ izomorfizmasıyla ilişkilidir ve aynısı sağ Kan genişlemeleri için de geçerlidir. $\eta$ biriminin bir izomorfizma olması gerekmez, dolayısıyla $L$ yalnızca bir genişlemeye en iyi yaklaşımdır. @sec:kan-pointwise kısmı, $K$ tam sadık ve genişleme noktasal olduğunda $\eta$'nın bir izomorfizma olduğunu gösterir.

@fig:kan-right içindeki örnekte sağ Kan genişlemesinin $1$'deki değeri tek noktalı bir kümedir. Bir funktörün sol ve sağ Kan genişlemesi, tam sadık bir $K$ boyunca bile farklı olabilir.

::: figure fig:kan-right {fig=f6-kan-right width=0.95}
$F$'nin $K$ boyunca sağ Kan genişlemesi ve $\mathcal{C} = \mathsf{1}$ ile $\mathcal{D} = \mathsf{2}$ olan aynı örnek. Solda: $\operatorname{Ran}_K F \colon \mathcal{D} \to \mathcal{E}$ funktörü $\varepsilon \colon (\operatorname{Ran}_K F) K \Rightarrow F$ dönüşümüyle birlikte gelir ve her $\alpha \colon S K \Rightarrow F$, tek bir $\beta$ için $\varepsilon (\beta K)$'dir. Sağda: $0$ nesnesini seçen $K \colon \mathsf{1} \to \mathsf{2}$ ve değeri $A = \{a_1, a_2, a_3\}$ olan $F$ için sağ Kan genişlemesi, $A$'dan tek elemanlı bir kümeye giden fonksiyondur. Program evrensel özelliği aynı $60$ tane $S$ funktörüne karşı kontrol eder ve her durumda iki tarafta da $3^{|S(0)|}$ dönüşüm vardır.
:::

## Eşlenik olarak Kan genişlemeleri

$K$ boyunca bütün sol Kan genişlemeleri var olduğunda bunlar bir funktör oluşturur.

::: theorem thm:kan-adjoint (Kan genişlemeleri kısıtlamanın eşlenikleridir)
$K \colon \mathcal{C} \to \mathcal{D}$, küçük kategoriler arasında bir funktör, $\mathcal{E}$ de her $F \colon \mathcal{C} \to \mathcal{E}$'nin $K$ boyunca bir $(\operatorname{Lan}_K F, \eta_F)$ sol Kan genişlemesinin bulunduğu bir kategori olsun. O zaman $F \mapsto \operatorname{Lan}_K F$ atamasını, $\eta$ $F$'de doğal olacak biçimde bir $\operatorname{Lan}_K \colon [\mathcal{C}, \mathcal{E}] \to [\mathcal{D}, \mathcal{E}]$ funktörü yapmanın tek bir yolu vardır. Bu funktörle ve $\eta$ birimiyle şu geçerlidir:
$$ \operatorname{Lan}_K \dashv K^\ast , $$ {#eq:kan-adjoint}
Dual olarak, her $F$'nin $K$ boyunca bir sağ Kan genişlemesi varsa, $\varepsilon$ kobirimiyle $K^\ast \dashv \operatorname{Ran}_K$ olur.
:::

::: proof
Bir $\alpha \colon F \Rightarrow K^\ast S$ dönüşümü için, $K^\ast \beta \circ \eta_F = \alpha$ olan bir $\beta \colon \operatorname{Lan}_K F \Rightarrow S$ dönüşümü tam olarak @eq:kan-left içindeki $\beta$'dır. Demek ki $(\operatorname{Lan}_K F, \eta_F)$, $F$'den $K^\ast$'a bir evrensel oktur (@def:adj-universal-arrow) ve @thm:adj-universal-arrows funktörü ve eşlenikliği verir. Sağ Kan genişlemeleri üzerine olan ifade dual ifadedir.
:::

::: lean thm:kan-adjoint
:::

Tersine, bir eşlenikliğin birimi bir evrensel oktur. Demek ki $K^\ast$'ın birimi $\eta$ olan bir $L$ sol eşleniği varsa, her $(L(F), \eta_F)$, $F$'nin $K$ boyunca bir sol Kan genişlemesidir.

$i \colon \mathsf{B}H \to \mathsf{B}G$ içermesi için @thm:kan-induced, $i^\ast$'ın iki eşleniğini de verir. Demek ki $x \mapsto [e, x]$ birimiyle $\operatorname{Lan}_i X = G \times_H X$ ve $\varphi \mapsto \varphi(e)$ kobirimiyle $\operatorname{Ran}_i X = \operatorname{Hom}_H(G, X)$ olur.

## Kolimitler ve limitler

$\mathsf{1}$, bir nesnesi ve bir morfizması olan kategori, $! \colon \mathcal{C} \to \mathsf{1}$ de tek funktör olsun. Bir $\mathsf{1} \to \mathcal{E}$ funktörü, $\mathcal{E}$'nin bir $T$ nesnesidir ve $!^\ast T$ kısıtlaması, değeri $T$ olan $\Delta T$ sabit funktörüdür.

::: proposition prop:kan-limits (Kan genişlemesi olarak kolimitler ve limitler)
$F \colon \mathcal{C} \to \mathcal{E}$ bir funktör olsun. Bir $T$ nesnesi ile bir $\eta \colon F \Rightarrow \Delta T$ dönüşümünden oluşan bir $(T, \eta)$ ikilisi, ancak ve ancak $\eta_c \colon F(c) \to T$ morfizmaları $F$'nin bir kolimitini oluşturuyor ise $F$'nin $! \colon \mathcal{C} \to \mathsf{1}$ boyunca bir sol Kan genişlemesidir. Dual olarak, $F$'nin $!$ boyunca sağ Kan genişlemeleri $F$'nin limitleridir.
:::

::: proof
Bir $\alpha \colon F \Rightarrow \Delta S$ dönüşümü, tepe nesnesi $S$ olan bir kokonidir (@def:lim-cone). $\mathsf{1} \to \mathcal{E}$ funktörlerinin bir $T \Rightarrow S$ dönüşümü tek bir $\beta \colon T \to S$ morfizmasıdır ve $\beta ! \circ \eta$'nın bileşenleri $\beta \circ \eta_c$'dir. Demek ki @eq:kan-left, her kokoninin $\eta$ üzerinden tek bir $\beta$ ile çarpanlara ayrıldığını söyler; bu da bir kolimitin tanımıdır (@def:lim-limit). Dual akıl yürütme limitleri verir.
:::

::: lean prop:kan-limits
:::

@thm:kan-adjoint ile birlikte önerme, $\mathcal{C}$ biçimindeki bütün kolimitler ve limitler var olduğunda $\operatorname{colim} \dashv \Delta \dashv \lim$ olduğunu söyler. Bu, Kan'ın limitleri @exr:lim-kan alıştırmasındaki betimlemesidir. Üç biçim üç örnek verir.

1. *İki nesne.* İki nesneli ayrık kategori için $\operatorname{Lan}_! F$, $F(0) \sqcup F(1)$ koçarpımıdır ve $\operatorname{Ran}_! F$, $F(0) \times F(1)$ çarpımıdır.
2. *Paralel bir çift.* $u, v \colon 0 \to 1$ iki morfizması olan kategori için $\operatorname{Lan}_! F$, $F(u)$ ve $F(v)$'nin koeşitleyicisidir, $\operatorname{Ran}_! F$ ise eşitleyicisidir.
3. *Hiç nesne yok.* Boş kategori için $\operatorname{Lan}_! F$, $\mathcal{E}$'nin bir başlangıç nesnesidir, $\operatorname{Ran}_! F$ ise bir son nesnesidir.

::: check chk:kan-definition
1. $K \colon \mathcal{C} \to \mathcal{D}$ kategorilerin bir izomorfizması olsun. $F \circ K^{-1}$'in, birim dönüşümle birlikte, $F$'nin $K$ boyunca bir sol ve bir sağ Kan genişlemesi olduğunu gösterin.
2. $\mathcal{C}$ boş kategori olsun ve $\mathcal{E}$'nin bir $0$ başlangıç nesnesi olsun. Değeri $0$ olan sabit funktörün, boş funktörün her $K \colon \mathcal{C} \to \mathcal{D}$ boyunca bir sol Kan genişlemesi olduğunu gösterin.
3. $\mathcal{E}$, bir kategori olarak $0 < 1 < 2$ zinciri olsun ve $K \colon \mathsf{1} \to \mathsf{2}$, $0$ nesnesini seçsin. Değeri $1$ olan $F$ funktörü için $\operatorname{Ran}_K F$'yi bulun.
:::
