---
title: "Gruplar çizgeleri"
source: content/G17-geometric-group-theory/06-bass-serre-theory/04-bsth-graphs.md
source_hash: "4f29471c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir birleştirilmiş serbest çarpım için ağacın bölüm çizgesi bir ayrıttır, bir HNN genişlemesi için ise bir ilmektir. Şimdi herhangi bir çizge alıyor, her köşeye ve her ayrıta bir grup koyuyor ve yapıştırıyoruz.

::: definition def:bsth-graph-of-groups (Gruplar çizgesi)
Bir $(\mathcal{G}, Y)$ **gruplar çizgesi** (graph of groups), bir $Y$ çizgesi ile birlikte her $v$ köşesi için bir $G_v$ grubu, her $e$ ayrıtı için bir $G_e$ grubu ve her ayrıt için iki birebir homomorfizmadan, $\alpha_e \colon G_e \to G_{e_-}$ ve $\omega_e \colon G_e \to G_{e_+}$ homomorfizmalarından oluşur.
:::

::: definition def:bsth-fundamental-group (Gruplar çizgesinin temel grubu)
Bir **gruplar çizgesinin temel grubu** (fundamental group of a graph of groups), $Y$'nin bir $Y_0$ maksimal ağacı ile tanımlanır. $\pi_1(\mathcal{G}, Y_0)$ grubu, bütün $G_v$ grupları ve $Y$'nin her $e$ ayrıtı için bir $t_e$ harfi tarafından üretilir. Bağıntıları şunlardır:
$$ t_e \, \omega_e(c) \, t_e^{-1} = \alpha_e(c) \quad \text{şu elemanlar için: } c \in G_e , \qquad t_e = 1 \quad \text{şu ağacın her } e \text{ ayrıtı için: } Y_0 . $$ {#eq:bsth-relations}
:::

$Y$ iki farklı ucu olan bir ayrıt ise $t_e = 1$ olur ve grup, $G_{e_-} *_{G_e} G_{e_+}$ birleştirilmiş serbest çarpımıdır. $Y$ bir ilmek ise grup, $G_v$'nin $C = \omega_e(G_e)$ ve $D = \alpha_e(G_e)$ ile HNN genişlemesidir. Bütün gruplar aşikâr ise $Y$ çizgesinin temel grubunu, yani $Y_0$ dışındaki ayrıtlar üzerindeki serbest grubu elde ederiz (@thm:svk-graph-free).

::: example ex:bsth-graph (Üç köşe ve dört ayrıt)
@fig:bsth-graph, köşe grupları $\langle x \rangle \cong \mathbb{Z}/4$, $\langle y \rangle \cong \mathbb{Z}/6$ ve $\langle z \rangle \cong \mathbb{Z}/3$ olan bir gruplar çizgesini gösteriyor. Maksimal ağacın ayrıtları $e_1$ ve $e_2$'dir ve bunlar $x^2 = y^3$ ve $y^2 = z$ bağıntılarını verir. $e_3$ ayrıtının grubu aşikârdır ve bu ayrıt hiçbir bağıntı vermez. $e_4$ ilmeğinin grubu $\mathbb{Z}/2$, bağıntısı $t_4x^2t_4^{-1} = x^2$'dir. Temel grup $\langle x, y, t_3, t_4 \mid x^4, y^6, x^2 = y^3, [t_4, x^2] \rangle$ grubudur.
:::

::: figure fig:bsth-graph {fig=g17-bsth-graph width=0.75}
Bir gruplar çizgesi. Kalın ayrıtlar maksimal ağacı oluşturur, ince $e_3$ ve $e_4$ ayrıtları ise $t_3$ ve $t_4$ kararlı harflerini verir.
:::

## Yollar boyunca kelimeler

Bu grubu, sonsuz olanlar da içinde olmak üzere bütün çizgeler için aynı anda incelemek amacıyla Britton lemmasını kullanırız. $P$, bütün $G_v$ gruplarının serbest çarpımı olsun. $F(\mathcal{G})$ *yol grubu*, $P$ ve bütün $t_e$ harfleri tarafından, @eq:bsth-relations içindeki bağıntıların yalnızca birinci türüyle üretilir. Bu grup, $\omega_e(c) \mapsto \alpha_e(c)$ izomorfizmaları için, her ayrıta bir kararlı harf düşecek şekilde $P$'nin bir HNN genişlemesidir. Bu yüzden @thm:bsth-britton bu grupta geçerlidir. Şu kelimeyi alalım:
$$ g_0 \, t_{e_1}^{\varepsilon_1} \, g_1 \cdots t_{e_n}^{\varepsilon_n} \, g_n $$ {#eq:bsth-path-word}
Bu işaretlerle $e_1, \dots, e_n$ ayrıtları $Y$'de $v_0, \dots, v_n$ köşelerinden geçen bir yol ise ve her $k$ için $g_k \in G_{v_k}$ ise, bu kelimeye $v_0$'dan $v_n$'ye bir *yol kelimesi* denir.

::: lemma lem:bsth-path-group (Yol kelimeleri) {lean="none: Mathlib has no graphs of groups"}
Bir $v_0$ köşesini sabit tutalım. O zaman $\pi_1(\mathcal{G}, Y_0)$, $F(\mathcal{G})$'nin $v_0$'dan $v_0$'a yol kelimeleriyle verilen elemanlarından oluşan alt grubuna izomorftur. $G_v$ grupları $\pi_1(\mathcal{G}, Y_0)$'ın alt gruplarıdır. $v_0$'dan $v_0$'a bir yol kelimesi $\pi_1(\mathcal{G}, Y_0)$ içinde $1$ ise $F(\mathcal{G})$ içinde de $1$'dir.
:::

::: proof
Her $v$ köşesi için $p_v$, $Y_0$'da $v_0$'dan $v$'ye giden indirgenmiş yol boyunca $t_e^{\pm 1}$ harflerinin çarpımı olsun. $\sigma(g) = p_v g p_v^{-1}$ tanımını $g \in G_v$ için yapar, ayrıca $\sigma(t_e) = p_{e_-} t_e \, p_{e_+}^{-1}$ tanımlarız. $Y_0$'ın bir $e$ ayrıtı için bu $\sigma(t_e) = 1$ verir ve birinci tür bağıntılar da sağlanır. Demek ki $\sigma$ bir $\pi_1(\mathcal{G}, Y_0) \to F(\mathcal{G})$ homomorfizmasıdır. $\rho$, her üreteci kendisine gönderen, ters yöndeki homomorfizma olsun. O zaman $\rho(p_v) = 1$ olur, bu yüzden $\rho\sigma$ özdeşliktir ve $\sigma$ birebirdir. $\sigma$, $G_v$ üzerinde bir eşlemedir ve $G_v \to P \to F(\mathcal{G})$ birebirdir. Demek ki $G_v$, $\pi_1(\mathcal{G}, Y_0)$'ın bir alt grubudur.

Her $\sigma(g)$ ve her $\sigma(t_e)$, $v_0$'dan $v_0$'a bir yol kelimesidir. Şimdi $v_0$'dan $v_0$'a bir $w$ yol kelimesini $\pi_1(\mathcal{G}, Y_0)$ içinde okuyalım ve $\sigma$'yı uygulayalım. İki harf arasındaki $p_{v_k}^{-1}p_{v_k}$ çarpanları sadeleşir ve $p_{v_0} = 1$'dir. Sonuç, $F(\mathcal{G})$ içinde $w$'dir. Bu, diğer iki iddiayı ispatlar.
:::

Yol kelimelerinin alt grubu $Y_0$'a bağlı değildir. Bu yüzden temel grup, izomorfizma farkıyla, maksimal ağaca bağlı değildir ve $\pi_1(\mathcal{G})$ yazarız.

## Bass-Serre ağacı

::: definition def:bsth-tree (Bass-Serre ağacı)
$G = \pi_1(\mathcal{G}, Y_0)$ olsun. $T(\mathcal{G})$ **Bass-Serre ağacı** (Bass-Serre tree) şu çizgedir. $Y$'nin her $v$ köşesi için $G$'deki $gG_v$ yan kümeleri köşelerdir. $Y$'nin her $e$ ayrıtı için $g\alpha_e(G_e)$ yan kümeleri ayrıtlardır. $g\alpha_e(G_e)$ ayrıtı $gG_{e_-}$ köşesinde başlar ve $gt_eG_{e_+}$ köşesinde biter.
:::

Bitiş köşesi iyi tanımlıdır, çünkü $\alpha_e(c)t_e = t_e\omega_e(c)$. $G$ grubu soldan, ters çevirme olmadan etki eder ve bölüm çizgesi $Y$'dir. Sabitleyenler, $G_v$ ve $\alpha_e(G_e)$ gruplarının eşlenikleridir. Bir ayrıt için Kısım 6.2 ve 6.3'teki ağaçları elde ederiz.

::: theorem thm:bsth-graph-tree (Bass-Serre ağacı bir ağaçtır) {lean="none: Mathlib has no graphs of groups"}
$T(\mathcal{G})$ bir ağaçtır.
:::

::: proof
*Bağlantılıdır.* $G_v$ köşeleri ve $e$'nin $Y_0$'da olduğu $\alpha_e(G_e)$ ayrıtları, $Y_0$'ın bir $\tilde{Y}_0$ kopyasını oluşturur, çünkü bu ayrıtlar için $t_e = 1$'dir. $g \in G_v$ için $\tilde{Y}_0$ ve $g\tilde{Y}_0$ alt ağaçlarının $G_v$ köşesi ortaktır. Bir ayrıt $\tilde{Y}_0$'ı $t_e\tilde{Y}_0$'a birleştirir. Bu yüzden her $s$ üreteci ve her $h \in G$ için $h\tilde{Y}_0$ ve $hs\tilde{Y}_0$ alt ağaçları aynı bileşendedir ve yalnız bir bileşen vardır.

*Devre yoktur.* Uzunluğu $n \geq 1$ olan kapalı bir indirgenmiş yol alalım. Bir ötelemeden sonra bu yol $G_{v_0}$ köşesinde başlar. $hG_v$'de başlayan bir ayrıt, $g \in G_v$ olmak üzere $hg\alpha_e(G_e)$ biçimindedir ve $hgt_eG_{e_+}$ köşesine götürür. $hG_v$'de biten bir ayrıt, bir $g \in G_v$ için $hgt_e^{-1}G_{e_-}$ köşesine geri götürür. Demek ki yolun köşeleri $h_kG_{v_k}$'dir; burada $h_0 = 1$ ve $h_{k+1} = h_kg_kt_{e_{k+1}}^{\varepsilon_{k+1}}$, ayrıca $g_k \in G_{v_k}$'dir. Yol kapalıdır, bu yüzden $v_n = v_0$ ve $h_n \in G_{v_0}$ olur. $g_n = h_n^{-1}$ için, @eq:bsth-path-word içindeki gibi, $G$'de $1$ olan bir yol kelimesi elde ederiz. @lem:bsth-path-group gereğince bu kelime $F(\mathcal{G})$ içinde $1$'dir, bu yüzden bir sıkışma içerir, örneğin $g_k = \omega_e(c)$ olmak üzere $t_eg_kt_e^{-1}$. O zaman yol önce $h_{k-1}g_{k-1}\alpha_e(G_e)$ ayrıtından ileri doğru, sonra $h_{k-1}g_{k-1}t_eg_kt_e^{-1}\alpha_e(G_e)$ ayrıtından geri doğru geçer. $t_eg_kt_e^{-1} = \alpha_e(c)$ olduğundan bu ayrıtlar eşittir ve yol indirgenmiş değildir. Diğer sıkışma türü benzerdir.
:::

::: check chk:bsth-graphs
1. $Y$, köşe grupları $\mathbb{Z}/2$ ve $\mathbb{Z}/2$, ayrıt grubu aşikâr olan bir ayrıt olsun. Hangi grubu ve hangi ağacı elde edersiniz?
2. $Y$, iki ayrıtı olan ve ayrıt grupları aşikâr olan bir $v_1, v_2, v_3$ yolu olsun. $\pi_1(\mathcal{G})$ nedir?
3. $T(\mathcal{G})$'nin $G_v$ köşesinin derecesini gruplar çizgesinden hesaplayın.
:::
