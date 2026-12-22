---
title: Poincaré-Bendixson teoremi
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/04-pbt-theorem.md
source_hash: "c70ef6c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık ana teoremi ispatlayabiliriz. Poincaré onu 1881'de, sonlu sayıda denge noktası olan analitik alanlar için buldu. Bendixson genel ispatı 1901'de verdi.

::: theorem thm:pbt-poincare-bendixson (Poincaré-Bendixson teoremi)
$\mathbf{f} \colon W \to \mathbb{R}^2$, $W \subseteq \mathbb{R}^2$ açık kümesinde $C^1$ sınıfından olsun. $\boldsymbol{\xi}$ noktasından başlayan çözüm, her $t \ge 0$ için bir $K \subseteq W$ kompakt kümesinde kalsın ve $\omega(\boldsymbol{\xi})$ hiçbir denge noktası içermesin. O zaman $\omega(\boldsymbol{\xi})$ bir periyodik yörüngedir.
:::

::: proof
@thm:pbt-limit-set gereğince $\Omega = \omega(\boldsymbol{\xi})$ kümesi boş değildir, kompakttır, bağlantılıdır ve değişmezdir.

*$\Omega$ bir periyodik yörünge içerir.* $\mathbf{y} \in \Omega$ alın. Çözümü her $t \in \mathbb{R}$ için $\Omega$ içinde kalır, bu yüzden $\omega(\mathbf{y})$ boş değildir ve $\Omega$ kapalı olduğundan $\omega(\mathbf{y}) \subseteq \Omega$ olur. $\mathbf{z} \in \omega(\mathbf{y})$ alın. $\mathbf{z}$ bir denge noktası değildir, bu yüzden bir $L$ transversalı üzerindedir. @lem:pbt-flow-box gereğince $\mathbf{y}$ noktasının çözümü $L$ ile istenildiği kadar geç zamanlarda, $\mathbf{z}$'ye yakınsayan noktalarda kesişir. Bu noktalar $\mathbf{y}$'nin yörüngesinde, dolayısıyla $\Omega$ içindedir ve @prop:pbt-one-crossing gereğince $\Omega \cap L$ en çok bir nokta içerir. Demek ki $\mathbf{y}$'nin çözümü $\mathbf{z}$'den iki farklı zamanda geçer. Çözüm sabit değildir, bu yüzden periyodiktir (@exr:exu-periodic). Yörüngesine $\Gamma$ deyin. $\Gamma$, $\Omega$ içinde bir periyodik yörüngedir.

*$\Omega = \Gamma$.* Öyle olmadığını varsayın. $\Gamma$ kümesi kompakttır, bu yüzden $\Omega$ içinde kapalıdır. $\Omega$ bağlantılı olduğundan $\Gamma$, $\Omega$ içinde açık değildir. Dolayısıyla $\mathbf{w}_k \in \Omega \setminus \Gamma$ ve $\mathbf{w}_k \to \mathbf{w} \in \Gamma$ olan noktalar vardır. $\mathbf{w}$ noktasından geçen bir $L$ transversalı ve $\mathbf{w}$ noktasında bir $\Psi$ akış kutusu alın. Büyük $k$ için $\mathbf{w}_k$ noktası kutunun içindedir, yani bir küçük $u$ için $\varphi_{u}(\mathbf{w}_k) \in L$ olur. Bu nokta $\Omega$ içindedir, çünkü $\Omega$ değişmezdir. $\mathbf{w}$ de değildir, çünkü $\mathbf{w}_k$ noktasının yörüngesi $\Gamma$ değildir ve farklı yörüngeler ayrıktır. Böylece $\Omega \cap L$ iki nokta içerir. Bu, @prop:pbt-one-crossing ile çelişir.
:::

@thm:pbt-limit-set gereğince $\varphi_t(\boldsymbol{\xi})$ noktasının $\Gamma = \omega(\boldsymbol{\xi})$ periyodik yörüngesine uzaklığı $0$'a yakınsar. Ya $\boldsymbol{\xi} \in \Gamma$ olur ya da çözüm $\Gamma$'ya doğru spiral çizer: çözümün, $\Gamma$ üzerindeki bir noktadan geçen bir transversalla kesişimleri, o noktaya yakınsayan monoton bir dizi oluşturur. İkinci durumda ardışık iki kesişim arasından başka hiçbir periyodik yörünge geçmez. Çünkü böyle bir yörünge aradaki doğru parçasını kesmek zorunda kalırdı ve çözüm onu geçemezdi. Dolayısıyla $\Gamma$'nın $\boldsymbol{\xi}$ tarafında, yakınında başka bir periyodik yörünge yoktur. @sec:pbt-poincare-map, çözümlerin ona ne kadar hızlı yaklaştığını ölçer. @fig:pbt-proof ispatın iki adımını gösteriyor.

