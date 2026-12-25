---
title: Çarpımlar
source: content/F9-forcing/07-chain-conditions/05-pcar-product.md
source_hash: "690204ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 6'da bir kısmi sıralı küme aynı anda birçok gerçek sayı ekler. Bunları birbiri ardına da ekleyebilirdik: önce $M$ üzerinde jenerik bir $c_0$ gerçek sayısı, sonra $M[c_0]$ üzerinde jenerik olan bir $c_1$ gerçek sayısı. Bu aynı şey midir? Ve sıra önemli midir?

::: definition def:pcar-product (Kısmi sıralı kümelerin çarpımı)
$\mathbb{P}$ ve $\mathbb{Q}$ zorlama kısmi sıralı kümeleri olsun. Bunların *çarpımı* $\mathbb{P} \times \mathbb{Q}$, $p \in \mathbb{P}$ ve $q \in \mathbb{Q}$ olmak üzere bütün $(p, q)$ ikililerinin kümesidir; sıralaması
$$ (p, q) \le (p', q') \iff p \le p' \text{ ve } q \le q' $$
ile verilir ve en büyük elemanı $(\mathbb{1}, \mathbb{1})$'dir. Bir çarpımla zorlamaya **çarpım zorlaması** (product forcing) denir.
:::

İki ikili $(p, q)$ ve $(p', q')$ ancak ve ancak $p$ ile $p'$ bağdaşıyorsa ve $q$ ile $q'$ bağdaşıyorsa bağdaşır. $G$, $\mathbb{P}$ üzerinde bir filtre ve $H$, $\mathbb{Q}$ üzerinde bir filtre ise $G \times H$, $\mathbb{P} \times \mathbb{Q}$ üzerinde bir filtredir. Çarpım üzerindeki her $K$ filtresi bu biçimdedir. Şöyle tanımlayalım:
$$ G = \{p : (p, \mathbb{1}) \in K\} , \qquad H = \{q : (\mathbb{1}, q) \in K\} . $$
$(p, q) \in K$ ise $(p, \mathbb{1})$ ve $(\mathbb{1}, q)$ daha büyüktür, bu yüzden $p \in G$ ve $q \in H$ olur. Tersine, $p \in G$ ve $q \in H$ olsun. O zaman $(p, \mathbb{1})$ ile $(\mathbb{1}, q)$ ikililerinin $K$ içinde ortak bir genişletmesi vardır. Bu genişletme $(p, q)$'nun altındadır, bu yüzden $(p, q) \in K$ olur.

::: theorem thm:pcar-product (Çarpım teoremi)
$\mathbb{P}, \mathbb{Q} \in M$ zorlama kısmi sıralı kümeleri olsun ve $G \subseteq \mathbb{P}$ ile $H \subseteq \mathbb{Q}$ olsun.

1. Aşağıdakiler denktir.
   - $G \times H$, $\mathbb{P} \times \mathbb{Q}$ üzerinde $M$'ye göre jeneriktir.
   - $G$, $\mathbb{P}$ üzerinde $M$'ye göre jeneriktir ve $H$, $\mathbb{Q}$ üzerinde $M[G]$'ye göre jeneriktir.
   - $H$, $\mathbb{Q}$ üzerinde $M$'ye göre jeneriktir ve $G$, $\mathbb{P}$ üzerinde $M[H]$'ye göre jeneriktir.
2. Bu durumda $M[G \times H] = M[G][H] = M[H][G]$ olur.
3. Bu durumda $M[G] \cap M[H] = M$ olur.
:::

::: proof
Çarpımdan $M[G]$'ye geçiş adımı için yoğun bir kümenin bir adını kullanırız. Dönüş yolu için yoğun bir kümenin ikinci koordinatlarını alırız. Madde 3, en küçük ranklı yeni bir kümeye bakar.

*Madde 1, çarpımdan iki adıma.* $G \times H$, $M$ üzerinde jenerik olsun. O zaman $G$ ve $H$ filtredir. $D \in M$, $\mathbb{P}$ içinde yoğun ise $D \times \mathbb{Q}$ çarpımda yoğundur ve $M$'dedir. Bu yüzden $G \times H$ onunla kesişir ve $G$, $D$ ile kesişir. Demek ki $G$, $M$ üzerinde jeneriktir.

$D \in M[G]$, $\mathbb{Q}$ içinde yoğun olsun ve $\dot{D}$, $D$ için bir ad olsun. Bir $p_0 \in G$, $\dot{D}$'nin $\check{\mathbb{Q}}$ içinde yoğun olduğunu zorlar. $M$ içinde şöyle tanımlayalım:
$$ E = \{(p, q) : p \le p_0 \text{ ve } p \Vdash \check{q} \in \dot{D}\} . $$
$E$'nin $(p_0, \mathbb{1})$ altında yoğun olduğunu iddia ediyoruz. $p_1 \le p_0$ ve $q_1 \in \mathbb{Q}$ olsun. O zaman $p_1$, $\dot{D}$'nin bir elemanının $\check{q}_1$'in altında olduğunu zorlar. @lem:fnam-maximum ve @lem:fnam-decide gereğince bir $p_2 \le p_1$ ve $\mathbb{Q}$ içinde bir $q_2 \le q_1$ vardır ki $p_2 \Vdash \check{q}_2 \in \dot{D}$ olur. Bu yüzden $(p_2, q_2) \in E$ olur. @prop:fpos-dense-below gereğince $p \in G$ ve $q \in H$ olan bir $(p, q) \in E$ ikilisi vardır. O zaman $q \in D$ olur. Demek ki $H$, $D$ ile kesişir.

