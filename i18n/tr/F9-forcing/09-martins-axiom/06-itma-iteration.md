---
title: Birçok adım
source: content/F9-forcing/09-martins-axiom/06-itma-iteration.md
source_hash: "aa4e0c8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki adım bir adımdır. Buna göre üç adım da bir adımdır, her sonlu sayıda adım da öyledir. Martin aksiyomunun bir modeli için $\kappa \ge \aleph_2$ olmak üzere $\kappa$ adıma ihtiyacımız var ve soru, bir limitte ne yapılacağıdır. ZFC'nin sayılabilir geçişken bir $M$ modelinde çalışıyoruz.

## Sonlu destekli yinelemeler

Uzun bir yinelemenin koşulları fonksiyonlardır. $p(\beta)$ değeri, $p$'nin $\beta$ adımı hakkında söylediği şeydir. Bu değer bir addır ve $p$'nin $\beta$'dan önceki kısmı, bu adın o adımdaki kısmi sıralı kümenin bir elemanı olduğunu bilir.

::: definition def:itma-iteration (Sonlu destekli yinelemeli zorlama)
$\delta$, $M$'nin bir ordinali olsun. *Sonlu destekli*, $\delta$ uzunluğunda **yinelemeli zorlama** (iterated forcing), $M$ içindeki iki diziden oluşur: $(\mathbb{P}_\alpha)_{\alpha \le \delta}$ ve $(\dot{\mathbb{Q}}_\beta)_{\beta < \delta}$. $\alpha \le \delta$ için $\mathbb{P}_\alpha$ bir zorlama kısmi sıralı kümesidir ve elemanları, tanım kümesi $\alpha$ olan fonksiyonlardır. $\beta < \delta$ için $\dot{\mathbb{Q}}_\beta$, bir kısmi sıralı küme için bir $\mathbb{P}_\beta$-adıdır; sıralamasının adı $\dot{\le}_\beta$, en büyük elemanının adı $\dot{\mathbb{1}}_\beta \in \operatorname{dom}(\dot{\mathbb{Q}}_\beta)$ olur. Aşağıdaki kurallar geçerlidir.

