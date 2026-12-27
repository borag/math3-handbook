---
title: İki adım
source: content/F9-forcing/09-martins-axiom/05-itma-two-step.md
source_hash: "346ce789"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi Martin aksiyomunun bir modelini istiyoruz. Plan, filtreleri birbiri ardına eklemektir. Her adımda kısmi sıralı küme, ulaşmış olduğumuz genişlemededir ve ilk model onu içermeyebilir. Böyle iki adımın, ilk modelin bir kısmi sıralı kümesiyle yapılan bir adım olduğunu gösteriyoruz.

Bu kısım boyunca $M$, ZFC'nin sayılabilir geçişken bir modeli, $\mathbb{P} \in M$ de bir zorlama kısmi sıralı kümesidir.

## M'de olmayan ikinci bir kısmi sıralı küme

Bir $\mathbb{P} \times \mathbb{Q}$ çarpımı için her iki kısmi sıralı kümenin de $M$'de olması gerekir (@thm:pcar-product). İşte $M$'de var olmayan ikinci bir kısmi sıralı küme.

::: example ex:itma-second-poset (İlk adım ikinci kısmi sıralı kümeyi seçer)
Her $n \in \omega$ için $C_n$, $n + 3$ elemanlı küçük bir kısmi sıralı küme olsun: bir $a_n$ elemanı ve onun altında ikişer ikişer bağdaşmayan $n + 2$ eleman. Bütün $C_n$'leri yan yana koyun ve hepsinin üstüne bir en büyük eleman $\mathbb{1}$ koyun.

$\mathbb{P} = \operatorname{Fn}(\omega, 2)$ olsun, $G$, $M$ üzerinde $\mathbb{P}$ için jenerik olsun ve $c = \bigcup G$ yeni gerçek sayı olsun. $M[G]$'de $\mathbb{Q}$, $\mathbb{1}$'den ve $c(n) = 1$ olan $C_n$ bileşenlerinden oluşsun.

