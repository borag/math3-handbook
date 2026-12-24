---
title: "Yapı teoremi"
source: content/G17-geometric-group-theory/06-bass-serre-theory/05-bsth-structure.md
source_hash: "370919e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir gruplar çizgesi bir grup ve bir ağaç verir. Şimdi bir ağaç üzerinde etki eden bir grupla başlıyor ve gruplar çizgesini buradan okuyoruz.

## Ağaçtan gruba geri dönüş

$G$, bir $T$ ağacı üzerinde ters çevirme olmadan etki etsin ve ayrıtların $G$ tarafından korunan yönleri olsun. $Y = G \backslash T$ olsun. Üç şey seçeriz.

- *Köşeler.* $T_0$, @lem:bsth-lift içindeki gibi bir alt ağaç olsun. Görüntüsü $Y_0$, $Y$'nin bir maksimal ağacıdır. $Y$'nin bir $v$ köşesi için $\tilde{v}$, $T_0$'ın bu köşe üzerindeki köşesi, $G_v$ de $\tilde{v}$ köşesinin sabitleyeni olsun.
- *Ayrıtlar.* $Y$'nin bir $e$ ayrıtı için $\tilde{e}$, $T$'nin bu ayrıt üzerinde olan ve $T_0$ içinde başlayan bir ayrıtı olsun. $Y_0$ içindeki $e$ için $T_0$ içindeki ayrıtı alırız. $G_e$, $\tilde{e}$ ayrıtının sabitleyeni olsun.
- *Elemanlar.* $\tilde{e}$ ayrıtının bitişi, $w = e_+$ olmak üzere $\tilde{w}$ köşesinin yörüngesindedir. $t_e \in G$ elemanını bu bitiş $t_e\tilde{w}$ olacak şekilde seçin; $Y_0$ içindeki $e$ için $t_e = 1$ olsun.

Şimdi $G_e$, $\tilde{e}$ ayrıtının başlangıcını sabit bırakır, bu yüzden $\alpha_e \colon G_e \to G_{e_-}$ olarak içerme dönüşümü alınabilir. $G_e$ ayrıca $t_e\tilde{w}$ köşesini de sabit bırakır, bu yüzden $\omega_e(c) = t_e^{-1}ct_e$ elemanı $G_{e_+}$ içindedir. Bu bir $(\mathcal{G}, Y)$ gruplar çizgesidir ve @eq:bsth-relations bağıntıları $G$ içinde sağlanır. Demek ki her $G_v$ üzerinde içerme olan ve $t_e$ harfini $t_e$ elemanına gönderen bir $\Phi \colon \pi_1(\mathcal{G}, Y_0) \to G$ homomorfizması vardır.

::: theorem thm:bsth-structure (Yapı teoremi) {lean="none: Mathlib has no graphs of groups"}
$\Phi$ bir izomorfizmadır ve $T$, $T(\mathcal{G})$ Bass-Serre ağacına izomorftur. Özel olarak, $G \backslash T$ iki farklı ucu olan bir $e$ ayrıtı ise $G = G_{e_-} *_{G_e} G_{e_+}$ olur. Bir ilmek ise $G$, $G_v$'nin bir HNN genişlemesidir.
:::

::: proof
$\pi_1(\mathcal{G}, Y_0)$ yerine $\pi$ yazarız ve bir $f \colon T(\mathcal{G}) \to T$ dönüşümünü $xG_v \mapsto \Phi(x)\tilde{v}$ ve $x\alpha_e(G_e) \mapsto \Phi(x)\tilde{e}$ ile tanımlarız. Bu dönüşüm iyi tanımlıdır ve başlangıçları korur. Bitişleri de korur, çünkü $xt_eG_{e_+}$ köşesi $\Phi(x)t_e\tilde{w}$ köşesine, yani $\Phi(x)\tilde{e}$ ayrıtının bitişine gider. Ayrıca $x \in \pi$ için $f(xy) = \Phi(x)f(y)$ olur.

