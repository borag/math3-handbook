---
title: "Noktasal formül"
source: content/F6-category-theory/11-kan-extensions/03-kan-pointwise.md
source_hash: "e19cd460"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Kan genişlemelerini virgül kategorileri üzerinden kolimitler olarak hesaplar ve @sec:kan-induced kısmındaki $G$-kümelerini yeniden bulur.

## Bir nesne üzerindeki virgül kategorileri

$K \colon \mathcal{C} \to \mathcal{D}$ bir funktör, $d$ de $\mathcal{D}$'nin bir nesnesi olsun. $(K \downarrow d)$ virgül kategorisinin nesneleri, $\mathcal{C}$'nin bir $c$ nesnesi ile bir $a \colon K(c) \to d$ morfizmasından oluşan $(c, a)$ ikilileridir. Bir $(c, a) \to (c', a')$ morfizması, $\mathcal{C}$'nin $a' \circ K(h) = a$ olan bir $h \colon c \to c'$ morfizmasıdır. $(d \downarrow K)$ virgül kategorisi, @def:aft-comma tanımındaki $(X \downarrow G)$ kategorisinin $X = d$ ve $G = K$ durumudur: nesneleri $a \colon d \to K(c)$ olan $(c, a)$ ikilileridir.

$P_d \colon (K \downarrow d) \to \mathcal{C}$ izdüşümü $(c, a)$'yı $c$'ye gönderir. Bir $g \colon d \to d'$ morfizması, $(K \downarrow d)$'den $(K \downarrow d')$'ye giden ve izdüşümlerle değişmeli olan $(c, a) \mapsto (c, g \circ a)$ funktörünü verir. Formülün fikri şudur: $(\operatorname{Lan}_K F)(d)$, $K$'nin görüntüsünden $d$'ye ulaşmanın her $a$ yolu için $F(c)$'den bir morfizma almalıdır ve daha fazlasını almamalıdır.

## Formül

::: definition def:kan-pointwise (Noktasal Kan genişlemesi)
$(L, \eta)$, $F \colon \mathcal{C} \to \mathcal{E}$'nin $K$ boyunca bir sol Kan genişlemesi olsun. $\mathcal{D}$'nin her $d$ nesnesi için şu morfizmalar
$$ \lambda_{(c, a)} = L(a) \circ \eta_c \colon F(c) \to L(d) , \qquad (c, a) \in (K \downarrow d) , $$
$F \circ P_d$ üzerinde bir kokoni oluşturur. Bu kokoni her $d$ için bir kolimit olduğunda genişlemeye **noktasal Kan genişlemesi** (pointwise Kan extension) denir. Dual olarak, bir $(R, \varepsilon)$ sağ Kan genişlemesi, $(d \downarrow K)$ içindeki $(c, a)$'lar için $\varepsilon_c \circ R(a) \colon R(d) \to F(c)$ morfizmaları her $d$ için bir limit oluşturduğunda noktasaldır.
:::

::: lean def:kan-pointwise
:::

Morfizmalar bir kokoni oluşturur: $h \colon (c, a) \to (c', a')$ için $\eta$'nın doğallığı $L(a') \circ \eta_{c'} \circ F(h) = L(a') \circ L(K(h)) \circ \eta_c = L(a) \circ \eta_c$ verir. Demek ki noktasal bir Kan genişlemesi şunu sağlar:
$$ (\operatorname{Lan}_K F)(d) = \operatorname{colim}_{(c, a) \in (K \downarrow d)} F(c) , \qquad (\operatorname{Ran}_K F)(d) = \lim_{(c, a) \in (d \downarrow K)} F(c) . $$ {#eq:kan-pointwise}

::: theorem thm:kan-pointwise (Noktasal formül)
$\mathcal{C}$ küçük ve $\mathcal{D}$ yerel olarak küçük olmak üzere $K \colon \mathcal{C} \to \mathcal{D}$ ve $F \colon \mathcal{C} \to \mathcal{E}$ funktörler olsun. $\mathcal{D}$'nin her $d$ nesnesi için $(L(d), \lambda^d)$, $F \circ P_d$'nin bir kolimiti olsun. O zaman, değerleri bunlar olan ve her $g \colon d \to d'$ için $L(g) \circ \lambda^d_{(c, a)} = \lambda^{d'}_{(c, g \circ a)}$ eşitliğini sağlayan tek bir $L$ funktörü vardır. $\eta_c = \lambda^{K(c)}_{(c, 1_{K(c)})}$ ile $(L, \eta)$ ikilisi, $F$'nin $K$ boyunca noktasal bir sol Kan genişlemesidir. Dual olarak, $(d \downarrow K)$ kategorileri üzerinden limitler noktasal bir sağ Kan genişlemesi verir.
:::

