---
title: "Dışbükey bölgeler üzerinde zarlar"
source: content/N11-elliptic-equations/11-quasilinear-equations/07-eql-existence.md
source_hash: "df5b058f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

Şimdi dört adımı bir araya getiriyoruz.

::: theorem thm:eql-minimal-surface (Sabun zarları için Dirichlet problemi)
$U$ pürüzsüz ve $R$ yarıçapıyla düzgün dışbükey olsun ve $g \in C^\infty(\bar U)$ olsun. O zaman şunu sağlayan yalnız bir $u \in C^2(U) \cap C(\bar U)$ vardır:
$$ \operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} = 0 \ \text{ şurada: } U , \qquad u = g \ \text{ şurada: } \partial U . $$
$u$, $\bar U$ üzerinde pürüzsüzdür ve $|\nabla u| \le K = \sup_U |\nabla g| + R \sup_U |D^2 g|$'dir. Grafiğinin alanı, $\partial U$ üzerinde $v = g$ olan başka her $v \in C^1(\bar U)$'nun grafiğinin alanından küçüktür.
:::

::: proof
*Varlık.* $G(p) = \sqrt{1 + |p|^2}$ olsun. Denklem @eq:eql-divergence biçimindedir ve $a_{ij} = \partial_{ij} G$, @def:eql-quasilinear tanımını sağlar. $t \in [0, 1]$ olsun ve $u \in C^2(\bar U)$ onu $\partial U$ üzerinde $u = tg$ ile çözsün. $tg$ fonksiyonu için @cor:eql-gradient-bound $|\nabla u| \le tK \le K$ verir. @thm:eql-gradient-holder gereğince, $t$'ye bağlı olmayan $\gamma$ ve $C$ ile $\lVert u \rVert_{C^{1,\gamma}(\bar U)} \le C$'dir. Bu, @thm:eql-reduction teoreminin @eq:eql-gradient-bound varsayımıdır. Demek ki $t = 1$ için yalnız bir çözüm vardır ve bu çözüm $\bar U$ üzerinde pürüzsüzdür.

*En küçük alan.* $G$ fonksiyonu kesin dışbükeydir, dolayısıyla
$$ G(\nabla v) \ge G(\nabla u) + \nabla G(\nabla u) \cdot \nabla (v - u) , $$
ve eşitlik yalnızca $\nabla v = \nabla u$ olan yerde vardır. $v - u$ fonksiyonu $C^1(\bar U)$'dadır ve $\partial U$ üzerinde $0$'dır. Diverjans teoremi gereğince $\int_U \nabla G(\nabla u) \cdot \nabla (v - u) \, dx = - \int_U (v - u) \operatorname{div} \nabla G(\nabla u) \, dx = 0$'dır. Demek ki $\mathcal{A}(v) \ge \mathcal{A}(u)$'dur. Alanlar eşitse $U$'da $\nabla v = \nabla u$'dur. O zaman $v - u$ fonksiyonu $U$'nun her bileşeni üzerinde sabittir ve $\partial U$ üzerinde $0$'dır. Demek ki $v = u$'dur.
:::

Minimumu, minimumlaştırıcı bir dizi olmadan bulduk. Bölüm 3'ün doğrudan yönteminin burada bir güçlüğü vardır: alan yalnızca $\int |\nabla u| \, dx$'i denetler ve $W^{1,1}(U)$ refleksif değildir. Minimumlaştırıcı bir dizi, sıçramaları olan bir fonksiyona yaklaşabilir. A priori kestirim, eksik olan kompaktlığın yerini alır.

$G$'nin özel biçimi birinci parçada hiçbir yerde kullanılmadı.

::: corollary cor:eql-divergence-type (Başka yoğunluklar)
$U$ pürüzsüz ve düzgün dışbükey olsun, $G$, @eq:eql-divergence içindeki gibi olsun ve $g \in C^\infty(\bar U)$ olsun. O zaman $U$'da $\operatorname{div} \nabla G(\nabla u) = 0$, $\partial U$ üzerinde $u = g$ probleminin yalnız bir $u \in C^2(U) \cap C(\bar U)$ çözümü vardır. Bu çözüm $\bar U$ üzerinde, $|\nabla u| \le K$ ile, pürüzsüzdür ve $\partial U$ üzerinde $v = g$ olan bütün $v \in C^1(\bar U)$'lar arasında $\int_U G(\nabla v) \, dx$'i en küçük yapar.
:::

::: proof
@thm:eql-minimal-surface teoreminin ispatı yalnızca $D^2 G$'nin pozitif tanımlı ve pürüzsüz olmasını kullanır.
:::

Sonuç, $D^2 G$'nin bütün $\mathbb{R}^n$ üzerinde bir sınırını istemez. Örneğin $D^2 G = e^{|p|^2} (2I + 4 p \, p^{\mathsf T})$ ile $G(p) = e^{|p|^2}$'ye izin vardır. Bu matris $|p|$'nin her kuvvetinden daha hızlı büyür ve özdeğerlerinin oranının sınırı yoktur. Çözüm büyük $p$'leri hiç görmez. @thm:edg-smooth teoreminde @eq:edg-convex sınırlarını varsaymak zorunda kalmıştık; kazanç dışbükey bölgeden ve pürüzsüz verilerden gelir.

