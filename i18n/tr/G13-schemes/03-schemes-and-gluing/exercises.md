---
title: "Alıştırmalar"
source: content/G13-schemes/03-schemes-and-gluing/exercises.md
source_hash: "064b65bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:schm-closed-points-p1 {level=1}
$\mathbb{F}_2$ üzerindeki $\mathbb{P}^1$'in $[\kappa(x) : \mathbb{F}_2] \le 3$ olan bütün $x$ kapalı noktalarını bulun. Kaç $\operatorname{Spec}\mathbb{F}_8 \to \mathbb{P}^1_{\mathbb{F}_2}$ morfizması vardır ve bunlar hangi noktalara gider?
:::

::: exercise exr:schm-z9 {level=1}
$\mathbb{P}^1_{\mathbb{Z}}(\mathbb{Z}/9)$'un noktalarını listeleyin. $\mathbb{F}_3$ üzerindeki her noktaya bunların kaçı indirgenir?
:::

::: exercise exr:schm-disjoint {level=1}
$X$ ve $Y$ şemalar olsun.

1. $X \sqcup Y$ ayrık birleşimi üzerindeki global fonksiyonları bulun.
2. $X \sqcup Y$'nin, ancak ve ancak $X$ ve $Y$ afin ise afin olduğunu gösterin.
:::

::: exercise exr:schm-axes {level=1}
Bir $k$ cismi için $\operatorname{Spec} k[x, y]/(xy)$'nin indirgenemez bileşenlerinin jenerik noktalarını ve bu noktalardaki yerel halkaları bulun. Aynısını $\operatorname{Spec}\mathbb{Z}[x]/(6x)$ için yapın.
:::

::: exercise exr:schm-sections-meet {level=2}
1. $\mathbb{P}^1_{\mathbb{Z}}$'nin $1$ ve $7$ kesitleri nerede kesişir?
2. $\mathbb{P}^1_{\mathbb{Z}}$'nin hiçbir kesitinin $0$, $1$ ve $\infty$ kesitlerinin üçünden birden kaçınmadığını gösterin.
3. Kesiti, hiçbir $p \ne 2$ asalı üzerinde $0$, $1$ ve $\infty$'un hiçbiriyle kesişmeyen bütün $t \in \mathbb{Q}$ sayılarını bulun.
:::

::: exercise exr:schm-open-noetherian {level=2}
Bir Noether şemasının her açık alt şemasının bir Noether şeması olduğunu gösterin. Kuazi kompakt olmayan bir açık alt şeması olan kuazi kompakt bir şema verin.
:::

::: exercise exr:schm-quasi-compact {level=2}
Bir şemanın, ancak ve ancak afin açık kümelerin sonlu bir birleşimi ise kuazi kompakt olduğunu gösterin. $X$ kuazi kompakt bir şema ve $f \in \Gamma(X, \mathcal{O}_X)$ olduğunda $X_f$'nin kuazi kompakt olduğu sonucunu çıkarın.
:::

::: exercise exr:schm-local-maps {level=2}
1. $R$ bir yerel halka ve $X$ bir şema olsun. $\operatorname{Spec} R \to X$ morfizmalarının, bir $x \in X$ noktası ile bir $\varphi : \mathcal{O}_{X,x} \to R$ yerel homomorfizmasının $(x, \varphi)$ ikilileriyle birebir eşlendiğini gösterin.
2. $X$, bir $k$ cismi üzerinde iki orijinli doğru olsun. Görüntüsü hiçbir afin açık kümenin içinde olmayan bir $\operatorname{Spec}(k \times k) \to X$ morfizması bulun.
:::

::: exercise exr:schm-noetherian-qs {level=2}
Her yerel Noether şemanın kuazi ayrılmış olduğunu gösterin. Bir Noether şemasının iki afin açık kümesinin kesişimi her zaman afin midir?
:::

::: exercise exr:schm-two-origins-plane {level=3}
$S$, bir cisim üzerinde $n \ge 2$ değişkenli ya da sonsuz sayıda $x_1, x_2, \dots$ değişkenli bir polinom halkası ve $o$, bütün değişkenlerin idealinin noktası olsun. $X$, $\operatorname{Spec} S$'nin iki kopyasından, $\operatorname{Spec} S \setminus \{o\}$ boyunca birim dönüşümle yapıştırılsın.

1. Sonlu sayıda değişken için $X$'in kuazi ayrılmış olduğunu gösterin.
2. Sonsuz sayıda değişken için $X$'in kuazi ayrılmış olmadığını gösterin.
3. İki durumda da @eq:schm-qcqs homomorfizmasının bu $X$ ve bütün $f$'ler için bir izomorfizma olduğunu gösterin. Demek ki @lem:schm-qcqs içindeki koşul yeterlidir ama gerekli değildir.
:::

::: exercise exr:schm-stalks {level=3}
1. Bir şemanın, ancak ve ancak bütün sapları indirgenmiş ise indirgenmiş olduğunu gösterin.
2. Sapları yalnızca cisim olan ve bir tamlık şeması olmayan bir şema verin.
3. $X$, sapları hep tamlık bölgesi olan, boş olmayan, bağlantılı bir Noether şeması olsun. $X$'in bir tamlık şeması olduğunu gösterin.
:::

::: exercise exr:schm-no-qc {level=3}
$k$ bir cisim olsun.

