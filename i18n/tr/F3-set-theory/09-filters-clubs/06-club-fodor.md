---
title: Fodor lemması
source: content/F3-set-theory/09-filters-clubs/06-club-fodor.md
source_hash: "1b846e7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ordinal kümesi üzerinde, her noktayı kendisinden küçük bir noktaya gönderen bir fonksiyon, noktaları aşağı doğru bastırır. Durağan bir küme üzerinde bu fonksiyon, noktaları birbirinden çok farklı değerlere bastıramaz. Bu, Fodor lemmasıdır ve durağan kümelerin önemli olmasının nedenidir.

::: definition def:club-regressive (Regresif fonksiyon)
$S \subseteq \kappa$ olsun. $\alpha > 0$ olan her $\alpha \in S$ için $f(\alpha) < \alpha$ ise $f : S \to \kappa$ fonksiyonuna **regresif** (regressive) denir.
:::

::: lean def:club-regressive
:::

Örneğin $\omega_1$ altındaki limit ordinaller üzerinde, $\omega \cdot \beta + \omega$ ordinalini $\beta$'ya, diğer her limiti $0$'a gönderen dönüşüm regresiftir. $\omega$ üzerinde, pozitif sayılarda $n \mapsto n - 1$ dönüşümü regresiftir ve bire birdir. Sonraki teorem şunu söyler: düzenli sayılamaz bir kardinalin durağan bir alt kümesi üzerinde hiçbir regresif fonksiyon bire bir değildir, hatta çok daha fazlası doğrudur.

::: theorem thm:club-fodor (Fodor lemması)
$\kappa$ düzenli sayılamaz bir kardinal, $S \subseteq \kappa$ durağan bir küme ve $f : S \to \kappa$ regresif bir fonksiyon olsun. O zaman $\{\alpha \in S : f(\alpha) = \gamma\}$ kümesi durağan olacak şekilde bir $\gamma < \kappa$ vardır.
:::

Bu teoreme **Fodor lemması** (Fodor's lemma) ya da *bastırma lemması* deriz.

::: proof
Öyle olmadığını varsayalım. O zaman her $\gamma < \kappa$ için $A_\gamma = \{\alpha \in S : f(\alpha) = \gamma\}$ kümesi durağan değildir ve $C_\gamma \cap A_\gamma = \emptyset$ olacak şekilde bir club $C_\gamma$ vardır. Seçim aksiyomuyla her $\gamma$ için böyle bir club seçeriz. $C = \Delta_{\gamma < \kappa} C_\gamma$ olsun. @prop:club-diagonal gereğince bu bir club'dır, $C \setminus \{0\}$ de öyledir. $S$ durağan olduğundan $\alpha > 0$ olan bir $\alpha \in S \cap C$ vardır. $\gamma = f(\alpha)$ olsun. $f$ regresif olduğundan $\gamma < \alpha$ olur, dolayısıyla $C$'nin tanımı gereğince $\alpha \in C_\gamma$ olur. Ama $\alpha \in A_\gamma$ ve $C_\gamma \cap A_\gamma = \emptyset$. Bu bir çelişkidir.
:::

::: lean thm:club-fodor
:::

İspat kısadır, çünkü işi köşegen kesişim yapar. Bölümün başındaki @fig:club-opening içindeki resim teoremin ifadesini gösteriyor. Teorem $\kappa = \omega$ için geçerli değildir, bunu $n \mapsto n - 1$ dönüşümü gösterir. Orada ispat, $\operatorname{cf} \kappa > \omega$ koşulunu isteyen @prop:club-diagonal adımında bozulur.

*$\omega_1$ üzerindeki sonuçlar.* Durağan bir küme sınırsızdır (@exr:club-stationary-unbounded) ve $\omega_1$'in sınırsız bir alt kümesi sayılamazdır. Bu yüzden Fodor lemması şu önermeleri verir.

1. $f$, sıfırdan farklı sayılabilir limit ordinaller üzerinde regresif bir fonksiyon ise, $f$ bir $\gamma$ değerini sayılamaz bir küme üzerinde alır.
2. $\omega_1$'in durağan bir alt kümesi üzerindeki hiçbir regresif fonksiyon bire bir değildir.
3. $S \subseteq \omega_1$ durağan olsun ve her $S_\gamma \subseteq \{\alpha : \alpha > \gamma\}$ olmak üzere $S = \bigcup_{\gamma < \omega_1} S_\gamma$ olsun. O zaman bir $S_\gamma$ durağandır. $\alpha \in S$ için $f(\alpha)$, $\alpha \in S_\gamma$ olacak şekildeki en küçük $\gamma$ olsun ve teoremi $f$'ye uygulayın.

Örneğin sıfırdan farklı her sayılabilir limit $\alpha$ için $f(\alpha) < \alpha$ olacak şekilde bir ordinal seçin. Nasıl seçerseniz seçin, sayılamaz çoklukta $\alpha$ aynı $f(\alpha)$ değerini alır. Bunu sayılabilir durumla karşılaştırın: her $n > 0$ kendi $n - 1$ değerini alabilir.

Karşıt da doğrudur. $S$ durağan değilse, $S$ üzerinde hiçbir durağan küme üzerinde sabit olmayan bir regresif fonksiyon vardır (@exr:club-fodor). Yani Fodor lemması durağan kümeleri karakterize eder. Durağan kümeler hakkında daha fazlası için Jech'in kitabına [@jech2003] ve Kunen'in kitabına [@kunen2011] bakın.

::: check chk:club-fodor
1. $\alpha \mapsto 0$ dönüşümü, sıfırdan farklı sayılabilir ordinaller üzerinde regresif midir? Hangi değerin argüman kümesi durağandır?
2. $f$, yukarıdaki örnekteki regresif fonksiyon olsun. $f(\omega \cdot 5)$, $f(\omega^2 + \omega)$ ve $f(\omega^2)$ değerlerini bulun.
3. @thm:club-fodor teoreminin ispatının hangi adımı $S$'nin durağan olduğunu, hangi adımı $f$'nin regresif olduğunu kullanır?
:::