*$f$ birebirdir.* @lem:bsth-local gereğince bir köşedeki ayrıtlara bakmak yeter ve köşe olarak $G_v$'yi alabiliriz. Orada başlayan iki ayrıt, $g, g' \in G_v$ olmak üzere $g\alpha_e(G_e)$ ve $g'\alpha_{e'}(G_{e'})$ biçimindedir. $g\tilde{e} = g'\tilde{e}'$ ise $e = e'$ ve $g^{-1}g' \in G_e$ olur, bu yüzden ayrıtlar eşittir. Orada biten iki ayrıt, $g, g' \in G_v$ olmak üzere $gt_e^{-1}\alpha_e(G_e)$ ve $g't_{e'}^{-1}\alpha_{e'}(G_{e'})$ biçimindedir. Görüntüleri aynıysa $e = e'$ ve $t_eg^{-1}g't_e^{-1} \in G_e$ olur. Demek ki $g^{-1}g' \in \omega_e(G_e)$ olur ve ayrıtlar yine eşittir.

*$f$ örtendir.* Olmadığını varsayalım. Görüntü $T_0$'ı içerir, bu yüzden $T$'nin öyle bir $d$ ayrıtı vardır ki kendisi görüntüde değildir ama uçlarından biri görüntüdedir. $\Phi(\pi)$'nin bir elemanıyla ötelemeden sonra bu uç $\tilde{v} \in T_0$ olur. $g \in G$ olmak üzere $d = g\tilde{e}$ olsun. $d$, $\tilde{v}$ köşesinde başlıyorsa $\tilde{e}$ de $\tilde{v}$ köşesinde başlar ve $g \in G_v \subseteq \Phi(\pi)$ olur. $d$, $\tilde{v} = gt_e\tilde{w}$ köşesinde bitiyorsa $\tilde{w} = \tilde{v}$ ve $gt_e \in G_v$ olur. Demek ki yine $g \in \Phi(\pi)$ olur. Her iki durumda da $d$ görüntüdedir, bu bir çelişkidir.

*$\Phi$ bir izomorfizmadır.* $g \in G$ için $g\tilde{v}$ köşesi, bir $x \in \pi$ için $f(xG_v) = \Phi(x)\tilde{v}$ köşesidir. Demek ki $g \in \Phi(x)G_v \subseteq \Phi(\pi)$ olur. $\Phi(x) = 1$ ise $f(xG_v) = \tilde{v} = f(G_v)$ olur, bu yüzden $x \in G_v$ olur. $G_v$ üzerinde $\Phi$ dönüşümü birebirdir, bu yüzden $x = 1$ olur.
:::

Bütün sabitleyenler aşikâr ise bu, @thm:bsth-free teoremidir. Teorem alt grupları da betimler.

::: corollary cor:bsth-subgroups (Alt gruplar) {lean="none: Mathlib has no graphs of groups"}
$G = \pi_1(\mathcal{G})$ ve $H \leq G$ olsun. O zaman $H$, köşe grupları $H \cap gG_vg^{-1}$ biçiminde ve ayrıt grupları $H \cap g\alpha_e(G_e)g^{-1}$ biçiminde olan bir gruplar çizgesinin temel grubudur. Bütün $g$ ve $v$ için $H \cap gG_vg^{-1} = 1$ ise $H$ serbesttir.
:::

::: proof
$H$, $T(\mathcal{G})$ üzerinde etki eder ve sabitleyenler bunlardır. Son iddia @thm:bsth-free teoremidir.
:::

## Sonlu gruplar

::: proposition prop:bsth-finite (Sonlu gruplar bir köşeyi sabit bırakır) {lean="none: Mathlib has no actions on trees"}
Bir ağaç üzerinde ters çevirme olmadan etki eden sonlu bir grup bir köşeyi sabit bırakır. Demek ki $\pi_1(\mathcal{G})$ grubunun her sonlu alt grubu bir köşe grubunun bir eşleniğinin içindedir.
:::

::: proof
Bir $v$ köşesi alın. Yörüngesinin noktaları arasındaki indirgenmiş yollar, grubun koruduğu sonlu bir alt ağaç oluşturur. Derecesi $1$ olan bütün köşeleri ayrıtlarıyla birlikte silin ve en az üç köşe kaldığı sürece bunu yineleyin. Grup bu ağaçların her birini korur. Sonunda bir köşe ya da bir ayrıt kalır. Ters çevirme olmadığından bir köşe sabit kalır.
:::