1. $X = \bigsqcup_{n \ge 1} \operatorname{Spec} k[t]/(t^n)$ ve $f = (t, t, \dots)$ olsun. @lem:schm-qcqs lemmasının 1. maddesinin $X$ ve $f$ için geçersiz olduğunu gösterin.
2. $X = \bigsqcup_{n \ge 1} \operatorname{Spec} k[t]$ ve $f = (t, t, \dots)$ olsun. Lemmanın 2. maddesinin geçersiz, 1. maddesinin geçerli olduğunu gösterin.
:::

::: exercise exr:schm-class-group {level=3}
$B = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ ve $\bar{w} = 1 - \sqrt{-5}$ olsun, dolayısıyla $w\bar{w} = 6$'dır.

1. $D(2)$ üzerindeki $(2, w)$ vektörünün ve $D(3)$ üzerindeki $(\bar{w}, 3)$ vektörünün tek bir $h : \operatorname{Spec} B \to \mathbb{P}^1_{\mathbb{Z}}$ morfizması verdiğini gösterin.
2. $h$'nin bir $a \in B^2$ unimodüler vektörü için $[a]$ biçiminde olmadığını gösterin. $(2, w)$ idealinin esas ideal olmadığını kullanın (@prop:dede-class-z-sqrt-5).
:::

::: exercise exr:schm-finite-not-affine {level=3}
$R_1$ ve $R_2$, kesirler cismi aynı $K$ olan ayrık değerleme halkaları olsun. $\operatorname{Spec} R_1$ ve $\operatorname{Spec} R_2$'yi, $\operatorname{Spec} K$ açık noktası boyunca $K$'nin birim dönüşümüyle yapıştırın. Sonuç olan $X$'in üç noktası vardır. $X$'in, ancak ve ancak $R_1 \ne R_2$ ise afin olduğunu gösterin. İpucu: $R_1 \ne R_2$ için, bir kapalı noktadaki değeri $0$, ötekindeki değeri $1$ olan bir fonksiyon bulun.
:::

::: exercise exr:schm-origins-automorphisms {level=3}
$X$, bir $k$ cismi üzerinde iki orijinli doğru olsun. $X$'in, fonksiyonların geri çekmesi $k$-doğrusal olan otomorfizmalarının grubunun $k^\times \times \mathbb{Z}/2$ olduğunu gösterin.
:::

::: exercise exr:schm-no-closed-point {level=4 source=schwede2005}
1. Boş olmayan her kuazi kompakt şemanın bir kapalı noktası olduğunu gösterin.
2. $k$ bir cisim, $K = k(x_1, x_2, \dots)$ ve $G$, sonlu sayıda terimi sıfırdan farklı olan tam sayı dizilerinin grubu olsun. $G$'yi sözlük sırasıyla sıralayın: $\alpha$'nın sıfırdan farklı ilk terimi pozitifse $\alpha > 0$'dır. $v(x_i)$ değeri $i$'inci birim vektör olan bir $v : K^\times \to G$ değerlemesi kurun.
3. $V$, $v$'nin değerleme halkası ve $\mathfrak{m}$ onun maksimal ideali olsun. $\operatorname{Spec} V \setminus \{\mathfrak{m}\}$ şemasının boş olmadığını ve kapalı noktası olmadığını gösterin.
:::

::: exercise exr:schm-count {level=2 compute=true}
1. Bütün $m \le 100$ için $\mathbb{P}^1$ ve $\mathbb{P}^2$'nin $\mathbb{Z}/m$ üzerindeki noktalarını @alg:schm-points ile sayın ve @prop:schm-counts ile karşılaştırın.
2. Hangi $m \le 100$ için $\mathbb{P}^1$'in $\mathbb{Z}/m$ üzerindeki noktaları en çoktur?
3. $\mathbb{P}^1$'in $\mathbb{Z}/m$ üzerinde tam olarak $12$ noktasının olduğu bütün $m$'leri bulun. $m = 11$'e kadar aramak neden yeter?
:::

::: exercise exr:schm-lean {level=2 lean=true}
$U$, bir $X$ şemasının, küme olarak $U = X$ olan bir afin açık kümesi olsun. $X$'in bir afin şema olduğunu Lean'de gösterin.
:::

::: lean exr:schm-lean
:::

## Konuşalım

1. Bir manifold $\mathbb{R}^n$'nin açık kümelerinden yapıştırılır ve bütün haritaları aynı görünür. Bir şema için bir haritanın boyutunun yerini ne alır? Haritalar hakkındaki hangi olgular artık doğru değildir?
2. Bir şemanın noktaları, değerleri bir cisimde olan noktalar ve değerleri bütün halkalarda olan noktalar, “nokta nedir?” sorusuna üç cevaptır. Her birine ne zaman ihtiyacınız olur?
3. @thm:schm-local-points teoreminde neden bir yerel halka istiyoruz? Ortak kısımlardaki $v_{ij}$ tersinir elemanlarının neyi ölçtüğünü tartışın.

Proje: $\mathbb{Z}$ üzerindeki iki afin doğruyu $D(t^2 - t)$ ve $D(u^2 - u)$ boyunca, bulabildiğiniz kadar çok yolla yapıştırın. Her sonucun global fonksiyonlarını bulun ve hangi sonuçların izomorf olduğuna karar verin.
