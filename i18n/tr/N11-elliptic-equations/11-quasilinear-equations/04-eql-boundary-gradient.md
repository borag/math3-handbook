---
title: "Sınırda gradyan"
source: content/N11-elliptic-equations/11-quasilinear-equations/04-eql-boundary-gradient.md
source_hash: "9945f041"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her noktada iki düzlem

$u$, $U$ üzerinde teli $g$ olan bir zar ve $x_0 \in \partial U$ olsun. Bir düzlemin $(x_0, g(x_0))$ noktasından geçtiğini ve bütün telin bu düzlemin içinde ya da altında olduğunu varsayın. Düzlem de bir zardır. Demek ki karşılaştırma gereğince $u$ zarı düzlemin altındadır. Bu noktadan geçen ikinci bir düzlem telin altındaysa $u$ ikisinin arasında sıkışır (@fig:eql-slope).

::: figure fig:eql-slope {fig=n11-eql-slope width=0.95}
$g = x_1^2$ teli için, birim diskin bir $x_0$ sınır noktasında iki düzlem. (a) Diskin, $x_0 = (1, 0)$'dan $x_1$ ekseni boyunca bir kesiti; $\Delta u = 0$'ın $u$ çözümü $l^-$ ve $l^+$'nın grafikleri arasındadır. (b) Çemberin üzerindeki tel, açılmış olarak, açısı $\theta_0 = \frac\pi3$ olan $x_0$ için. $l^\pm$ fonksiyonlarının ikisi de $\theta_0$'da $g$'ye değer.
:::