Örneğin $\mathbb{Z}/2 * \mathbb{Z}/3$ içinde sonlu mertebeli bir eleman, $s$'nin ya da $u$'nun bir kuvvetine eşleniktir. Burulmasız gruplardan oluşan bir gruplar çizgesinin temel grubu da burulmasızdır.

## Serbest çarpımlar

::: theorem thm:bsth-kurosh (Kurosh alt grup teoremi) {lean="none: Mathlib has no theorem on the subgroups of a free product"}
$G$, $G_i$, $i \in I$, gruplarının serbest çarpımı ve $H \leq G$ olsun. Her $i$ için $R_i$, $HgG_i$ çift yan kümelerinin bir temsilciler kümesi olsun ve $1 \in R_i$ olsun. O zaman öyle bir $F_0 \leq H$ serbest alt grubu vardır ki $H$, $F_0$ ile $i \in I$ ve $g \in R_i$ olmak üzere $H \cap gG_ig^{-1}$ gruplarının $H$ içindeki eşleniklerinin serbest çarpımıdır. $H \cap G_i$ gruplarının kendilerinin çarpanlar arasında olmasını sağlayabiliriz.
:::

::: proof
$G$, şu gruplar çizgesinin temel grubudur. Grubu aşikâr olan bir merkez, her $i$ için grubu $G_i$ olan bir köşeye bağlanır. Bütün ayrıt grupları aşikârdır. $T$ bunun ağacı olsun ve $c$, merkezin üzerinde olan ve bütün $G_i$ köşelerine bağlı olan köşe olsun.

@thm:bsth-structure teoremini $H$'nin $T$ üzerindeki etkisine uygularız. Bütün ayrıt grupları aşikârdır, bu yüzden geriye kalan bağıntılar yalnızca maksimal ağacın ayrıtları için $t_e = 1$ bağıntılarıdır. Demek ki $H$, köşe gruplarının ve öbür $t_e$ harfleri üzerindeki $F_0$ serbest grubunun serbest çarpımıdır. Köşe grupları, $T_0$'ın köşelerinin sabitleyenleridir. $c$'nin ötelemeleri için bunlar aşikârdır. $gG_i$ köşesinin sabitleyeni $H \cap gG_ig^{-1}$ grubudur. İki köşe $gG_i$ ve $g'G_i$, ancak ve ancak $HgG_i = Hg'G_i$ ise $H$'nin aynı yörüngesindedir ve o zaman sabitleyenleri $H$ içinde eşleniktir.

$G_i$ köşeleri farklı yörüngelerdedir ve $c$ onları birbirine bağlar. Demek ki bu köşeler ve $c$, her yörüngeden en çok bir köşe içeren bir alt ağaç oluşturur ve $T_0$'ı bunları içerecek şekilde seçebiliriz.
:::

Bu teoreme **Kurosh alt grup teoremi** (Kurosh subgroup theorem) denir. Örneğin $H$, $\mathbb{Z}/2 * \mathbb{Z}/3 \to \mathbb{Z}/2 \times \mathbb{Z}/3$ dönüşümünün çekirdeği olsun. Dönüşüm her iki çarpan üzerinde birebirdir, bu yüzden $H$ bunların bütün eşlenikleriyle yalnızca $1$'de kesişir. Demek ki $H$ serbesttir.

::: check chk:bsth-structure
1. $G$, bir ağaç üzerinde bir köşe yörüngesi ve iki ayrıt yörüngesi olacak şekilde etki etsin ve ayrıtların sabitleyenleri aşikâr olsun. $G$ hangi biçimdedir?
2. $H$, her çarpan üzerinde birebir olan $\mathbb{Z}/2 * \mathbb{Z}/2 * \mathbb{Z}/2 \to \mathbb{Z}/2$ dönüşümünün çekirdeği olsun. $H$ hangi gruptur?
3. $\mathbb{Z}^2$, sonlu grupların bir serbest çarpımının alt grubu mudur?
:::