*Madde 1, iki adımdan çarpıma.* $G$, $M$ üzerinde jenerik ve $H$, $M[G]$ üzerinde jenerik olsun. $D \in M$, $\mathbb{P} \times \mathbb{Q}$ içinde yoğun olsun. $M[G]$ içinde şöyle tanımlayalım:
$$ D^* = \{q \in \mathbb{Q} : (p, q) \in D \text{ en az bir eleman için: } p \in G\} . $$
Bu küme $\mathbb{Q}$ içinde yoğundur. $q_0 \in \mathbb{Q}$ olsun. $(p, q) \in D$ olan bir $q \le q_0$ bulunan $p \in \mathbb{P}$ elemanlarının kümesi $M$'dedir ve $\mathbb{P}$ içinde yoğundur. Bu yüzden $G$'nin böyle bir $p$ elemanı vardır ve buradaki $q$, $D^*$ içindedir. Şimdi $H$, $D^*$ ile bir $q$'da kesişir. $(p, q) \in D$ olan bir $p \in G$ vardır. Demek ki $G \times H$, $D$ ile kesişir.

Bu, ilk iki önermenin denk olduğunu ispatlar. $(p, q) \mapsto (q, p)$ dönüşümü, $M$ içinde $\mathbb{P} \times \mathbb{Q}$'dan $\mathbb{Q} \times \mathbb{P}$'ye bir izomorfizmadır. Bu yüzden birinci ile üçüncü önerme de denktir.

*Madde 2.* $M[G][H]$ modeli $M$'yi ve $G \times H$'yi içerir, bu yüzden @thm:fnam-extension gereğince $M[G \times H] \subseteq M[G][H]$ olur. $M[G \times H]$ modeli $M$'yi ve $G$'yi içerir, bu yüzden $M[G]$'yi içerir. $H$'yi de içerir. Bu yüzden $M[G][H] \subseteq M[G \times H]$ olur. $M[H][G]$ için ispat aynıdır.

*Madde 3.* $M[G] \cap M[H]$ içinde olup $M$'de olmayan bir küme bulunduğunu varsayalım ve $x$ bunlardan en küçük ranklı bir küme olsun. $x$'in elemanları da geçişken olan her iki modeldedir ve rankları daha küçüktür. Bu yüzden $x \subseteq M$ olur. $A \in M$, $M$'nin, rankı $x$'in rankından küçük olan bütün kümelerinin kümesi olsun. O zaman $x \subseteq A$ olur. $x = \sigma_G = \tau_H$ olacak şekilde $\sigma \in M^{\mathbb{P}}$ ve $\tau \in M^{\mathbb{Q}}$ alalım.

$(p, \mathbb{1})$ ve $(\mathbb{1}, q)$ ikilileri, $\mathbb{P}$ ve $\mathbb{Q}$ için adları, aynı değerlerle, çarpım için adlara dönüştürür. Bu yüzden @thm:fnam-truth gereğince öyle bir $p \in G$ ve öyle bir $q \in H$ vardır ki $M$ üzerinde jenerik olan ve $(p, q)$'yu içeren her $G' \times H'$ filtresi için $\sigma_{G'} = \tau_{H'}$ olur.

Her $a \in A$ için $p$'nin $\check{a} \in \sigma$ önermesini karara bağladığını iddia ediyoruz. Bağlamıyorsa $p_1 \Vdash \check{a} \in \sigma$ ve $p_2 \Vdash \check{a} \notin \sigma$ olan $p_1, p_2 \le p$ vardır. $\check{a} \in \tau$ önermesini karara bağlayan bir $q' \le q$ alalım. $q'$, $\check{a} \in \tau$ önermesini zorluyorsa $G' \times H'$, $(p_2, q') \in G' \times H'$ olan bir jenerik filtre olsun. O zaman $a \in \tau_{H'}$ ve $a \notin \sigma_{G'}$ olur. Bu, $\sigma_{G'} = \tau_{H'}$ ile çelişir. $q'$, $\check{a} \notin \tau$ önermesini zorluyorsa aynı şekilde $(p_1, q')$ ikilisini kullanırız.

Demek ki $x = \{a \in A : p \Vdash \check{a} \in \sigma\}$ olur. @thm:fnam-definability gereğince bu küme $M$'dedir, bu ise bir çelişkidir.
:::

@fig:pcar-product teoremdeki modelleri gösterir.