::: definition def:eql-bounded-slope (Sınırlı eğim koşulu)
Bir $g \colon \partial U \to \mathbb{R}$ fonksiyonu, her $x_0 \in \partial U$ için şunları sağlayan $l^-$ ve $l^+$ afin fonksiyonları varsa, $K$ sabitiyle **sınırlı eğim koşulu**nu (bounded slope condition) sağlar:
$$ l^\pm(x_0) = g(x_0) , \qquad l^- \le g \le l^+ \ \text{ şurada: } \partial U , \qquad |\nabla l^\pm| \le K . $$ {#eq:eql-bounded-slope}
:::

::: proposition prop:eql-boundary-gradient (Sınırda gradyan kestirimi)
$g$, $K$ sabitiyle sınırlı eğim koşulunu sağlasın. $u \in C^2(U) \cap C(\bar U)$, @def:eql-quasilinear tanımındaki gibi bir $Q$ için, $U$'da $Qu = 0$ ve $\partial U$ üzerinde $u = g$ ile verilsin. O zaman
$$ |u(x) - u(x_0)| \le K \, |x - x_0| \qquad \text{şunların hepsi için: } x \in \bar U , \ x_0 \in \partial U . $$ {#eq:eql-boundary-gradient}
:::

::: proof
Afin fonksiyonlar denklemi çözer. @thm:eql-comparison gereğince $\bar U$'da $l^- \le u \le l^+$'dır ve üçü $x_0$'da eşittir. Demek ki $|u(x) - u(x_0)| \le K |x - x_0|$'dır.
:::

Bu türden bir eşitsizliğe **sınırda gradyan kestirimi** (boundary gradient estimate) denir. Bölgenin önemli olduğu biricik adım budur. $K$ sabiti her $Q$ denklemi için aynıdır, çünkü düzlemler hepsini çözer.

## Dışa doğru eğri bölgeler

Bir fonksiyon koşulu ne zaman sağlar? $x_0$ ile başka iki sınır noktası aynı doğru üzerinde, örneğin bir karenin bir kenarında olsun. Bu kenar üzerinde $l^- \le g \le l^+$'dır ve iç nokta olan $x_0$'da eşitlik vardır. Bir doğru parçası üzerinde sıralı olan ve bir iç noktada buluşan iki afin fonksiyon eşittir. Demek ki $g$ kenar üzerinde afin olmak zorundadır. Buradan, sınır doğru parçası içermemelidir. İçe doğru eğri de olmamalıdır: $x_0$, $t_i > 0$ ile başka sınır noktalarının bir $\sum t_i x_i$ ortalama değeriyse $g(x_0) = \sum t_i \, g(x_i)$'dir. Bir sonraki koşul ikisini de bir sayıyla dışlar.

::: definition def:eql-uniformly-convex (Düzgün dışbükey bölgeler)
Sınırlı, açık ve dışbükey bir $U \subset \mathbb{R}^n$ kümesine, her $x_0 \in \partial U$ için $U$'yu içeren ve sınırında $x_0$ bulunan $R$ yarıçaplı bir yuvar varsa, $R$ yarıçapıyla **düzgün dışbükey bölge** (uniformly convex domain) denir.
:::

$\nu$ bir birim vektör olmak üzere yuvarın merkezi $x_0 - R \nu$ ise $x \in \bar U$ için $|x - x_0 + R \nu|^2 \le R^2$'dir. Bu şu demektir:
$$ |x - x_0|^2 \le 2R \, (x_0 - x) \cdot \nu \qquad \text{şunların hepsi için: } x \in \bar U . $$ {#eq:eql-ball}
Demek ki $U$, $x_0$'dan geçen ve $\nu$'ye ortogonal olan düzlemin tek bir yanındadır ve bu düzlemden en az bir parabol gibi uzaklaşır. $R$ yarıçaplı bir yuvar bu $R$ ile düzgün dışbükeydir. Yarı eksenleri $a \ge b$ olan bir elipsin yarıçapı, en büyük eğrilik yarıçapı olan $\frac{a^2}{b}$'dir: düzlemde, eğriliği en az $\frac1R$ olan pürüzsüz bir eğri böyle bir bölgeyi sınırlar (@exr:eql-curvature).

::: lemma lem:eql-bounded-slope (Düzgün dışbükey bölgeler üzerinde pürüzsüz fonksiyonlar)
$U$, $R$ yarıçapıyla düzgün dışbükey olsun ve $g \in C^2(\bar U)$ olsun. O zaman $g$, sınırlı eğim koşulunu şu sabitle sağlar:
$$ K = \sup_U |\nabla g| + R \, \sup_U |D^2 g| . $$ {#eq:eql-slope-constant}
:::

::: proof
$x_0 \in \partial U$ olsun, $\nu$, @eq:eql-ball içindeki gibi olsun ve $k = R \sup |D^2 g|$ olsun. Şöyle tanımlayın:
$$ l^\pm(x) = g(x_0) + \nabla g(x_0) \cdot (x - x_0) \pm k \, (x_0 - x) \cdot \nu . $$
$x \in \bar U$ olsun. $x_0$'dan $x$'e giden doğru parçası $\bar U$'dadır. Taylor formülü ve @eq:eql-ball gereğince
$$ \big| g(x) - g(x_0) - \nabla g(x_0) \cdot (x - x_0) \big| \le \tfrac12 \sup |D^2 g| \, |x - x_0|^2 \le k \, (x_0 - x) \cdot \nu . $$
Bu, $l^- \le g \le l^+$'dır. $l^\pm$'nin eğimleri en çok $|\nabla g(x_0)| + k$'dir.
:::

::: example ex:eql-disc-slope (Disk üzerinde $x_1^2$ teli)
$U$ birim disk ve $g(x) = x_1^2$ olsun. @eq:eql-slope-constant içinde $R = 1$, $\sup |\nabla g| = 2$ ve $\sup |D^2 g| = 2$'dir. Demek ki $K = 4$'tür. Şimdi en iyi düzlemleri bulalım. $x_0 = (\cos \theta_0, \sin \theta_0)$ olsun ve $x$, çemberin, açısı $\theta_0 + s$ olan noktası olsun. $l^\pm$'nin $x_0$'da çember boyunca eğimi $g$'ninki, yani $-\sin 2\theta_0$ olmalıdır. Demek ki bir $k$ sayısıyla
$$ l^+(x) = \cos^2 \theta_0 - \sin 2\theta_0 \, \sin s + k \, (1 - \cos s) $$
ve $1 - \cos s = (x_0 - x) \cdot x_0$'dır. $g(x) - g(x_0) = - \cos 2\theta_0 \sin^2 s - \sin 2\theta_0 \sin s \cos s$'den, çember üzerinde $l^+ \ge g$'nin ancak ve ancak her $s \ne 0$ için $k \ge - \cos 2\theta_0 - \cos (2 \theta_0 + s)$ ise geçerli olduğunu görürüz. Böyle en küçük sayı $k = 1 - \cos 2\theta_0$'dır. O zaman
$$ |\nabla l^+|^2 = \sin^2 2\theta_0 + (1 - \cos 2\theta_0)^2 = 4 \sin^2 \theta_0 , $$
ve aynı biçimde en iyi $l^-$'nin eğimi $2 |\cos \theta_0|$'dır. Demek ki koşul $K = 2$ ile sağlanır ve daha küçük hiçbir sayı yetmez. Lemma keskin değildir, ama sabiti hiçbir hesap gerektirmez.
:::

::: pitfall
Sınırda gradyan kestirimi, $u(x) - u(x_0)$'ı *sınır* noktaları $x_0$ için sınırlar. İçeride $|\nabla u| \le K$ olduğunu söylemez. Harmonik fonksiyonlar için bu, maksimum ilkesinden çıkar, çünkü her $\partial_k u$ harmoniktir. Burada $\partial_k u$ da doğrusal bir denklemi çözer, ama bu denklemin eliptikliği, elde etmek istediğimiz sınıra bağlıdır. Bir sonraki kısım, bu denklem olmadan bir yol bulur.
:::

::: check chk:eql-boundary-gradient
1. $g$ afin olsun. Sınırlı eğim koşulu, herhangi bir bölge üzerinde, hangi $K$'yi gerektirir?
2. Bir kare düzgün dışbükey bir bölge midir? Ya yarım disk?
3. $U$, $R$ yarıçapıyla düzgün dışbükey olsun. $R$ yarıçaplı bir yuvarın içinde olduğunu ve daha büyük her yarıçapla da düzgün dışbükey olduğunu gösterin.
4. Birim çember üzerindeki $g = |x_1|$ fonksiyonu sınırlı eğim koşulunu sağlar mı?
:::
