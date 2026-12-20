---
title: Büzülme olmadan sabit noktalar
source: content/N3-real-analysis/08-contractions/07-cmap-beyond.md
source_hash: "0e2ec81c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büzülme ilkesi, düzgün bir $L < 1$ çarpanı ister. @ex:cmap-no-fixed-point ise $d(f(x), f(y)) < d(x, y)$ gibi daha zayıf bir koşulun $\mathbb{R}$ üzerinde yetmediğini gösterdi. Kompakt bir uzayda bu koşul yeter. Kompaktlık, Bölüm 4 ve 5'te düzgün sınırların yerini aldığı gibi, düzgün çarpanın yerini alır.

::: proposition prop:cmap-edelstein (Edelstein teoremi)
$X$ boş olmayan kompakt bir metrik uzay olsun ve $f \colon X \to X$ şu koşulu sağlasın:
$$ d(f(x), f(y)) < d(x, y) \qquad \text{şu koşulu sağlayan her } x, y \in X \text{ için: } x \ne y . $$
O zaman $f$'nin tek bir $p$ sabit noktası vardır ve her $x_0 \in X$ için $f^n(x_0)$ yinelemeleri $p$'ye yakınsar.
:::

::: proof
$f$ dönüşümü $1$ sabitli bir Lipschitz dönüşümüdür, bu yüzden süreklidir ve $g(x) = d(x, f(x))$ de süreklidir. @thm:mcont-extreme-value gereğince $g$, bir $p$ noktasında minimum değerini alır. $f(p) \ne p$ olsaydı şu olurdu:
$$ g(f(p)) = d(f(p), f(f(p))) < d(p, f(p)) = g(p) , $$
Bu, $p$'nin seçimiyle çelişir. Demek ki $f(p) = p$. $q$ ikinci bir sabit nokta ise $p = q$ olmadıkça $d(p, q) = d(f(p), f(q)) < d(p, q)$ olur. Yinelemelerin yakınsaması @exr:cmap-edelstein-iterates alıştırmasıdır.
:::

::: lean prop:cmap-edelstein
:::

Teorem bir yakınsama hızı vermez ve yinelemeler yavaş olabilir.

::: example ex:cmap-sine (Sinüsün yinelemeleri)
$X = [0, 1]$ üzerinde $f = \sin$ olsun. Ortalama değer teoremine göre $x$ ile $y$ arasında bir $\xi$ için $|\sin x - \sin y| = |\cos \xi| \, |x - y|$ olur ve $\xi = 0$ olmadıkça $|\cos \xi| < 1$ olur. Böylece $x \ne y$ için $|\sin x - \sin y| < |x - y|$ olur ve yinelemeler $0$ sabit noktasına yakınsar. $\sin'(0) = 1$ olduğu için sinüs, $[0, 1]$ aralığının bir büzülmesi değildir. $x_0 = 1$ ile başlayınca $x_{10}$, $x_{100}$ ve $x_{1000}$ değerleri yaklaşık $0.463$, $0.169$ ve $0.0546$'dır. Bunlar $\sqrt{3/n}$'ye yakındır ve hata $L^n$ gibi değil, $n^{-1/2}$ gibi küçülür.
:::

## Brouwer teoremi

Bölüm 6, her sürekli $f \colon [0, 1] \to [0, 1]$ dönüşümünün bir sabit noktasını ara değer teoremiyle buldu (@ex:mcon-fixed-point). Uzaklıklar üzerine hiçbir koşul gerekmedi. Bedeli şudur: sabit nokta, birim dönüşümnde olduğu gibi, tek olmak zorunda değildir ve yinelemeler onu bulmak zorunda değildir. $f(x) = 1 - x$ için $x_0 = 0$'dan başlayan yinelemeler $0$ ile $1$ arasında sıçrar, oysa sabit nokta $\tfrac12$'dir.

Aralık, $\mathbb{R}$'nin kapalı birim yuvarıdır. Brouwer aynı önermeyi her boyutta ispatladı [@brouwer1911].

::: theorem thm:cmap-brouwer (Brouwer sabit nokta teoremi)
$\bar B$, $\mathbb{R}^n$'nin kapalı birim yuvarı olsun. Her sürekli $f \colon \bar B \to \bar B$ dönüşümünün bir sabit noktası vardır.
:::

$n \ge 2$ için ispat, bu cildin kurmadığı araçlar gerektirir. Topoloji cildi G1, $n = 2$ durumunu temel grupla, genel durumu homolojiyle ispatlar. Sonuç yuvarın topolojik bir özelliğidir (@def:mcont-topological-property), bu yüzden $\bar B$'ye homeomorf her küme için, örneğin kapalı bir kare ya da kapalı bir üçgen için de geçerlidir. Fonksiyonel analiz cildi N7 bunu Banach uzaylarının kompakt dışbükey kümelerine genişletir, buna Schauder teoremi denir. Sağ tarafları sürekli olup Lipschitz olmayan diferansiyel denklemler için de kullanır.

Bu bölümün üç teoremi farklı soruları yanıtlar. Büzülme ilkesi, güçlü bir koşul altında tek bir sabit nokta, bir yöntem ve bir hata sınırı verir. Edelstein teoremi, daha zayıf bir koşul ve kompaktlık altında hata sınırı olmadan aynısını verir. Brouwer teoremi, en zayıf koşul altında yalnızca varlık verir ve ispatları genel olarak hızlı bir yöntem sunmaz.

::: check chk:cmap-beyond
1. $f(x) = \sqrt{x^2 + 1}$ fonksiyonu $[0, 10]$ üzerinde @prop:cmap-edelstein koşulunu sağlar mı? Önerme neden uygulanmaz?
2. $[0, 1]$ aralığını kendi içine götüren ve tam olarak üç sabit noktası olan sürekli bir dönüşüm verin.
3. Çemberin kendi içine her sürekli dönüşümünün bir sabit noktası var mıdır?
:::

## R^n içinde büzülmeler {#sec:cmap-link-n2 link=N2}

N2, $\mathbb{R}^n$'nin kapalı bir kümesinin bir [[contraction]] için sabit nokta teoremini ispatladı (@thm:contraction-rn). $\mathbb{R}^n$'nin kapalı bir kümesi tamdır, bu yüzden bu, aynı ispatla @thm:cmap-banach teoreminin $X = E$ durumudur. N2, büzülme sabitlerini kapalı bir yuvar üzerindeki türev sınırından buldu (@prop:inv-derivative-contraction) ve ilkeyi ters fonksiyon teoremini ispatlamak için kullandı (@thm:inverse-function). İspat, küçük bir yuvar üzerinde $f(x) = y$ denklemini $x \mapsto x + Df(a)^{-1} (y - f(x))$ dönüşümünün sabit noktası olarak çözer. Bu ciltte Bölüm 11, türevin tersi için @cor:cmap-invertible-open ile bu ispatı Banach uzayları arasındaki dönüşümler için yineler.