## Açıkça yazılabilen bir yüzey

::: example ex:eql-scherk (Scherk yüzeyi)
$|x| < \frac\pi2$, $|y| < \frac\pi2$ karesinde $u$ şöyle tanımlansın:
$$ u(x, y) = \log \frac{\cos y}{\cos x} . $$ {#eq:eql-scherk}
O zaman $u_x = \tan x$, $u_y = - \tan y$, $u_{xy} = 0$, $u_{xx} = 1 + \tan^2 x$ ve $u_{yy} = - (1 + \tan^2 y)$'dir. Demek ki @eq:eql-lagrange sağlanır:
$$ (1 + \tan^2 y)(1 + \tan^2 x) - (1 + \tan^2 x)(1 + \tan^2 y) = 0 . $$
Birim disk karenin içindedir. Demek ki $u$, disk üzerinde, kendi sınır değerleri için @thm:eql-minimal-surface teoreminin çözümüdür. En büyük eğim $(\pm 1, 0)$ ve $(0, \pm 1)$ noktalarındadır ve $\tan 1 = 1.557$'dir. $|D^2 u|$ da orada, $1 + \tan^2 1 = 3.426$ değeriyle, en büyüktür. $g = u$ ile teoremin sınırı $K = 4.983$'tür. Gerçek eğim bunun altındadır, yaklaşık $3$'te biridir. @fig:eql-scherk yüzeyi gösteriyor.
:::

::: figure fig:eql-scherk {fig=n11-eql-scherk width=0.95}
Scherk yüzeyi. (a) @eq:eql-scherk fonksiyonunun karedeki düzey eğrileri. İki köşegenin yüksekliği $0$'dır. Düşey kenarlarda $u \to +\infty$, yatay kenarlarda $u \to -\infty$ olur. Kesikli çember birim diskin sınırıdır. (b) Birim çember üzerindeki sınır değerleri, açıya karşı. Noktalı eğri, $u$'nun $2$. dereceden parçası olan $\frac12 (x^2 - y^2)$'dir.
:::

Şekil, örneğin gerektirdiğinden fazlasını gösterir. Bütün kare üzerinde $u$, sınır değerleri sonsuz olan bir çözümdür. Harmonik bir fonksiyon bunu bir karenin bütün bir kenarı üzerinde yapamaz. Bir kenarda $+\infty$'a ıraksadığını varsayın. Bu kenarda bir yarım disk alın ve $\omega > 0$, onun içinde, düz parça üzerinde $1$, yuvarlak parça üzerinde $0$ olan harmonik fonksiyon olsun. Maksimum ilkesi gereğince fonksiyonumuz, tek bir $M$ sayısıyla, her $N$ için en az $N \omega - M$'dir. Demek ki yarım diskte sonsuz olurdu. Minimal yüzey denklemi için böyle çözümler vardır, çünkü dik bir zar birim uzunluk başına yalnızca $1$ kuvvetiyle çeker.

## Yalnızca sürekli olan veriler

@thm:eql-minimal-surface pürüzsüz veriler ister. $g$, $\partial U$ üzerinde sürekli olsun. O zaman $\partial U$ üzerinde $g$'ye düzgün yakınsayan $g_j \in C^\infty(\bar U)$'lar vardır. @cor:eql-unique gereğince $u_j$ zarları $\max |u_i - u_j| = \max_{\partial U} |g_i - g_j|$'yi sağlar, dolayısıyla $\bar U$ üzerinde, $\partial U$ üzerinde $u = g$ olan bir $u$ fonksiyonuna düzgün yakınsar. $u$ denklemi çözer mi? $K_j$ sınırları sonsuza ıraksayabilir. Ama $u_j$ artı bir sabit için @eq:eql-interior-bound iç sınırı, $U$'nun içindeki her yuvarda, $j$'ye bağlı olmayan bir sayıyla geçerlidir. O zaman @thm:eql-gradient-holder teoreminin ispatının ilk adımı ve Schauder kestirimleri içerideki bütün türevleri sınırlar ve $u$, $U$'da pürüzsüz bir çözümdür. Demek ki pürüzsüz ve düzgün dışbükey bir bölge üzerinde Dirichlet problemi bütün sürekli $g$'ler için çözülebilir. Burada ispatlamadığımız biricik olgu iç sınırdır ve onu @exr:eql-interior-bound ispatlar.

::: check chk:eql-existence
1. Dört adımın hangisi $1 < |x| < 2$ halkası üzerinde işlemez?
2. $U$ bir disk olsun ve $g$ yalnızca $x_1$'e bağlı olsun. Zar yalnızca $x_1$'in bir fonksiyonu mudur?
3. Teorem $u$'yu yalnızca grafiklerle karşılaştırır. Sınır eğrisi aynı olan başka hiçbir yüzeyin alanının neden daha küçük olmadığının fikrini verin. $U \times \mathbb{R}$ üzerindeki $\big( - \frac{\nabla u}{W}, \frac1W \big)$ vektör alanını kullanın.
4. @ex:eql-scherk örneğindeki $u$ fonksiyonu karenin $H^1$'inde midir?
:::