::: figure fig:pbt-proof {fig=n4-pbt-proof panels=2 width=1.0}
$\mu = 0.3$ için van der Pol sistemi üzerinde @thm:pbt-poincare-bendixson teoreminin ispatı. (a) $(0.1, 0)$ noktasından başlayan çözüm, pozitif $x$ ekseni üzerindeki $L$ transversalını, çevrimin (vurgu renginde) kesişim noktasına doğru artan noktalarda keser. (b) $(4, 0)$ noktasından başlayan çözüm onu aynı noktaya doğru azalan noktalarda keser. Her panelde limit kümesi $L$ ile bir kez kesişir.
:::

## Denge noktaları içeren limit kümeleri

$\omega(\boldsymbol{\xi})$ denge noktaları içerdiğinde bir periyodik yörünge olmak zorunda değildir. @fig:pbt-omega iki başka durumu gösteriyor: bir nokta ve eyerlerden oluşan bir çevrim. Sonlu sayıda denge noktası olduğunda bütün durumlar bunlardır.

::: corollary cor:pbt-general (Düzlemde limit kümeleri)
$\boldsymbol{\xi}$ noktasından başlayan çözüm, her $t \ge 0$ için bir $K \subseteq W$ kompakt kümesinde kalsın ve $K$ sonlu sayıda denge noktası içersin. O zaman aşağıdakilerden biri geçerlidir.

1. $\omega(\boldsymbol{\xi})$ tek bir denge noktasıdır.
2. $\omega(\boldsymbol{\xi})$ bir periyodik yörüngedir.
3. $\omega(\boldsymbol{\xi})$, sonlu sayıda denge noktasından ve $\alpha$-limit kümesi de $\omega$-limit kümesi de bu denge noktalarından biri olan $\Gamma$ yörüngelerinden oluşur.
:::

::: proof
$\Omega = \omega(\boldsymbol{\xi})$ olsun. $\Omega$ hiçbir denge noktası içermiyorsa, @thm:pbt-poincare-bendixson gereğince bir periyodik yörüngedir. Yalnızca denge noktaları içeriyorsa, bağlantılı bir sonlu kümedir, yani tek bir noktadır. Aksi hâlde $\Omega$ denge noktaları ve denge noktası olmayan bir $\mathbf{y}$ noktası içerir.

$\omega(\mathbf{y})$ kümesinin bir denge noktası olduğunu gösterelim. Bu küme, $\Omega$'nın boş olmayan, kompakt ve bağlantılı bir alt kümesidir. Denge noktası olmayan bir $\mathbf{z}$ noktası içerdiğini varsayın. Önceki ispatın ilk adımındaki gibi, $\mathbf{y}$ bir $\Gamma \subseteq \Omega$ periyodik yörüngesi üzerindedir. $K$ içindeki denge noktaları sonlu sayıdadır ve hiçbiri kompakt $\Gamma$ kümesi üzerinde değildir, bu yüzden $\Gamma$'ya olan uzaklıkları pozitiftir. Önceki ispatın ikinci adımında $\Gamma$ yakınındaki $\mathbf{w}_k$ noktaları o zaman denge noktası değildir ve yörüngeleri $\mathbf{w}$ noktasından geçen bir transversalı keser. Bu adım $\Omega = \Gamma$ sonucunu verir. Bu, $\Omega$ içinde bir denge noktasının bulunmasıyla çelişir. Demek ki $\omega(\mathbf{y})$ denge noktalarından oluşur ve bağlantılı ve sonlu olduğundan tek bir denge noktasıdır. Aynı akıl yürütme $-\mathbf{f}$ alanı için $\alpha(\mathbf{y})$ kümesinin tek bir denge noktası olduğunu gösterir.
:::

Üçüncü durum, @eq:pbt-saddle-cycle sistemindeki eyerler çevrimidir. Eyerden çıkıp ona geri dönen bir yörünge olan homoklinik yörüngeli tek bir eyer için de ortaya çıkar. Halkanın içindeki çözümler halkaya ve eyere doğru dolanabilir.

Teorem düzleme özgüdür. İspatı, $\mathbb{R}^3$ içindeki eğriler için benzeri olmayan Jordan eğri teoremini kullandı: kapalı bir eğri uzayı ayırmaz ve bir yörünge, daha önce kestiği bir doğru parçasının yanından geçebilir. Bunun yerine ne olduğunu @sec:pbt-next gösterir.

::: check chk:pbt-theorem
1. @fig:pbt-omega (c) içindeki $(\pi/2, 1.2)$ noktasından başlayan çözüm için @thm:pbt-poincare-bendixson teoreminin hangi varsayımı sağlanmaz?
2. Hiç denge noktası olmayan düzlemsel bir sistemin sınırlı bir çözümü için $\omega$-limit kümesi ne olabilir?
3. @thm:pbt-poincare-bendixson, $x' = 1$, $y' = 0$ sisteminin $(1, 0)$ noktasından başlayan çözümüne neden uygulanmaz?
:::
