---
title: "Kompaktlık"
source: content/N11-elliptic-equations/02-sobolev-embeddings/05-esm-compactness.md
source_hash: "0cfe7b6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir denklemi çözmek için çoğu zaman yaklaşık çözümlerden bir $u_j$ dizisi yapar, onu $H^1(U)$'da sınırlar ve bir alt dizinin zayıf bir $u$ limitini alırız. Doğrusal bir denklem için bu yeterlidir. $u_j^3$ ya da $\lVert u_j \rVert_{L^2}$ gibi bir terim zayıf bir limite geçmez. Onun için bir $L^q$'nun normunda yakınsama gerekir. $q$, Sobolev üssünün altında kalırsa, bunu gradyan için bir sınır verir.

## Teorem

Doğrusal bir dönüşüm, her sınırlı dizinin görüntüsünün yakınsak bir alt dizisi varsa bir [[compact-operator|kompakt operatördür]]. $u \mapsto u$ dönüşümü kompakt bir operatörse bir gömme *kompakttır*.

::: theorem thm:esm-rellich-kondrachov (Rellich-Kondrachov teoremi)
$U \subset \mathbb{R}^n$ bir Lipschitz bölgesi ve $1 \le p < \infty$ olsun. **Rellich-Kondrachov teoremi** (Rellich-Kondrachov theorem) gereğince aşağıdaki gömmeler kompakttır:

1. $p < n$ ise, $1 \le q < p^*$ için $W^{1,p}(U) \to L^q(U)$;
2. $p = n$ ise, $1 \le q < \infty$ için $W^{1,p}(U) \to L^q(U)$;
3. $p > n$ ise, maksimum normuyla $W^{1,p}(U) \to C(\bar U)$.

Aynısı her sınırlı $U$ açık kümesi üzerinde $W_0^{1,p}(U)$ için de doğrudur. Özellikle $W^{1,p}(U) \to L^p(U)$ bütün $p$'ler için kompakttır.
:::

::: proof
Bütün $j$'ler için $\lVert u_j \rVert_{W^{1,p}(U)} \le M$ olsun. Plan: gradyan için bir sınır, ötelemeleri $L^1$'de yakın kılar ve Kolmogorov-Riesz teoremi $L^1$'de yakınsayan bir alt dizi verir. Daha yüksek bir $L^b$'deki bir sınır bunu $L^q$'ya yükseltir.

*Genişletme.* @thm:esb-extension teoreminin operatörüyle $v_j = E u_j$ olsun. $W_0^{1,p}(U)$ için $v_j$, $u_j$'nin $0$ ile genişletmesi olsun. $v_j$'ler $W^{1,p}(\mathbb{R}^n)$'de sınırlıdır ve hepsi ortak bir $B_R$ yuvarının dışında $0$'dır. $B_R$ üzerinde Hölder eşitsizliği gereğince $W^{1,1}(\mathbb{R}^n)$'de sınırlıdırlar.

