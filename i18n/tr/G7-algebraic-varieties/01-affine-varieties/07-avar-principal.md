---
title: "Esas açık kümeler"
source: content/G7-algebraic-varieties/01-affine-varieties/07-avar-principal.md
source_hash: "211fdb09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Orijini çıkarılmış doğru $\mathbb{A}^1$'de kapalı değildir. Yine de $xy = 1$ hiperbolü onun üzerine bir birebir eşlemeyle izdüşer. Demek ki bu açık küme, onu düzleme yerleştirirsek, bir afin varyetedir. Aynı şey, tek bir $f \neq 0$ koşuluyla verilen her açık küme için de işler.

::: definition def:avar-principal (Esas açık küme)
$X$ bir afin varyete ve $f \in k[X]$ olsun. $D(f) = \{ p \in X : f(p) \neq 0 \} = X \setminus V(f)$ kümesine $f$'nin **esas açık küme**si (principal open set) denir.
:::

::: lean def:avar-principal
:::

A7, asal ideallerin buna karşılık gelen kümesi için aynı harfleri kullanır ve bizim $D(f)$'mizin noktaları o kümenin kapalı noktalarıdır. $D(f) \cap D(g) = D(fg)$'dir. Her $X \setminus V(f_1, \dots, f_r)$ açık kümesi $D(f_1), \dots, D(f_r)$ kümelerinin birleşimidir. Demek ki esas açık kümeler topolojinin bir tabanını oluşturur ve her açık küme için bunların sonlu sayıda olanı yeter.