1. $\mathbb{P}_0 = \{\emptyset\}$.
2. $\beta + 1$ üzerindeki bir $p$ fonksiyonu ancak ve ancak $p \restriction \beta \in \mathbb{P}_\beta$, $p(\beta) \in \operatorname{dom}(\dot{\mathbb{Q}}_\beta)$ ve $p \restriction \beta \Vdash p(\beta) \in \dot{\mathbb{Q}}_\beta$ ise $\mathbb{P}_{\beta + 1}$ içindedir.
3. $\alpha$ bir limit ise, $\alpha$ üzerindeki bir $p$ fonksiyonu ancak ve ancak her $\beta < \alpha$ için $p \restriction \beta \in \mathbb{P}_\beta$ ve sonlu sayıda $\beta < \alpha$ dışında hepsi için $p(\beta) = \dot{\mathbb{1}}_\beta$ ise $\mathbb{P}_\alpha$ içindedir.
4. $p, p' \in \mathbb{P}_\alpha$ için $p' \le p$ ancak ve ancak şu koşul sağlanıyorsa geçerlidir:
$$ p' \restriction \beta \Vdash p'(\beta) \mathrel{\dot{\le}_\beta} p(\beta) \quad \text{her ordinal için: } \beta < \alpha . $$ {#eq:itma-iteration-order}

$p$'nin *desteği* $\operatorname{supp}(p) = \{\beta : p(\beta) \ne \dot{\mathbb{1}}_\beta\}$ kümesidir. $\mathbb{P}_\delta$'ya $\dot{\mathbb{Q}}_\beta$ adlarının bir **sonlu destekli yineleme**si (finite support iteration) de deriz.
:::

Tümevarımla bütün destekler sonludur. Bir $\dot{\mathbb{Q}}_\beta$ adları listesi yinelemeyi özyinelemeyle belirler ve $\dot{\mathbb{Q}}_\beta$, $\mathbb{P}_\beta$'ya bağlı olabilir. Kural 2 gereğince $p \mapsto (p \restriction \beta, p(\beta))$ dönüşümü, $\mathbb{P}_{\beta + 1}$'den $\mathbb{P}_\beta * \dot{\mathbb{Q}}_\beta$ üzerine bir izomorfizmadır.

::: example ex:itma-cohen-iteration (Eski bir kısmi sıralı küme yeni bir biçimde)
Her $\dot{\mathbb{Q}}_\beta$, $\operatorname{Fn}(\omega, 2)$'nin kanonik adı olsun ve $\delta = \kappa$ bir kardinal olsun. $\mathbb{P}_\kappa$'nın bir $p$ koşulu, $p(\beta) = \check{s}_\beta$ ve $s_\beta \in \operatorname{Fn}(\omega, 2)$ olan bir fonksiyondur; burada yalnızca sonlu sayıda $s_\beta$ boş değildir. $s(\beta, n) = s_\beta(n)$ dersek $s$, $\kappa \times \omega$'dan $2$'ye sonlu bir kısmi fonksiyon olur. Buna göre $\mathbb{P}_\kappa$, Bölüm 6'daki kısmi sıralı küme olan $\operatorname{Fn}(\kappa \times \omega, 2)$'ye izomorftur.
:::

## Kısıtlamalar

Yinelemeler hakkında ihtiyacımız olan her şey bir lemmadadır. $\beta \le \alpha$ ve $p \in \mathbb{P}_\beta$ için $i_{\beta\alpha}(p)$, $\alpha$ üzerinde $p$'yi $\dot{\mathbb{1}}_\gamma$ değerleriyle, $\beta \le \gamma < \alpha$ için genişleten fonksiyon olsun.

::: lemma lem:itma-restriction (Kısıtlama ve genişletme)
$\beta \le \alpha \le \delta$ olsun.

1. $p \in \mathbb{P}_\alpha$ ve $r \in \mathbb{P}_\beta$ olsun, $r \le p \restriction \beta$ sağlansın. O zaman $\beta$ üzerinde $r$, $\alpha$'nın geri kalanında $p$ olan fonksiyon, $\mathbb{P}_\alpha$ içinde $p$'yi genişleten bir koşuldur.
2. $p, p' \in \mathbb{P}_\alpha$ olsun. $p \restriction \beta$ ve $p' \restriction \beta$, $\mathbb{P}_\beta$ içinde bağdaşıyorsa ve $\operatorname{supp}(p) \cap \operatorname{supp}(p') \subseteq \beta$ ise $p$ ve $p'$ bağdaşır.
3. $i_{\beta\alpha}: \mathbb{P}_\beta \to \mathbb{P}_\alpha$ dönüşümü bir tam gömmedir.
4. $G$, $\mathbb{P}_\alpha$ üzerinde $M$'ye göre jenerik olsun. O zaman $G_\beta = \{p \restriction \beta : p \in G\}$, $\mathbb{P}_\beta$ üzerinde $M$'ye göre jeneriktir. $p \in \mathbb{P}_\beta$ için $p \in G_\beta$ ancak ve ancak $i_{\beta\alpha}(p) \in G$ ise geçerlidir. Ayrıca $M[G_\beta] \subseteq M[G]$ olur.
:::

::: proof
*Madde 2.* $r$, $p \restriction \beta$ ve $p' \restriction \beta$ koşullarının ortak bir genişlemesi olsun. $q$, $\beta$ üzerinde $r$ olsun. $\beta \le \gamma < \alpha$ için, $\gamma \in \operatorname{supp}(p)$ ise $q(\gamma) = p(\gamma)$, değilse $q(\gamma) = p'(\gamma)$ olsun. $\gamma$ üzerinde tümevarımla, $\beta \le \gamma \le \alpha$ için $q \restriction \gamma$'nın $p \restriction \gamma$ ve $p' \restriction \gamma$ altında bir koşul olduğunu gösterelim. $\gamma = \beta$ için bu, $r$'nin seçimidir. Bir limitte bu, önceki adımlardan çıkar, çünkü $q$'nun desteği sonludur. Önerme $\gamma$ için doğru olsun. O zaman $q \restriction \gamma$, $p(\gamma)$ ve $p'(\gamma)$'nın $\dot{\mathbb{Q}}_\gamma$ içinde olmasını zorlar. Bu ikisinden en az biri $\dot{\mathbb{1}}_\gamma$'dır ve $q(\gamma)$ öbürüdür. Buna göre $q \restriction \gamma$, $q(\gamma)$'nın her ikisinin altında olmasını zorlar ve önerme $\gamma + 1$ için doğrudur.

*Madde 1.* Bu, madde 2'deki kurmanın $p' = i_{\beta\alpha}(r)$ için olanıdır.

*Madde 3.* @eq:itma-iteration-order gereğince dönüşüm sıralamayı korur. $q$, $i_{\beta\alpha}(p)$ ve $i_{\beta\alpha}(p')$ koşullarının ortak bir genişlemesi ise $q \restriction \beta$, $p$ ve $p'$ koşullarını genişletir. $q \in \mathbb{P}_\alpha$ olsun. O zaman $q \restriction \beta$, $q$'nun bir indirgemesidir: $r \le q \restriction \beta$ ise madde 1'deki koşul $q$'yu ve $i_{\beta\alpha}(r)$'yi genişletir.

*Madde 4.* @lem:fpos-dense-embedding madde 1 gereğince $G' = \{p \in \mathbb{P}_\beta : i_{\beta\alpha}(p) \in G\}$ kümesi, $\mathbb{P}_\beta$ üzerinde $M$'ye göre jeneriktir. $p \in G'$ ise $p$, $i_{\beta\alpha}(p) \in G$ koşulunun kısıtlamasıdır. $q \in G$ ise $q \le i_{\beta\alpha}(q \restriction \beta)$ olur, bu yüzden $q \restriction \beta \in G'$ olur. Dolayısıyla $G' = G_\beta$. Bu küme $M[G]$ içindedir ve @thm:fnam-extension bize $M[G_\beta] \subseteq M[G]$ verir.
:::

Buna göre $\mathbb{P}_\delta$ üzerindeki jenerik bir $G$ filtresi şu model kulesini verir:
$$ M = M[G_0] \subseteq M[G_1] \subseteq \dots \subseteq M[G_\beta] \subseteq M[G_{\beta + 1}] \subseteq \dots \subseteq M[G_\delta] . $$ {#eq:itma-tower}
@thm:itma-two-step gereğince $M[G_{\beta + 1}] = M[G_\beta][H_\beta]$ olur; burada $H_\beta$, $\dot{\mathbb{Q}}_\beta$'nın değeri üzerinde $M[G_\beta]$'ya göre jeneriktir. $H_\beta$, $p \in G$ için $p(\beta)_{G_\beta}$ değerlerinden oluşur. @fig:itma-iteration bu kuleyi gösteriyor.

::: figure fig:itma-iteration {fig=f9-itma-iteration width=0.95}
Düzenli $\kappa$ uzunluğundaki bir yinelemenin modellerinin kulesi. $M[G_\beta]$'dan $M[G_{\beta + 1}]$'e giden adım bir $H_\beta$ filtresi ekler. Son modelin bir gerçek sayısı, daha önceki bir modelde zaten vardır.
:::

## Zincir koşulu

::: theorem thm:itma-ccc-iteration (Sonlu destekli yinelemeler için ccc)
$\mathbb{P}_\delta$, $M$ içinde $\dot{\mathbb{Q}}_\beta$ adlarının sonlu destekli bir yinelemesi olsun. Her $\beta < \delta$ için $\mathbb{P}_\beta$'nın en büyük elemanının, $\dot{\mathbb{Q}}_\beta$'nın ccc'yi sağlamasını zorladığını varsayalım. O zaman her $\alpha \le \delta$ için $\mathbb{P}_\alpha$, $M$ içinde ccc'yi sağlar.
:::

::: proof
$M$ içinde $\alpha$ üzerinde tümevarım kullanırız. $\mathbb{P}_0$ kısmi sıralı kümesinin tek bir elemanı vardır. $\mathbb{P}_{\beta + 1}$, $\mathbb{P}_\beta * \dot{\mathbb{Q}}_\beta$'ya izomorf olduğu için ardıl adımı @thm:itma-ccc-two-step ile verilir.

$\alpha$ bir limit olsun ve $(p_\xi)_{\xi < \omega_1}$, $\mathbb{P}_\alpha$ içinde bir koşullar ailesi olsun. Bunlardan ikisinin bağdaştığını gösterelim. Destekler sonlu kümelerdir. @lem:cnch-delta-system gereğince sayılamaz bir $J \subseteq \omega_1$ ve sonlu bir $R$ kümesi vardır ki şu sağlanır:
$$ \operatorname{supp}(p_\xi) \cap \operatorname{supp}(p_\eta) = R \quad \text{şu indislerin hepsi için: } \xi \ne \eta \text{, indis kümesi } J . $$
$R$ sonlu ve $\alpha$ bir limit olduğu için $R \subseteq \beta$ olan bir $\beta < \alpha$ vardır. Tümevarım hipotezi gereğince $\mathbb{P}_\beta$, ccc'yi sağlar. Buna göre $J$ içinde öyle $\xi \ne \eta$ vardır ki $p_\xi \restriction \beta$ ve $p_\eta \restriction \beta$ eşittir ya da bağdaşır. @lem:itma-restriction madde 2 gereğince $p_\xi$ ve $p_\eta$ koşulları bağdaşır.
:::

@fig:itma-support limit adımını gösteriyor. İspat, kofinalitesi ne olursa olsun her limit için aynıdır.

::: figure fig:itma-support {fig=f9-itma-support width=0.95}
Bir yinelemenin, her satırda bir tane olmak üzere dört koşulu ve bunların sonlu destekleri. Destekler bir Δ-sistemi oluşturur. Kök $\beta$'nın altındadır ve $\beta$'dan ötede hiçbir iki destek kesişmez. Bu yüzden iki koşul, $\beta$'nın altındaki kısımları bağdaştığı anda bağdaşır.
:::

## Bir gerçek sayı erken ortaya çıkar

Bir limit adımında yeni kümeler ortaya çıkabilir. $M[G_\omega]$ modeli genel olarak $M[G_n]$ modellerinin birleşiminden daha büyüktür. Hatta sonlu destekli $\omega$ tane aşikâr olmayan adım her zaman yeni bir Cohen gerçek sayısı ekler (@exr:itma-limit-cohen). Uzunluğun kofinalitesi büyükse bu, son adıma zarar vermez.

::: lemma lem:itma-reals-last-stage (Küçük kümeler erken ortaya çıkar)
$\kappa$, $M$ içinde sayılamaz bir düzenli kardinal olsun. $\mathbb{P}_\kappa$, $M$ içinde ccc'yi sağlayan, $\kappa$ uzunluğunda sonlu destekli bir yineleme olsun ve $G$, $\mathbb{P}_\kappa$ üzerinde $M$'ye göre jenerik olsun. $\mu < \kappa$ bir ordinal olsun ve $X \in M[G]$, $\mu$'nün bir alt kümesi olsun. O zaman en az bir $\alpha < \kappa$ için $X \in M[G_\alpha]$ olur.
:::

::: proof
@prop:fnam-nice-names gereğince $X$, bir güzel adın değeridir. Bu ad, $M$ içinde antizincirlerden oluşan bir $(C_\xi)_{\xi < \mu}$ dizisiyle verilir ve şu geçerlidir:
$$ X = \{\xi < \mu : G \cap C_\xi \ne \emptyset\} . $$ {#eq:itma-nice-value}
$M$ içinde çalışalım. Her $C_\xi$ sayılabilirdir ve içindeki her koşulun desteği sonludur. Buna göre bütün bu desteklerin $S$ birleşiminin en çok $\max(|\mu|, \aleph_0) < \kappa$ elemanı vardır (@thm:crd-union-bound). $\kappa$ düzenli olduğu için $S \subseteq \kappa$ kümesi bir $\alpha < \kappa$ ile sınırlıdır (@lem:cof-bounded).

$p \in C_\xi$ olsun. $p$'nin desteği $\alpha$ tarafından kapsanır, bu yüzden $p = i_{\alpha\kappa}(p \restriction \alpha)$ olur. @lem:itma-restriction madde 4 gereğince $p \in G$ ancak ve ancak $p \restriction \alpha \in G_\alpha$ ise geçerlidir. Buna göre $X$, en az bir $p \in C_\xi$ için $p \restriction \alpha \in G_\alpha$ olan bütün $\xi < \mu$ ordinallerinin kümesidir. Bu küme $M[G_\alpha]$ içindedir.
:::

$\mu = \omega$ için bu, son modelin her gerçek sayısının daha önceki bir modelde olduğunu söyler. Sonraki kısım bu lemmayı, büyüklüğü $\kappa$'dan küçük olan kısmi sıralı kümelerin kodları için kullanır. Lemma büyük kümeler için genel olarak yanlıştır, örneğin $G$'nin kendisi için.

::: check chk:itma-iteration
1. @ex:itma-cohen-iteration içinde $p$, $\{((0, 3), 1), ((5, 0), 0), ((5, 2), 1)\}$ kısmi fonksiyonuna karşılık gelen koşul olsun. $\operatorname{supp}(p)$ ve $p \restriction 5$ nedir?
2. @thm:itma-ccc-iteration ispatı, $\alpha$'nın bir limit olduğunu nerede kullanır?
3. Küçük kümeler hakkındaki lemma $\omega$ uzunluğu için neden yanlıştır? İspatta $\kappa$'nın düzenli ve sayılamaz olduğu yere bakın.
4. $p \in \mathbb{P}_\alpha$ ve $\operatorname{supp}(p) \subseteq \beta$ olsun. Neden $p = i_{\beta\alpha}(p \restriction \beta)$ olur?
:::