*Ötelemeler.* Bir $v$ test fonksiyonu ve $h \in \mathbb{R}^n$ için $v(x + h) - v(x) = \int_0^1 h \cdot \nabla v(x + th) \, dt$'dir. $x$ üzerinden integral alır ve Tonelli teoremini kullanırız:
$$ \int_{\mathbb{R}^n} |v(x + h) - v(x)| \, dx \le |h| \, \lVert \nabla v \rVert_{L^1(\mathbb{R}^n)} . $$ {#eq:esm-translates}
Yoğunluk gereğince bu, bütün $v \in W^{1,1}(\mathbb{R}^n)$ için geçerlidir. Demek ki bütün $j$'ler için tek bir $C$ ile $\lVert v_j(\cdot + h) - v_j \rVert_{L^1} \le C |h|$'dir.

*$L^1$'de yakınsama.* $\{v_j\}$ kümesi $L^1(\mathbb{R}^n)$'de sınırlıdır, ötelemeleri düzgün olarak yakındır ve $B_R$'nin dışındaki kuyrukları $0$'dır. @thm:lsp-kolmogorov-riesz gereğince, yine $v_j$ denen bir alt dizi $L^1(\mathbb{R}^n)$'de yakınsar.

*$p \le n$ için $L^q$'da yakınsama.* $q > 1$, 1. ya da 2. maddedeki gibi olsun. $p < n$ için $b = p^*$, $p = n$ için sonlu herhangi bir $b > q$ alın. @thm:esm-embedding gereğince, $W_0^{1,p}(U)$ için de, $u_j$'ler $L^b(U)$'da sınırlıdır. O zaman $a = 1$ ile @eq:esm-between şunu verir:
$$ \lVert u_j - u_k \rVert_{L^q(U)} \le \lVert u_j - u_k \rVert_{L^1(U)}^\theta \, \lVert u_j - u_k \rVert_{L^b(U)}^{1-\theta} \le (C M)^{1-\theta} \, \lVert u_j - u_k \rVert_{L^1(U)}^\theta $$
burada $\theta > 0$'dır. Demek ki $(u_j)$, $L^q(U)$'da bir Cauchy dizisidir.

*$p > n$ için yakınsama.* @thm:esm-embedding gereğince $u_j$'ler $C^{0,\gamma}(\bar U)$'da sınırlıdır. Demek ki $\bar U$ kompakt kümesi üzerinde sınırlı ve eş süreklidirler ve @thm:asc-arzela-ascoli düzgün yakınsayan bir alt dizi verir. Bu aynı zamanda $L^p(U)$'da yakınsak bir dizidir.
:::

Teoremi en sık kullandığımız biçim şudur. $1 < p < \infty$ olsun ve $U$ bir Lipschitz bölgesi olmak üzere $(u_j)$, $W^{1,p}(U)$'da sınırlı olsun. O zaman şunları sağlayan bir alt dizi ve bir $u \in W^{1,p}(U)$ vardır:
$$ u_j \to u \ \text{ şu uzayda: } L^p(U) , \qquad \nabla u_j \rightharpoonup \nabla u \ \text{ zayıf olarak, şu uzayda: } L^p(U) . $$ {#eq:esm-weak-strong}
Zayıf limit @thm:wtop-reflexive-ball gereğince vardır ve kompakt bir operatör zayıf limitleri limitlere götürür (@prop:fred-weak-to-norm). Fonksiyonlar normda yakınsar. Gradyanları genel olarak yakınsamaz.

## Kompaktlığı yitirmenin üç yolu

Her varsayım bir kaçış yolunu kapatır. @fig:esm-concentration ilk ve en önemli yolu gösteriyor.

::: example ex:esm-lost (Yoğunlaşma, öteleme, salınım)
1. *$q = p^*$'da yoğunlaşma.* $\varphi \ne 0$, $B_1 \subset \mathbb{R}^3$ üzerinde bir test fonksiyonu ve $u_k(x) = k^{1/2} \varphi(kx)$ olsun. @eq:esm-scaling gereğince şunlar geçerlidir:
$$ \lVert \nabla u_k \rVert_{L^2} = \lVert \nabla \varphi \rVert_{L^2} , \qquad \lVert u_k \rVert_{L^6} = \lVert \varphi \rVert_{L^6} , \qquad \lVert u_k \rVert_{L^2} = k^{-1} \lVert \varphi \rVert_{L^2} . $$ {#eq:esm-bubbles}
Dizi $H_0^1(B_1)$'de sınırlıdır ve $L^2$'de $0$'a yakınsar. Demek ki bir alt dizinin $H_0^1(B_1)$'deki ya da $L^6(B_1)$'deki her zayıf limiti $0$'dır ve dizinin tamamı zayıf olarak $0$'a yakınsar. Ama $L^6$'daki norm değişmez. Demek ki hiçbir alt dizi $L^6(B_1)$'de yakınsamaz.
2. *Sonsuza öteleme.* $\varphi \ne 0$, $\mathbb{R}^n$ üzerinde bir test fonksiyonu ve $u_k(x) = \varphi(x - k e_1)$ olsun. Bütün normlar sabittir. Büyük $|j - k|$ için destekler ayrıktır ve $\lVert u_j - u_k \rVert_{L^q}^q = 2 \lVert \varphi \rVert_{L^q}^q$'dur. Demek ki $W^{1,p}(\mathbb{R}^n)$'nin gömmeleri hiçbir $q$ için kompakt değildir.
3. *Salınım.* $U = (0, 1)$ üzerinde $u_k(x) = \sin k \pi x$ olsun. O zaman $\lVert u_k \rVert_{L^2}^2 = \frac12$ ve $j \ne k$ için $\lVert u_j - u_k \rVert_{L^2}^2 = 1$'dir. Hiçbir alt dizi $L^2$'de yakınsamaz. Gradyanlar sınırlı değildir: $\lVert u_k' \rVert_{L^2} = \frac{k \pi}{\sqrt 2}$.
:::

::: figure fig:esm-concentration {fig=n11-esm-concentration width=0.95}
$\varphi(x) = (1 - |x|^2)_+^2$ ve $k = 1, 2, 4$ için $\mathbb{R}^3$'te $u_k(x) = k^{1/2} \varphi(kx)$ fonksiyonları. (a) $r = |x|$'in fonksiyonları olarak profiller. (b) $u_k^6$'nın integralinin $4 \pi r^2 u_k^6$ yoğunluğu. Her eğrinin altındaki alan aynıdır ve $r = 0$'a doğru kayar. (c) $4 \pi r^2 u_k^2$ yoğunluğu. Alanı, $k = 1$ için olan alanın $k^{-2}$ katıdır.
:::

$u_k$ fonksiyonlarına *kabarcıklar* denir. Limitte $u_k^6$'nın integrali $0$ noktasında oturur ve zayıf limit onu görmez. $-\Delta u = u^5$ denkleminde aynı sorun olduğundan Bölüm 8 onlara geri döner.

## Ortadaki türev

İlk bir uygulama olarak bir gradyanı ikinci türevlerle ve fonksiyonla sınırlıyoruz. Birinci terim, istediğimiz kadar küçük bir çarpan alır.

::: lemma lem:esm-interpolation (İnterpolasyon)
$U$ bir Lipschitz bölgesi ve $1 \le p < \infty$ olsun. Her $\varepsilon > 0$ için, yalnızca $\varepsilon$, $p$ ve $U$'ya bağlı olan ve şunu sağlayan bir $C_\varepsilon$ sabiti vardır:
$$ \lVert \nabla u \rVert_{L^p(U)} \le \varepsilon \lVert D^2 u \rVert_{L^p(U)} + C_\varepsilon \lVert u \rVert_{L^p(U)} \qquad\text{şunların hepsi için: } u \in W^{2,p}(U) . $$ {#eq:esm-interpolation}
:::

::: proof
Bunun bir $\varepsilon$ için başarısız olduğunu varsayalım. O zaman her $j$ için, $\lVert \nabla u_j \rVert_{L^p} = 1$ olan ve şunu sağlayan bir $u_j$ vardır:
$$ 1 > \varepsilon \lVert D^2 u_j \rVert_{L^p} + j \lVert u_j \rVert_{L^p} . $$
Demek ki $L^p(U)$'da $u_j \to 0$'dır ve her $\partial_i u_j$, $W^{1,p}(U)$'da sınırlıdır. @thm:esm-rellich-kondrachov gereğince, bütün $i$'ler için $L^p(U)$'da $\partial_i u_j \to g_i$ olan bir alt diziye geçebiliriz. Bir $\varphi$ test fonksiyonu için $\int_U g_i \varphi \, dx = \lim_j \int_U \partial_i u_j \, \varphi \, dx = - \lim_j \int_U u_j \, \partial_i \varphi \, dx = 0$'dır. Demek ki $g = 0$'dır. Bu, $\lVert g \rVert_{L^p} = \lim_j \lVert \nabla u_j \rVert_{L^p} = 1$ ile çelişir.
:::

İspat kısadır, ama $C_\varepsilon$ için bir değer vermez. Bu, kompaktlıkla yapılan ispatlar için tipiktir ve gelecek kısımda aynı özellik vardır.

::: check chk:esm-compactness
$H^1(U) \to L^6(U)$ gömmesi bir $U \subset \mathbb{R}^2$ Lipschitz bölgesi için kompakt mıdır? Ya $U \subset \mathbb{R}^3$ için?
:::