::: proof
$g \colon d \to d'$ için $\lambda^{d'}_{(c, g \circ a)}$ morfizmaları $F \circ P_d$ üzerinde bir kokoni oluşturur, dolayısıyla belirtilen özelliği taşıyan tek bir $L(g)$ vardır. Bir kolimit üzerinden çarpanlara ayırmaların tekliği $L(g' \circ g) = L(g') \circ L(g)$ ve $L(1_d) = 1_{L(d)}$ verir. $\mathcal{C}$'deki $f \colon c \to c'$ için $f$ morfizması, $(K \downarrow K(c'))$ içinde $(c, K(f))$'den $(c', 1_{K(c')})$'ye gider. Demek ki $L(K(f)) \circ \eta_c = \lambda^{K(c')}_{(c, K(f))} = \eta_{c'} \circ F(f)$ olur ve $\eta$ doğaldır. Ayrıca $L(a) \circ \eta_c = \lambda^d_{(c, a)}$ olur, dolayısıyla @def:kan-pointwise tanımındaki kokoni $\lambda^d$ kolimitidir.

$S \colon \mathcal{D} \to \mathcal{E}$ bir funktör, $\alpha \colon F \Rightarrow S \circ K$ olsun. $h \colon (c, a) \to (c', a')$ için $S(a') \circ \alpha_{c'} \circ F(h) = S(a') \circ S(K(h)) \circ \alpha_c = S(a) \circ \alpha_c$ olur. Demek ki $S(a) \circ \alpha_c$ morfizmaları $F \circ P_d$ üzerinde bir kokoni oluşturur ve tek bir $\beta_d \colon L(d) \to S(d)$ için $\beta_d \circ \lambda^d_{(c, a)}$ biçiminde çarpanlara ayrılır. $g \colon d \to d'$ için $S(g) \circ \beta_d$ ve $\beta_{d'} \circ L(g)$ morfizmaları her $\lambda^d_{(c, a)}$ üzerinde uyuşur, çünkü ikisi de $S(g \circ a) \circ \alpha_c$ verir. Demek ki eşittirler ve $\beta$ doğaldır. $(c, 1_{K(c)})$'de $\beta_{K(c)} \circ \eta_c = \alpha_c$ buluruz; bu, @eq:kan-left eşitliğidir.

$\beta'$, $\beta' K \circ \eta = \alpha$ olan başka bir dönüşüm olsun. O zaman $\beta'_d \circ \lambda^d_{(c, a)} = \beta'_d \circ L(a) \circ \eta_c = S(a) \circ \beta'_{K(c)} \circ \eta_c = S(a) \circ \alpha_c$ olur. Demek ki çarpanlara ayırmanın tekliği gereğince $\beta' = \beta$'dır. Sağ Kan genişlemeleri için ispat dual ispattır.
:::

::: lean thm:kan-pointwise
:::

$\mathcal{C}$ küçük ve $\mathcal{D}$ yerel olarak küçük olduğundan $(K \downarrow d)$ kategorileri küçüktür. Demek ki $\mathcal{E}$ kotam olduğunda (@def:lim-complete) her $F$ funktörünün $K$ boyunca noktasal bir sol Kan genişlemesi vardır. $F$'nin iki sol Kan genişlemesi birimlere uyan bir izomorfizmayla izomorftur, dolayısıyla bu durumda $F$'nin $K$ boyunca her sol Kan genişlemesi noktasaldır. $\mathsf{Set}$'te kolimiti @prop:lim-set hesaplar: $(\operatorname{Lan}_K F)(d)$, $x \in F(c)$ olan $((c, a), x)$ ikililerinin, $h \colon (c, a) \to (c', a')$ için $((c, a), x) \sim ((c', a'), F(h)(x))$'in ürettiği denklik bağıntısı farkıyla kümesidir.

$K$ tam sadık olduğunda (@def:fnt-full-faithful) $(c, 1_{K(c)})$ nesnesi $(K \downarrow K(c))$'nin son nesnesidir, çünkü her $a \colon K(c') \to K(c)$, tek bir $h \colon c' \to c$ için $K(h)$'dir. Bir $t$ son nesnesi olan bir kategori üzerinden bir kolimit, $t$'deki değerdir ve oradaki kolimit içermesi $1$'dir. Demek ki tam sadık bir $K$ boyunca noktasal bir sol Kan genişlemesinin $\eta_c$ birimi bir izomorfizmadır ve $\operatorname{Lan}_K F$, izomorfizma farkıyla $F$'nin bir genişlemesidir.

## Örnekler

@fig:kan-comma içindeki resim, iki kısmi sıralı küme arasındaki bir funktör için virgül kategorilerini hesaplar. Kısmi sıralı bir kümede en çok bir $K(c) \to d$ morfizması vardır, dolayısıyla $(K \downarrow d)$, $K(c) \le d$ olan $c$ elemanlarının aynı sıralamayla oluşturduğu kısmi sıralı alt kümedir.

::: figure fig:kan-comma {fig=f6-kan-comma width=0.95}
$x \le z \ge y$ kısmi sıralı kümesinden $0 < 1 < 2$ zincirine giden bir $K$ funktörü için $(K \downarrow d)$ virgül kategorileri. Solda: $K(x) = 0$, $K(y) = 1$ ve $K(z) = 2$ olan $K$ funktörü. Sağda: nesneleri mürekkeple çizilmiş $(K \downarrow 0)$, $(K \downarrow 1)$ ve $(K \downarrow 2)$ virgül kategorileri. Bunların $1$, $2$ ve $3$ nesnesi ve $1$, $2$ ve $5$ morfizması vardır. $(K \downarrow 1)$ kategorisi ayrıktır ve $(K \downarrow 2)$'nin son nesnesi $z$'dir, dolayısıyla her $F$ için $(\operatorname{Lan}_K F)(1) = F(x) \sqcup F(y)$ ve $(\operatorname{Lan}_K F)(2) = F(z)$ olur. Program, $F(x) = \{0\}$ ve $F(y) = F(z) = \{0, 1\}$ olan $F$'yi alır; burada $F(x \le z)$, $0$'ı $0$'a gönderir ve $F(y \le z)$ birim fonksiyondur. $\operatorname{Lan}_K F$ ve $\operatorname{Ran}_K F$'yi hesaplar ve eleman sayılarını $1$, $3$, $2$ ve $1$, $2$, $2$ bulur.
:::

Üç örnek daha formülü önceki sonuçlarla karşılaştırarak kontrol eder.

1. *Kolimitler.* $! \colon \mathcal{C} \to \mathsf{1}$ boyunca $(! \downarrow \ast) \to \mathcal{C}$ izdüşümü bir izomorfizmadır, dolayısıyla @eq:kan-pointwise, @prop:kan-limits önermesindeki gibi, $\operatorname{colim} F$ verir.
2. *Birim funktör.* $1_{\mathcal{C}}$ boyunca formül yine $F$'yi verir (@exr:kan-comma-identity).
3. *İndüklenmiş $G$-kümeleri.* $i \colon \mathsf{B}H \to \mathsf{B}G$ boyunca $(i \downarrow \ast)$'ın nesneleri $g \in G$ elemanlarıdır ve bir $g' \to g$ morfizması, $g h = g'$ olan bir $h \in H$'dir. Demek ki $\mathsf{Set}$'teki kolimit, $(g h, x) \sim (g, h \cdot x)$ farkıyla $G \times X$'tir; bu, @eq:kan-induced bağıntısıdır ve $g'$, $[g, x] \mapsto [g' g, x]$ ile etki eder. Dual olarak, $(\ast \downarrow i)$'de her $h \in H$ için bir $g \to h g$ morfizması vardır ve limiti, $x_{h g} = h \cdot x_g$ olan $(x_g)$ ailelerinin kümesi, yani $\operatorname{Hom}_H(G, X)$'tir.

::: check chk:kan-pointwise
1. @fig:kan-comma içindeki $K$ funktörü için $(0 \downarrow K)$'nin nesnelerini ve morfizmalarını listeleyin. $|F(x)| = |F(y)| = |F(z)| = 2$ iken ve $F(x) \to F(z)$ ile $F(y) \to F(z)$ fonksiyonlarının ikisi de birim fonksiyonken $(\operatorname{Ran}_K F)(0)$'ı hesaplayın.
2. Hiçbir $c$ için bir $K(c) \to d$ morfizması olmadığını varsayın. $(\operatorname{Lan}_K F)(d)$'yi bulun.
3. $G = \mathbb{Z}/2$ ve $H = \{0\}$ olsun. $|X| = 3$ için $|(\operatorname{Lan}_i X)(\ast)|$ ve $|(\operatorname{Ran}_i X)(\ast)|$ sayılarını formülle bulun.
:::