$k[X]_f$ yerelleştirmesinin her elemanı bir $g/f^n$ kesridir (A7, @def:lclz-away) ve $D(f)$ üzerinde $p \mapsto g(p)/f(p)^n$ fonksiyonunu verir. Fonksiyonları bunlar olan bir varyete arıyoruz. Yeni $1/f$ fonksiyonu yeni bir $s$ koordinatı olur (@fig:avar-hyperbola). $X \subseteq \mathbb{A}^n$ için şunu koyun:
$$ X_f = \{ (p, s) \in X \times \mathbb{A}^1 : s\,f(p) = 1 \} \subseteq \mathbb{A}^{n + 1} . $$ {#eq:avar-xf}

::: figure fig:avar-hyperbola {fig=g7-avar-hyperbola width=0.6}
$xs = 1$ hiperbolünün gerçek noktaları, doğrunun üst tarafına çizilmiş. Doğrunun her $x \neq 0$ noktasının üstünde ya da altında, $s = 1/x$ yüksekliğinde, eğrinin tek bir noktası vardır. $0$'ın üzerinde eğrinin hiçbir noktası yoktur.
:::

::: proposition prop:avar-principal (Bir esas açık küme bir afin varyetedir) {lean="none: Mathlib has no affine variety X_f in k^(n + 1) for a principal open set, nor the isomorphism of its coordinate ring with the localization"}
$X$ bir afin varyete ve $f \in k[X]$ olsun. $X_f$ kümesi bir afin varyetedir ve $\pi : X_f \to X$, $(p, s) \mapsto p$ izdüşümü, $X_f$'den $D(f)$ üzerine bir homeomorfizmadır. $k[X_f]$ koordinat halkası $k[X]_f$ yerelleştirmesine izomorftur.
:::

::: proof
*Küme.* $X_f$, $X \times \mathbb{A}^1$ varyetesinde $sf - 1$'in sıfır kümesidir, dolayısıyla kapalıdır. $\pi$ dönüşümü $D(f)$ üzerine bir birebir eşlemedir ve tersi $p \mapsto (p, 1/f(p))$'dir.

*Topoloji.* $\pi$ dönüşümü bir polinom dönüşümüdür, dolayısıyla süreklidir. Kapalı kümeleri $D(f)$'nin kapalı alt kümelerine gönderdiğini gösteririz. $X_f$'nin her kapalı alt kümesi, $h \in k[X_f]$ olmak üzere $V(h)$ kümelerinin bir kesişimidir ve $\pi$ birebirdir, dolayısıyla tek bir $V(h)$'yi düşünmek yeter. $g_i \in k[X]$ olmak üzere $h = \sum_{i=0}^{N} g_i s^i$ yazın. $X_f$ üzerinde $sf = 1$ olduğundan $f^N h = \sum_i g_i f^{N - i}$ elde ederiz ve bu, $k[X]$'te bir $g$ fonksiyonudur. $f^N$ çarpanının $X_f$ üzerinde sıfırı yoktur. Demek ki $\pi(V(h)) = V(g) \cap D(f)$'dir; bu, $D(f)$'nin kapalı bir alt kümesidir.

*Halka.* $\pi^* : k[X] \to k[X_f]$ geri çekmesi $f$'yi, tersi $s$ olan bir tersinir elemana gönderir. A7, @thm:lclz-universal gereğince $\alpha(g/f^n) = \pi^*(g)\,s^n$ olan bir $\alpha : k[X]_f \to k[X_f]$ homomorfizması vardır. Örtendir, çünkü $k[X_f]$, $\pi^*(k[X])$ ve $s = \alpha(1/f)$ tarafından üretilir. Çekirdek için $\alpha(g/f^n) = 0$ olsun. O zaman her $p \in D(f)$ için $g(p)/f(p)^n = 0$'dır, dolayısıyla $g$, $D(f)$ üzerinde ve $fg$, $X$ üzerinde sıfır olur. O hâlde $k[X]$'te $fg = 0$ ve $k[X]_f$'de $g/f^n = fg/f^{n+1} = 0$'dır.
:::

Bundan sonra $D(f)$'yi, $\pi$ birebir eşlemesi aracılığıyla, koordinat halkası $k[X]_f$ olan bir afin varyete sayarız.

::: example ex:avar-principal-plane (Düzlemin parçaları)
$\mathbb{A}^2$'de $D(x)$ kümesi, $x = 0$ doğrusu çıkarılmış düzlemdir ve koordinat halkası $k[x, x^{-1}, y]$'dir. $D(xy) = D(x) \cap D(y)$ kümesi, eksenleri çıkarılmış düzlemdir. Halkası $k[x, x^{-1}, y, y^{-1}]$'dir.

$U = D(x) \cup D(y) = \mathbb{A}^2 \setminus \{(0, 0)\}$ birleşimi açıktır ve $D(f)$ biçiminde değildir. $U = D(f)$ ise $V(f)$ orijindir, dolayısıyla $f$ sabit değildir. O zaman @prop:avar-hypersurface gereğince orijinin $(x, y)$ idealinin tek bir üreteci vardır. Ama $x$ ile $y$'nin sabitler dışında ortak çarpanı yoktur. Bölüm 3 daha fazlasını gösterir: fonksiyonlarının doğal bir tanımıyla $U$ bir afin varyete değildir.
:::

## Matris grupları

Elemanları $k$'de olan $n \times n$ matrisler, $x_{ij}$ koordinatlarıyla, $\mathbb{A}^{n^2}$'nin noktalarıdır. Determinant $x_{ij}$'lerin bir polinomudur. Demek ki özel doğrusal grup ve genel doğrusal grup şunlardır:
$$ \mathrm{SL}_n(k) = V(\det - 1) , \qquad \mathrm{GL}_n(k) = D(\det) . $$ {#eq:avar-groups}
Birincisi $\mathbb{A}^{n^2}$'de bir hiperyüzeydir. İkincisi bir esas açık kümedir, dolayısıyla koordinat halkası, $\det$'in tersinir yapıldığı $k[x_{ij}]$ olan bir afin varyetedir. $n = 1$ için bu, hiperboldür. İndirgenemez bir uzayın boş olmayan bir açık alt kümesi olarak $\mathrm{GL}_n(k)$ indirgenemezdir. @exr:avar-sl2 gereğince bu, $\mathrm{SL}_n(k)$ için de geçerlidir.

Grup yapısı polinom dönüşümlerinden oluşur. Bir $AB$ çarpımının elemanları $A$ ile $B$'nin elemanlarının polinomlarıdır. $A^{-1}$'in elemanları, ek matrisin elemanlarının $\det A$ ile bölünmesiyle elde edilir. Bunlar $x_{ij}$'lerin ve $1/\det$'in polinomlarıdır, dolayısıyla $\mathrm{GL}_n(k)$'nin koordinat halkasındadır. $\mathrm{SL}_n(k)$ üzerinde ters, ek matristir.

::: check chk:avar-principal
1. $X = V(xy) \subseteq \mathbb{A}^2$ olsun. $D(x)$ kümesini, onun $X$'teki kapanışını ve $k[X]_x$ halkasını bulun.
2. $D(f) = X$ olmasının ancak ve ancak $f$, $k[X]$'in bir tersinir elemanı ise geçerli olduğunu gösterin.
3. $\mathrm{SL}_2(k)$ üzerindeki $A \mapsto A^{-1}$ dönüşümünün koordinatları, matrisin elemanlarının $1$. dereceden polinomlarıdır. Bunları yazın.
:::
