---
title: "Aksiyomlar"
source: content/A9-lie-algebras/07-root-systems/02-rsys-axioms.md
source_hash: "41839135"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$E$ bir Öklid uzayı olsun. Önce aynaları bir formülle, sonra onların koruduğu kümeleri betimleriz.

## Yansımalar

$\alpha \neq 0$ olmak üzere $\alpha \in E$ olsun. $\alpha$'ya ortogonal hiperdüzleme göre yansıma şu dönüşümdür:
$$ s_\alpha(v) = v - \langle v, \alpha \rangle\alpha = v - \frac{2(v, \alpha)}{(\alpha, \alpha)}\alpha . $$ {#eq:rsys-reflection}
$E$'nin ortonormal bir tabanında matrisi, normali $\alpha$ olan Householder yansımasıdır (@def:householder-reflection). Demek ki @prop:orth-householder gereğince $s_\alpha$ doğrusaldır, $s_\alpha^2 = 1$ ve $s_\alpha(\alpha) = -\alpha$'dır ve $\alpha$'ya ortogonal $v$ için $s_\alpha(v) = v$'dir. İç çarpımı korur: $(s_\alpha v, s_\alpha w) = (v, w)$. Ayrıca her gerçek $c \neq 0$ için $s_{c\alpha} = s_\alpha$'dır.

## Kök sistemleri

::: definition def:rsys-root-system (Kök sistemi)
Bir $E$ Öklid uzayının aşağıdaki özellikleri olan bir $\Phi$ alt kümesine $E$'de bir **kök sistemi** (root system) denir. Elemanlarına kök denir.

- (R1) $\Phi$ sonludur ve boş değildir, $E$'yi gerer ve $0$'ı içermez.
- (R2) $c \in \mathbb{R}$ olmak üzere $\alpha \in \Phi$ ve $c\alpha \in \Phi$ ise $c = \pm1$'dir.
- (R3) $\alpha \in \Phi$ ise $s_\alpha(\Phi) = \Phi$'dir.
- (R4) $\alpha, \beta \in \Phi$ ise $\langle\beta, \alpha\rangle \in \mathbb{Z}$'dir.
:::

::: lean def:rsys-root-system
:::

(R3) gereğince $\alpha$ bir kök olduğunda $-\alpha = s_\alpha(\alpha)$ da bir köktür. Demek ki $\alpha$'nın $\Phi$'deki katları tam olarak $\alpha$ ve $-\alpha$'dır. $s_\alpha$ birebir ve $\Phi$ sonlu olduğundan (R3) için $s_\alpha(\Phi) \subseteq \Phi$ olduğunu kontrol etmek yeter.

::: definition def:rsys-rank (Rank)
$E$'nin boyutuna, $E$'deki bir $\Phi$ **kök sisteminin rankı** (rank of a root system) denir.
:::

::: lean def:rsys-rank
:::

Rank $1$ olduğunda bir kök sistemi, (R2) gereğince, bir $\alpha \neq 0$ için $\{\alpha, -\alpha\}$'dır ve böyle her küme bir kök sistemidir. Adı $A_1$'dir.

Aksiyomların üçü, bir geometricinin tutmak isteyebileceği bir şeyi dışlar.

- $\Phi$, $E$'yi germiyorsa $E$'nin yerine $\Phi$'nin germesini koyabiliriz. Demek ki birinci aksiyom rankı anlamlı kılar ve hiçbir şeye mal olmaz.
- (R2), *indirgenmişlik* koşuludur. Onsuz, indirgenemez sistemlerin bir ailesi daha ortaya çıkar (başkası olmadığını ispatlamayız): $\mathbb{R}^n$'deki $\pm\varepsilon_i$, $\pm2\varepsilon_i$ ve $\pm\varepsilon_i \pm \varepsilon_j$ vektörleri; kitaplar buna $BC_n$ der. Öteki aksiyomları sağlar. $n = 1$ için $\pm\varepsilon_1, \pm2\varepsilon_1$'dir.
- (R4), *kristalografik* koşuldur. Onsuz, $m \geq 2$ olan her düzgün $2m$-genin köşelerine giden vektörlere, onlarla birlikte Kısım 7.1'deki ongene de izin verilirdi.

(R2) ve (R4)'ün nerede işe karıştığını ispatlarda söyleriz.

::: example ex:rsys-four (Dört resim aksiyomları sağlar)
$m \in \{2, 3, 4, 6\}$ için $R_m \subseteq \mathbb{R}^2$, $k = 0, \dots, 2m - 1$ olmak üzere $2m$ tane $\beta_k$ vektörünün kümesi olsun; burada $\beta_k$'nin yönü $k \cdot 180^\circ/m$'dir. $m = 2$ ve $m = 3$ için bütün uzunluklar $1$'dir. $m = 4$ ve $m = 6$ için $\beta_k$'nin uzunluğu, çift sayı olan $k$ için $1$'dir; tek sayı olan $k$ için $m = 4$ olduğunda $\sqrt2$, $m = 6$ olduğunda $\sqrt3$'tür. Bunlar (a), (b), (c), (d) resimleridir.

(R1) ve (R2) yönlerden açıktır. (R3) için: $\alpha$'nın yönü $\psi$ ise $s_\alpha$ yansıması $\varphi$ yönünü $2\psi - \varphi + 180^\circ$'ye gönderir. Demek ki $s_{\beta_k}$, $\beta_j$'nin yönünü, $2m$'nin bir katı farkıyla $i = 2k - j + m$ olmak üzere $\beta_i$'nin yönüne gönderir. $m$ çift sayı ise $i$ ve $j$'nin ikisi de çift ya da ikisi de tek sayıdır, dolayısıyla uzunluklar uyuşur. $m = 3$ ise bütün uzunluklar eşittir. Demek ki $s_{\beta_k}(\beta_j) = \beta_i$'dir.

(R4) için: $\langle\beta, \alpha\rangle = 2\cos\theta$ çarpı $\beta$'nın uzunluğunun $\alpha$'nın uzunluğuna oranıdır. Uzunlukları eşit vektörlerin açıları $m = 2, 4$ için $90^\circ$'nin, $m = 3, 6$ için $60^\circ$'nin katlarıdır ve $2\cos\theta$ bir tam sayıdır. $m = 4$ ve farklı uzunluklar için $2\cos\theta = \pm\sqrt2$'dir ve tam sayılar $\pm\sqrt2 \cdot \sqrt2 = \pm2$ ve $\pm\sqrt2/\sqrt2 = \pm1$'dir. $m = 6$ ve farklı uzunluklar için $2\cos\theta$, $0$ ya da $\pm\sqrt3$'tür ve tam sayılar $0$, $\pm3$ ve $\pm1$'dir.
:::

$\mathbb{R}^2$'de $R_4$ kümesi aynı zamanda $\{\pm\varepsilon_1, \pm\varepsilon_2, \pm\varepsilon_1 \pm \varepsilon_2\}$'dir. @fig:rsys-b2 onu dört aynasıyla birlikte gösterir.

::: figure fig:rsys-b2 {fig=a9-rsys-b2 width=0.5}
$B_2$ kök sistemi. Dört kısa kök bir karenin kenarlarının orta noktalarına, dört uzun kök köşelerine gider. Kesikli çizgilerle gösterilen dört ayna doğrusunun her biri iki kök içerir.
:::

## İzomorfizmalar

::: definition def:rsys-isomorphism (Kök sistemlerinin izomorfizması)
$\Phi$ ve $\Phi'$, $E$ ve $E'$'de kök sistemleri olsun. $\Phi$'den $\Phi'$'ye bir izomorfizma, $f(\Phi) = \Phi'$ olan ve her $\alpha, \beta \in \Phi$ için $\langle f(\beta), f(\alpha) \rangle = \langle\beta, \alpha\rangle$ olan bir $f \colon E \to E'$ doğrusal izomorfizmasıdır.
:::

::: lean def:rsys-isomorphism
:::

$f$ dönüşümü tam sayıları korur, uzunlukları ise koruması gerekmez. Örneğin $v \mapsto 2v$, $\Phi$'den $2\Phi$'ye bir izomorfizmadır. $A_1 \times A_1$'de iki doğruyu farklı sayılarla bile ölçekleyebiliriz. Bir izomorfizma yansımalara uyar: $\beta$ kökleri için $f(s_\alpha(\beta)) = f(\beta) - \langle\beta, \alpha\rangle f(\alpha) = s_{f(\alpha)}(f(\beta))$'dır ve kökler $E$'yi gerdiğinden $E$ üzerinde $f \circ s_\alpha = s_{f(\alpha)} \circ f$'dir.

## Bir Lie cebirinin kökleri

::: theorem thm:rsys-from-lie (Lie cebirlerinden kök sistemleri)
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri, $H$ onun maksimal bir toral alt cebiri ve $\Phi$ köklerinin kümesi olsun. $E \subseteq H^*$, @thm:rtsp-euclidean teoremindeki iç çarpımla $\Phi$'nin gerçek germesi olsun. O zaman $\Phi$, $E$'de rankı $\dim_{\mathbb{C}} H$ olan bir kök sistemidir.
:::

::: proof
$L$ sonlu boyutlu olduğundan $\Phi$ kümesi sonludur. Boş değildir, çünkü yoksa $L = H$ değişmeli olurdu; yarı basit bir cebir ise değişmeli değildir. Kök tanımından (@def:rtsp-root) $0$'ı içermez ve $E$'nin tanımından $E$'yi gerer. Bu, (R1)'dir. (R2) için @thm:rtsp-dim-one, $c \in \mathbb{C}$ olmak üzere $c\alpha \in \Phi$'nin yalnızca $c = \pm1$ için olanaklı olduğunu söyler. @thm:rtsp-euclidean teoreminin 3. maddesi, her $\alpha, \beta \in \Phi$ için $\langle\beta, \alpha\rangle \in \mathbb{Z}$ ve $s_\alpha(\beta) \in \Phi$ olduğunu söyler. Bu, (R4) ve (R3)'tür. Aynı teoremin 1. maddesine göre $\dim_{\mathbb{R}} E = \dim_{\mathbb{C}} H$'dir.
:::

::: lean thm:rsys-from-lie
:::

@eq:rtsp-cartan-integer eşitliğinden $\langle\beta, \alpha\rangle$ tam sayısı $\beta(h_\alpha)$'dır. $H$ alt cebiri biricik değildir. İspatsız ifade ettiğimiz @thm:rtsp-conjugacy gereğince $L$'nin bir otomorfizması $H$'nin bir seçimini herhangi başka birine götürür. Bir otomorfizma Killing formunu korur, dolayısıyla iki seçimin kök sistemleri izomorftur. Bu olguyu kullanmayız.

## Dual kök sistemi

::: definition def:rsys-dual (Dual kök sistemi)
$\Phi$ bir kök sistemi olsun. $\alpha \in \Phi$'nin eş kökü $\alpha^\vee = 2\alpha/(\alpha, \alpha)$ vektörüdür. $\Phi^\vee = \{\alpha^\vee : \alpha \in \Phi\}$ kümesine $\Phi$'nin **dual kök sistemi** (dual root system) denir.
:::

::: lean def:rsys-dual
:::

Demek ki $\langle v, \alpha\rangle = (v, \alpha^\vee)$'dir. Bir Lie cebiri durumunda Bölüm 6'daki eş kök, $H$'nin $h_\alpha = 2t_\alpha/(\alpha, \alpha)$ elemanıydı. $H^*$'dan $H$'ye giden $\lambda \mapsto t_\lambda$ izomorfizması $\alpha^\vee$'yi $h_\alpha$'ya gönderir, dolayısıyla iki anlam uyuşur.

::: proposition prop:rsys-dual (Dual bir kök sistemidir)
$\Phi$, $E$'de bir kök sistemi olsun. O zaman $\Phi^\vee$, $E$'de aynı ranklı bir kök sistemidir; $s_{\alpha^\vee} = s_\alpha$'dır ve
$$ \langle\beta^\vee, \alpha^\vee\rangle = \langle\alpha, \beta\rangle \qquad \text{şunların her biri için: } \alpha, \beta \in \Phi . $$ {#eq:rsys-dual-pairing}
Üstelik $(\alpha^\vee)^\vee = \alpha$'dır, dolayısıyla $(\Phi^\vee)^\vee = \Phi$'dir.
:::

::: proof
$\alpha^\vee$ eş kökü $\alpha$'nın sıfırdan farklı bir katıdır, dolayısıyla $s_{\alpha^\vee} = s_\alpha$'dır ve $\Phi^\vee$ sonludur, $E$'yi gerer ve $0$'ı içermez. $\beta^\vee = c\alpha^\vee$ ise $\beta$, $\alpha$'nın bir katıdır, dolayısıyla $\beta = \pm\alpha$ ve $c = \pm1$'dir. Bu, (R1) ve (R2)'yi verir. $s_\alpha$ yansıması uzunlukları korur, dolayısıyla
$$ s_\alpha(\beta^\vee) = \frac{2s_\alpha(\beta)}{(\beta, \beta)} = \frac{2s_\alpha(\beta)}{(s_\alpha\beta, s_\alpha\beta)} = (s_\alpha\beta)^\vee \in \Phi^\vee, $$
ve (R3) geçerlidir. $(\alpha^\vee, \alpha^\vee) = 4/(\alpha, \alpha)$'dan şunu elde ederiz:
$$ \langle\beta^\vee, \alpha^\vee\rangle = \frac{2(\beta^\vee, \alpha^\vee)}{(\alpha^\vee, \alpha^\vee)} = 2 \cdot \frac{4(\beta, \alpha)}{(\beta, \beta)(\alpha, \alpha)} \cdot \frac{(\alpha, \alpha)}{4} = \frac{2(\alpha, \beta)}{(\beta, \beta)} = \langle\alpha, \beta\rangle, $$
bu da bir tam sayıdır. Son olarak $(\alpha^\vee)^\vee = \tfrac{(\alpha, \alpha)}{4} \cdot 2\alpha^\vee = \alpha$'dır.
:::

::: lean prop:rsys-dual
:::

Uzun bir kökün eş kökü kısadır. $B_2$ için eş kökler $\pm2\varepsilon_i$ ve $\pm\varepsilon_1 \pm \varepsilon_2$'dir, dolayısıyla şimdi uzun olanlar eksenler üzerindeki dört köktür. Bunlar $\mathfrak{sp}_4$'ün kökleridir (@ex:rtsp-sp4). $\alpha \mapsto \alpha^\vee$ dönüşümü doğrusal değildir: $\varepsilon_1 + \varepsilon_2$, $\varepsilon_1$ ile $\varepsilon_2$'nin toplamıdır, ama eş kökü onların eş köklerinin toplamı değildir.

::: check chk:rsys-axioms
1. $\mathbb{R}^1$'deki $\{\pm\varepsilon_1, \pm2\varepsilon_1\}$ kümesi hangi aksiyomları sağlar? Aynı soruyu $\mathbb{R}^2$'deki $\{\pm\varepsilon_1, \pm\varepsilon_2, \pm\tfrac12(\varepsilon_1 + \varepsilon_2)\}$ için yanıtlayın.
2. $A_2$'nin kendisiyle her izomorfizması uzunlukları koruyan bir dönüşüm müdür?
3. $\Phi$, bütün köklerinin uzunluğu $\sqrt2$ olan bir kök sistemi olsun. $\Phi^\vee$ nedir?
:::