::: figure fig:pcar-product {fig=f9-pcar-product width=0.7}
Dört model. Her ok bir jenerik genişlemedir ve filtresi yanındadır. $M$'den tepeye giden her iki yol aynı modeli verir ve ortadaki iki modelin ortak kümeleri yalnızca $M$'nin kümeleridir.
:::

İkinci adımda “$M[G]$ üzerinde” sözü önemlidir. $H$'nin $M$ üzerinde jenerik olması yeterli değildir.

::: pitfall
$G$, atomsuz bir $\mathbb{P}$ kısmi sıralı kümesi üzerinde $M$'ye göre jenerik ise $G \times G$, $\mathbb{P} \times \mathbb{P}$ üzerinde jenerik değildir. $\{(p, q) : p \perp q\}$ kümesi $\mathbb{P} \times \mathbb{P}$ içinde yoğundur ve $G$ bir filtredir, bu yüzden $G \times G$ onunla kesişmez. İki adımlı biçimde: $G$, $M[G]$'dedir, bu yüzden $M[G]$ üzerinde jenerik değildir (@prop:fpos-not-in-model).
:::

Hatta $M$ üzerinde öyle $G$ ve $H$ jenerik filtreleri vardır ki $M$'nin hiçbir jenerik genişlemesi ikisini birden içermez. @exr:pcar-no-amalgam bunlardan ikisini kurar.

## Kısmi fonksiyonlardan oluşan bir kısmi sıralı kümeyi bölmek

$I_0, I_1$ ayrık olmak üzere $I = I_0 \cup I_1$ olsun. $p \mapsto (p \restriction I_0, p \restriction I_1)$ dönüşümü şu izomorfizmadır:
$$ \operatorname{Fn}(I, J, \kappa) \cong \operatorname{Fn}(I_0, J, \kappa) \times \operatorname{Fn}(I_1, J, \kappa) . $$ {#eq:pcar-split}

::: example ex:pcar-two-cohen (Bir Cohen gerçek sayısında iki tanesi)
$I = \omega$ olsun, $I_0$ çift sayılar ve $I_1$ tek sayılar olsun. $c$, $M$ üzerinde bir Cohen gerçek sayısı olsun: $\operatorname{Fn}(\omega, 2)$ üzerindeki bir $G$ jenerik filtresi için $c = \bigcup G$. $c_0(n) = c(2n)$ ve $c_1(n) = c(2n + 1)$ olsun. Örneğin $c$, $0, 1, 1, 0, 1, 1, 0, 0$ ile başlıyorsa $c_0$, $0, 1, 1, 0$ ile ve $c_1$, $1, 0, 1, 0$ ile başlar.

Çarpımın her yarısı $\operatorname{Fn}(\omega, 2)$'ye izomorftur. @thm:pcar-product gereğince $c_0$, $M$ üzerinde bir Cohen gerçek sayısıdır ve $c_1$, $M[c_0]$ üzerinde bir Cohen gerçek sayısıdır. $c_0$'ın $M[c_1]$ üzerinde bir Cohen gerçek sayısı olduğu da doğrudur. Son olarak $M[c] = M[c_0][c_1]$ ve $M[c_0] \cap M[c_1] = M$ olur.

Şimdi bunu öbür taraftan okuyun. Bir Cohen gerçek sayısı, sonra da yeni model üzerinde ikinci bir tane eklerseniz, bir Cohen gerçek sayısı ikisinin işini birden yapmış olur. $M[c_0]$'dan sonra her zaman gelecek bir gerçek sayı daha vardır: $M \subsetneq M[c_0] \subsetneq M[c]$.
:::

Aynı şekilde $\operatorname{Fn}(\omega_2 \times \omega, 2)$, her $\alpha < \omega_2$ için $\alpha$'dan önceki satırlara ve geri kalana bölünür. Bu yüzden $M[G]$, $M[G_\alpha]$'nın bir genişlemesidir; burada $G_\alpha$ ilk $\alpha$ satırı bilir ve $g_\alpha$ satırı $M[G_\alpha]$ üzerinde bir Cohen gerçek sayısıdır. Bölüm 8 ve 11 bunu tekrar tekrar kullanır. $M[G]$ içindeki bir küme sıklıkla küçük bir parçanın modelinde zaten bulunur ve kısmi sıralı kümenin geri kalanı aynı türden bir kısmi sıralı kümedir.

::: check chk:pcar-product
1. $\mathbb{Q}$'nun yalnızca $\mathbb{1}$ elemanı olsun. @thm:pcar-product ne söyler?
2. @ex:pcar-two-cohen örneğinde $2$ modülüne göre $d(n) = c_0(n) + c_1(n)$ olsun. $d \notin M[c_0]$ olduğunu gösterin.
3. İki $\kappa$-kapalı kısmi sıralı kümenin çarpımı $\kappa$-kapalı mıdır?
4. $c$ bir Cohen gerçek sayısı olsun ve $c'(n) = 1 - c(n)$ olsun. $c'$, $M$ üzerinde bir Cohen gerçek sayısı mıdır? $M[c]$ üzerinde de öyle midir?
:::