$M$'deki hiçbir kısmi sıralı küme $\mathbb{Q}$'ya izomorf değildir. Çünkü $S \in M$ kümesinin $\mathbb{Q}$'ya izomorf olduğunu varsayalım. O zaman ancak ve ancak $S$'nin bir elemanının kesin olarak altında tam $n + 2$ eleman varsa $c(n) = 1$ olur. ($\mathbb{1}$'in altında sonsuz çoklukta eleman vardır.) Demek ki $M$, $c$'yi $S$'den hesaplayabilirdi. Ama $c \notin M$ (@lem:cnch-rows).

Yine de $M$'de $\mathbb{Q}$ için bir *ad* vardır, o da şudur:
$$ \dot{\mathbb{Q}} = \{(\check{\mathbb{1}}, \emptyset)\} \cup \{(\check{x}, p) : p \in \mathbb{P} \text{ ve öyle bir } n \in \operatorname{dom}(p) \text{ vardır ki } p(n) = 1 \text{ ve } x \in C_n\} . $$ {#eq:itma-second-name}
$p = \{(0, 1), (2, 0)\}$ olsun. O zaman $p$, $a_0$'ın ikinci kısmi sıralı kümede olduğunu ve $a_2$'nin onda olmadığını bilir. $a_1$ için soruyu karara bağlamaz. Daha güçlü $p \cup \{(1, 1)\}$ koşulu, $a_1$'in onda olduğunu bilir.
:::

Demek ki her iki adım için bir koşul, bir $(p, \dot{q})$ ikilisidir; burada $p$, $\dot{q}$'nun ikinci kısmi sıralı kümenin bir elemanını adlandırdığını *bilir*.

## İki adımlı kısmi sıralı küme

$\dot{\mathbb{Q}}$, $\dot{\le}$ ve $\dot{\mathbb{1}}$, $M^{\mathbb{P}}$'de adlar olsun ve $\mathbb{1}$, $(\dot{\mathbb{Q}}, \dot{\le}, \dot{\mathbb{1}})$ üçlüsünün bir zorlama kısmi sıralı kümesi olduğunu zorlasın. Kısaca $\dot{\mathbb{Q}}$ *bir kısmi sıralı küme için addır* deriz. $\dot{\mathbb{1}} \in \operatorname{dom}(\dot{\mathbb{Q}})$ olduğunu varsayıyoruz. Bununla bir şey kaybetmeyiz: $(\dot{\mathbb{1}}, \mathbb{1})$ ikilisini $\dot{\mathbb{Q}}$ adına, adın değerlerini değiştirmeden ekleyebiliriz.

::: definition def:itma-two-step (İki adımlı yineleme)
Aşağıdaki koşulları sağlayan bütün $(p, \dot{q})$ ikililerinin kümesi $\mathbb{P} * \dot{\mathbb{Q}}$'ya **iki adımlı yineleme** (two-step iteration) denir:
$$ p \in \mathbb{P}, \qquad \dot{q} \in \operatorname{dom}(\dot{\mathbb{Q}}), \qquad p \Vdash \dot{q} \in \dot{\mathbb{Q}} . $$ {#eq:itma-pairs}
Sıralama şöyledir: $(p', \dot{q}') \le (p, \dot{q})$ olması, $p' \le p$ ve $p' \Vdash \dot{q}' \mathrel{\dot{\le}} \dot{q}$ olması demektir. En büyük eleman $(\mathbb{1}, \dot{\mathbb{1}})$'dir.
:::

$\dot{q}$ adları $\operatorname{dom}(\dot{\mathbb{Q}})$ kümesinden gelir. $\dot{\mathbb{Q}}$'nun elemanları için bütün adlar birlikte bir öz sınıf olurdu. $\Vdash$ bağıntısı $M$'de tanımlanabilirdir (@thm:fnam-definability), bu yüzden yeni kısmi sıralı küme $M$'nin bir elemanıdır. $\le$ bağıntısı geçişkendir: $p'' \le p' \le p$ ise $p''$, $p'$'nün zorladığı her şeyi zorlar.

@fig:itma-two-step içinde bir koşul, $p$'nin üzerindeki sütunda bir noktadır.

::: figure fig:itma-two-step {fig=f9-itma-two-step width=0.95}
Birinci kısmi sıralı kümenin üç koşulu ve her birinin üzerinde ikinci kısmi sıralı kümenin $a_0, a_1, a_2$ elemanları. Dolu noktalar $(p, \check{a}_n)$ koşullarıdır. İçi boş bir çember açık bir sorudur, bir çarpı ise hiçbir zaman orada olmayacak bir elemandır.
:::

Adların kümesi şu anlamda yeterince büyüktür.

::: lemma lem:itma-names (Yeterince ad)
Bir $\rho \in M^{\mathbb{P}}$ adı için $p \Vdash \rho \in \dot{\mathbb{Q}}$ ise, öyle bir $p' \le p$ ve öyle bir $\dot{q} \in \operatorname{dom}(\dot{\mathbb{Q}})$ vardır ki $p' \Vdash \rho = \dot{q}$ olur.
:::

::: proof
$G$ jenerik ve $p \in G$ olsun. O zaman $\rho_G \in \dot{\mathbb{Q}}_G$ olur, bu yüzden $\dot{\mathbb{Q}}$ adının tanım kümesindeki bir $\dot{q}$ için $\rho_G = \dot{q}_G$ olur. @thm:fnam-truth gereğince $G$'deki bir koşul $\rho = \dot{q}$ olduğunu zorlar. Bu koşulun ve $p$'nin ortak bir $p' \in G$ genişlemesi istenen özelliktedir.
:::

## İki filtre bir filtredir

$G$, $M$ üzerinde $\mathbb{P}$ için jenerik olsun ve $H$, $M[G]$ üzerinde $\dot{\mathbb{Q}}_G$ için jenerik olsun. Şöyle yazarız:
$$ G * H = \{(p, \dot{q}) \in \mathbb{P} * \dot{\mathbb{Q}} : p \in G \text{ ve } \dot{q}_G \in H\} . $$ {#eq:itma-star}

::: theorem thm:itma-two-step (Bir adımda iki adım)
1. $G$, $M$ üzerinde $\mathbb{P}$ için jenerik ve $H$, $M[G]$ üzerinde $\dot{\mathbb{Q}}_G$ için jenerik ise, $G * H$, $M$ üzerinde $\mathbb{P} * \dot{\mathbb{Q}}$ için jeneriktir.
2. $M$ üzerinde $\mathbb{P} * \dot{\mathbb{Q}}$ için her $K$ jenerik filtresi bu biçimdedir. Burada $G = \{p : (p, \dot{\mathbb{1}}) \in K\}$ olur ve $H$, en az bir $p$ için $(p, \dot{q}) \in K$ olan bütün $\dot{q}_G$'lerin kümesidir.
3. Her iki durumda da $K = G * H$ için $M[K] = M[G][H]$ olur.
:::

::: proof
*Madde 1.* $K = G * H$ kümesi en büyük koşulu içerir. $K$'nin bir $(p, \dot{q})$ elemanının üstündeki her $(p_0, \dot{q}_0)$ koşulunu da içerir: $p_0 \in G$ olur ve $p \in G$, $\dot{q} \mathrel{\dot{\le}} \dot{q}_0$ olduğunu zorlar, bu yüzden $\dot{q}_0$'ın değeri $\dot{q}$'nun değerinin üstündedir ve $H$'dedir. Şimdi $(p, \dot{q})$ ve $(p', \dot{q}')$, $K$'de olsun. Her iki değerin altında bir $h \in H$ vardır ve bir $\rho \in \operatorname{dom}(\dot{\mathbb{Q}})$ için $h = \rho_G$ olur. @thm:fnam-truth gereğince $G$'de $p$ ile $p'$'nün altında öyle bir $r \in G$ vardır ki $\rho \in \dot{\mathbb{Q}}$, $\rho \mathrel{\dot{\le}} \dot{q}$ ve $\rho \mathrel{\dot{\le}} \dot{q}'$ olduğunu zorlar. Demek ki $(r, \rho) \in K$ ortak bir genişlemedir. Dolayısıyla $K$ bir filtredir.

$D \in M$, $\mathbb{P} * \dot{\mathbb{Q}}$'da yoğun olsun. $M[G]$'de şu kümeyi alalım:
$$ D' = \{\dot{q}_G : (p, \dot{q}) \in D \text{, en az bir eleman için: } p \in G\} . $$
$D'$'nün $\dot{\mathbb{Q}}_G$'de yoğun olduğunu iddia ediyoruz. $h$, $\dot{\mathbb{Q}}_G$'nin bir elemanı olsun. $\rho \in \operatorname{dom}(\dot{\mathbb{Q}})$ olmak üzere $h = \rho_G$ yazalım ve $p_0 \Vdash \rho \in \dot{\mathbb{Q}}$ olan bir $p_0 \in G$ alalım. $E$, bir $(p, \dot{q}) \in D$ koşulunun $(p_0, \rho)$'yu genişlettiği bütün $p$'lerin kümesi olsun. Her $p_1 \le p_0$ için $(p_1, \rho)$ ikilisi bir koşuldur ve $D$'de bir genişlemesi vardır. Demek ki $E$, $p_0$'ın altında yoğundur ve $E \in M$ olur. @prop:fpos-dense-below gereğince bir $p \in G \cap E$ vardır. Bu, $(p, \dot{q}) \in D$ ve $\dot{q}_G \le h$ olan bir $\dot{q}$ verir. Demek ki $D'$ yoğundur ve $H$ onunla kesişir. Yani $p \in G$ olan bir $(p, \dot{q}) \in D$ için $\dot{q}_G \in H$ olur. Demek ki $K$, $D$ ile kesişir.

*Madde 2, $G$ filtresi.* $i(p) = (p, \dot{\mathbb{1}})$ dönüşümü bir tam gömmedir (@def:fpos-embedding). Sıralamayı korur. $(r, \dot{q})$, $i(p)$ ile $i(p')$'nün ortak bir genişlemesi ise $r$, $p$ ile $p'$'nün ortak bir genişlemesidir. Ayrıca $p$, $(p, \dot{q})$'nun bir indirgemesidir: $r \le p$ için $(r, \dot{q})$ koşulu $i(r)$'yi ve $(p, \dot{q})$'yu genişletir. Demek ki @lem:fpos-dense-embedding, madde 1 gereğince $G = i^{-1}[K]$, $M$ üzerinde $\mathbb{P}$ için jeneriktir. $(p, \dot{q}) \in K$ ise $p \in G$ olur, çünkü $(p, \dot{\mathbb{1}})$, $(p, \dot{q})$'nun üstündedir. Demek ki $\dot{q}_G \in \dot{\mathbb{Q}}_G$ olur.

*$H$ filtresi.* Önce şunu gösterelim:

> (∗) $(p, \dot{q}) \in K$, $(p', \dot{q}') \in \mathbb{P} * \dot{\mathbb{Q}}$, $p' \in G$ ve $\dot{q}_G \le \dot{q}'_G$ ise $(p', \dot{q}') \in K$ olur.

$r \le p'$ olan bir $r \in G$, $\dot{q} \mathrel{\dot{\le}} \dot{q}'$ olduğunu zorlar. $K$ filtresi $(r, \dot{\mathbb{1}})$'i içerir, bu yüzden $(p, \dot{q})$ ile $(r, \dot{\mathbb{1}})$'in ortak bir $(s, \sigma)$ genişlemesini içerir. O zaman $s$, $\sigma \mathrel{\dot{\le}} \dot{q} \mathrel{\dot{\le}} \dot{q}'$ olduğunu zorlar. Demek ki $(s, \sigma) \le (p', \dot{q}')$ ve $(p', \dot{q}') \in K$ olur.

(∗) gereğince $H$ kümesi, bir elemanla birlikte $\dot{\mathbb{Q}}_G$'nin ondan büyük bütün elemanlarını içerir. $K$'nin iki elemanının ortak bir $(s, \sigma) \in K$ genişlemesi vardır ve $s \in G$ olur. Demek ki $\sigma_G \in H$, iki değerin altındadır. Dolayısıyla $H$ bir filtredir. Şimdi $D \in M[G]$, $\dot{\mathbb{Q}}_G$'de yoğun olsun. $\delta$, $D$ için bir ad olsun ve $p_0 \in G$, $\delta$'nın $\dot{\mathbb{Q}}$'nun yoğun bir alt kümesi olduğunu zorlasın. $E \in M$, $p \Vdash \dot{q} \in \delta$ olan bütün $(p, \dot{q})$ koşullarının kümesi olsun. Bu küme $(p_0, \dot{\mathbb{1}})$'in altında yoğundur. Bunu görmek için $(p, \dot{q}) \le (p_0, \dot{\mathbb{1}})$ olsun. O zaman $p$, $\delta$'nın $\dot{q}$'nun altında bir elemanı olduğunu zorlar. @lem:fnam-maximum gereğince bu eleman için bir ad vardır ve @lem:itma-names gereğince bir $p' \le p$, bu adın bir $\dot{q}' \in \operatorname{dom}(\dot{\mathbb{Q}})$ adına eşit olduğunu zorlar. Demek ki $(p', \dot{q}') \in E$, $(p, \dot{q})$'yu genişletir. $(p_0, \dot{\mathbb{1}}) \in K$ olduğu için bir $(p, \dot{q}) \in K \cap E$ vardır. $p \in G$ olduğu için $\dot{q}_G \in D \cap H$ olur.

*$K$'nin biçimi.* $G$ ve $H$'nin tanımı gereğince $K \subseteq G * H$ olur. Tersine $(p', \dot{q}') \in G * H$ olsun. O zaman bir $(p, \dot{q}) \in K$ için $\dot{q}'_G = \dot{q}_G$ olur ve (∗), $(p', \dot{q}') \in K$ olduğunu verir.

*Madde 3.* $K = G * H$ kümesi $G$'den, $H$'den ve $M$'nin kümelerinden hesaplanabilir. Demek ki $K \in M[G][H]$ olur ve @thm:fnam-extension, madde 4 gereğince $M[K] \subseteq M[G][H]$ olur. $G$ ve $H$ filtreleri, madde 2'deki gibi $K$'den hesaplanabilir. Demek ki $M[G] \subseteq M[K]$ ve $H \in M[K]$ olur. Aynı teorem, $M$ yerine $M[G]$ alınarak $M[G][H] \subseteq M[K]$ olduğunu verir.
:::

$\mathbb{Q} \in M$ ise $\mathbb{P} * \check{\mathbb{Q}}$, $\mathbb{P} \times \mathbb{Q}$ çarpımıyla aynı genişlemeleri verir (@exr:itma-check-product).

## Zincir koşulu

ccc'yi sağlayan iki kısmi sıralı kümenin çarpımı ccc'yi sağlamak zorunda değildir. İki adım için ikinci kısmi sıralı kümenin ccc'yi $M$'de değil, $M[G]$'de sağlamasını isteriz ve bu işe yarar.

::: theorem thm:itma-ccc-two-step (İki adım için ccc)
$\mathbb{P}$, $M$'de ccc'yi sağlasın ve $\mathbb{1}$, $\dot{\mathbb{Q}}$'nun ccc'yi sağladığını zorlasın. O zaman $\mathbb{P} * \dot{\mathbb{Q}}$, $M$'de ccc'yi sağlar.
:::

::: proof
$\alpha < \omega_1^M$ olmak üzere $(p_\alpha, \dot{q}_\alpha)$'ların, $M$'de ikişer ikişer bağdaşmayan koşullardan oluşan bir aile olduğunu varsayalım. @lem:itma-often lemmasını $M$'de uygularız ve öyle bir $\beta$ elde ederiz ki her $q \le p_\beta$, sayılamaz çoklukta $\alpha$ için $p_\alpha$ ile bağdaşır. Demek ki her $\gamma < \omega_1^M$ için, $\alpha \ge \gamma$ olan bir $p_\alpha$'yı genişleten koşullar $p_\beta$'nın altında yoğundur.

$G$, $M$ üzerinde $\mathbb{P}$ için jenerik ve $p_\beta \in G$ olsun; $K = \{\alpha < \omega_1^M : p_\alpha \in G\}$ olsun. O zaman $K \in M[G]$, $\omega_1^M$'de sınırsızdır. $\mathbb{P}$ ccc'yi sağladığı için bu ordinal $M[G]$'de hâlâ ilk sayılamaz kardinaldir (@thm:cnch-ccc-cardinals). Demek ki $K$, $M[G]$'de sayılamazdır. $\dot{\mathbb{Q}}_G$ kısmi sıralı kümesi $M[G]$'de ccc'yi sağlar. Demek ki $K$'de öyle $\alpha \ne \alpha'$ vardır ki $\dot{q}_\alpha$ ile $\dot{q}_{\alpha'}$'nün değerleri eşittir ya da bağdaşır. Her iki durumda da $\sigma \in \operatorname{dom}(\dot{\mathbb{Q}})$ olan bir $\sigma_G$ değeri ikisinin de altındadır. $p_\alpha$ ile $p_{\alpha'}$'nün altındaki bir $r \in G$ bunu zorlar. O zaman $(r, \sigma)$, $(p_\alpha, \dot{q}_\alpha)$ ile $(p_{\alpha'}, \dot{q}_{\alpha'})$'nün ortak bir genişlemesidir. Bu bir çelişkidir.
:::

::: pitfall
Teoremde $\mathbb{Q} \in M$ kümesinin ccc'yi $M$'de sağlaması yeterli değildir. $T$, $M$'nin normal bir Suslin ağacı ise $\mathbb{P}_T$, $M$'de ccc'yi sağlar, $\mathbb{P}_T * \check{\mathbb{P}}_T$ ise sağlamaz (@prop:pcar-suslin-square). İlk adım sayılamaz bir dal ekler ve o zaman $\mathbb{P}_T$'nin genişlemede sayılamaz bir antizinciri vardır.
:::

::: check chk:itma-two-step
1. @ex:itma-second-poset örneğinde $p = \{(0, 1), (2, 0)\}$ olsun. $(p, \check{a}_0)$, $(p, \check{a}_1)$ ve $(p, \check{a}_2)$ ikililerinden hangileri koşuldur?
2. O örnekteki $(\{(0, 1)\}, \check{a}_0)$ ve $(\{(1, 1)\}, \check{a}_1)$ koşulları bağdaşır mı?
3. @thm:itma-ccc-two-step teoreminin ispatı, $\mathbb{P}$'nin ccc'yi sağladığını nerede kullanır? İki yer vardır.
4. Tanımda $\dot{q}$ neden $\dot{\mathbb{Q}}$'nun tanım kümesinde olmak zorundadır?
:::
