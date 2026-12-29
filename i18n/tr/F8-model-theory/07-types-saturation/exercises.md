---
title: Alıştırmalar
source: content/F8-model-theory/07-types-saturation/exercises.md
source_hash: "e96dca23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mtyp-empty-types {level=1}
Sonsuz bir kümenin ve $(\mathbb{Q}, <)$'nun $\emptyset$ üzerindeki bütün 1-tiplerini bulun.
:::

::: exercise exr:mtyp-naturals {level=1}
$\{n < x : n \in \mathbb{N}\}$'nin $(\mathbb{N}, <)$ içinde $\mathbb{N}$ üzerinde, $\mathbb{N}$'nin atladığı bir kısmi tip olduğunu gösterin.
:::

::: exercise exr:mtyp-successor {level=1}
$\mathbb{Z}$ üzerinde $S(x) = x + 1$ olsun. $(\mathbb{Z}, S)$'nin $\{0\}$ üzerindeki bütün tiplerini bulun. Elemeyi değil, elemanter genişlemelerin otomorfizmalarını kullanın.
:::

::: exercise exr:mtyp-finite {level=1}
Sonlu bir yapının her alt kümesi üzerindeki her tipi gerçeklediğini gösterin. Demek ki doygundur ve her $\kappa$ için $\kappa$-doygundur.
:::

::: exercise exr:mtyp-finite-parameters {level=2}
$\mathbb{Q}$'nun sonlu bir alt kümesi üzerindeki her tipin $(\mathbb{Q}, <)$ içinde gerçeklendiğini gösterin.
:::

::: exercise exr:mtyp-count-cuts {level=2}
$(\mathbb{Q}, <)$ içinde $\lvert S_1(\mathbb{Q}) \rvert = 2^{\aleph_0}$ olduğunu gösterin.
:::

::: exercise exr:mtyp-closed-set {level=2}
$(\mathbb{Q}, <)$ için $S_1(\mathbb{Q})$ içinde $[\Sigma_0] = \{0^+\}$ kümesinin kapalı olduğunu ve açık olmadığını gösterin. Gerçeklenen tiplerin açık ve yoğun bir alt küme oluşturduğunu gösterin: boş olmayan her açık küme bunlardan birini içerir.
:::

::: exercise exr:mtyp-one-point {level=2}
$[\varphi]$'nin, ancak ve ancak $[\varphi] \neq \emptyset$ ise ve her $\psi$ için $\mathfrak{M}_A \models \forall x \, (\varphi \to \psi)$ ile $\mathfrak{M}_A \models \forall x \, (\varphi \to \neg \psi)$'den biri geçerliyse tam olarak bir noktası olduğunu gösterin.
:::

::: exercise exr:mtyp-constants {level=2}
$\mathfrak{M}$ $\kappa$-doygun ve $B \subseteq M$, $\lvert B \rvert < \kappa$ olsun. $\mathfrak{M}_B$'nin $\kappa$-doygun olduğunu gösterin. $(\mathbb{Q}, <)_{\mathbb{Q}}$'nun doygun olmadığını gösterin.
:::

::: exercise exr:mtyp-vector-space {level=2}
$V$, $\mathcal{L}_K$ dilinde, bir $K$ cismi üzerinde sonsuz bir vektör uzayı olsun. $\lvert V \rvert = \max(\lvert K \rvert, \dim V)$'yi kullanarak $V$'nin ancak ve ancak $\dim V = \lvert V \rvert$ ise doygun olduğunu gösterin. Sonlu bir cisim üzerindeki her sonsuz vektör uzayının doygun olduğu sonucunu çıkarın.
:::

::: exercise exr:mtyp-ordered-field {level=2}
$\aleph_0$-doygun bir sıralı cismin, her $n \geq 1$ için $\varepsilon < 1/n$ olan bir $\varepsilon > 0$ elemanı olduğunu gösterin.
:::

::: exercise exr:mtyp-restriction {level=2}
$\pi \colon S_{n+1}(A) \to S_n(A)$, $p$'yi $x_1, \dots, x_n$ değişkenlerindeki formüllerine göndersin. $\pi$'nin sürekli ve örten olduğunu ve $\pi([\varphi]) = [\exists x_{n+1} \, \varphi]$ olduğunu gösterin; demek ki $\pi$ açık kümeleri açık kümelere götürür.
:::

::: exercise exr:mtyp-algebraic-numbers {level=2}
$\overline{\mathbb{Q}}$'nun homojen olduğunu ve doygun olmadığını gösterin. (Tanım kümesi sonlu olan bir kısmi elemanter dönüşümü, üretilen cisimlerin bir izomorfizmasına genişletin.)
:::

::: exercise exr:mtyp-dense-aleph-one {level=3}
$\mathfrak{M}$, uç noktasız $\aleph_1$-doygun bir yoğun sıralama olsun. Her sayılabilir alt kümenin üstten sınırlı olduğunu ve sayılabilir $A < B$ için $A$ ile $B$ arasında en az bir eleman bulunduğunu gösterin.
:::

::: exercise exr:mtyp-definable-size {level=3}
$\mathfrak{M}$ sonsuz bir doygun model ve $X \subseteq M^n$, parametrelerle tanımlanabilir sonsuz bir küme olsun. $\lvert X \rvert = \lvert M \rvert$ olduğunu gösterin.
:::

::: exercise exr:mtyp-prime-cones {level=3}
$R$ gerçek kapalı bir cisim ve $x = (x_1, \dots, x_n)$ olsun. $R[x]$'in bir *asal konisi*, $P + P \subseteq P$, $P P \subseteq P$, $P \cup (-P) = R[x]$, bütün $f$ için $f^2 \in P$ ve $-1 \notin P$ olan ve $\mathfrak{p} = P \cap (-P)$'nin bir asal ideal olduğu bir $P \subseteq R[x]$ kümesidir. $p \mapsto \{f : (f(x) \geq 0) \in p\}$'nin $S_n(R)$'den, $P \cap R = R_{\geq 0}$ olan $P$ asal konileri üzerine birebir ve örten bir dönüşüm olduğunu gösterin. (Örtenlik için $R[x]/\mathfrak{p}$'nin kesirler cismini sıralayın ve @thm:rcfm-real-closure ile @cor:rcfm-decidable sonuçlarını kullanın.)
:::

::: exercise exr:mtyp-svenonius {level=4}
$\mathcal{L}' = \mathcal{L} \cup \{R\}$, yeni bir $k$-li $R$ bağıntısıyla, ve $T'$ bir $\mathcal{L}'$-teorisi olsun. $T'$'nün her $\mathfrak{M}'$ modeli için, $\mathfrak{M}'|_{\mathcal{L}}$ indirgemesinin her otomorfizmasının $R$'yi kendisi üzerine götürdüğünü varsayalım. Svenonius teoremini ispatlayın: öyle $\varphi_1, \dots, \varphi_m$ $\mathcal{L}$-formülleri vardır ki $T'$'nün her modelinde bunlardan biri $R$'yi tanımlar.

1. Böyle değilse, bütün $\varphi$ $\mathcal{L}$-formülleri için birden, $T' \cup \{\neg \forall x \, (R(x) \leftrightarrow \varphi(x))\}$'in bir $\mathfrak{M}'$ modeli olduğunu gösterin. Bundan sonra $T'$'nün yerini $\mathfrak{M}'$'nün tam teorisi alır.
2. $\kappa$-doygun bir $\mathcal{L}'$-yapısının $\mathcal{L}$-indirgemesinin $\kappa$-doygun olduğunu gösterin.
3. @thm:mtyp-big-model ile $\mathfrak{U}' \succcurlyeq \mathfrak{M}'$'nü kurun ve $\mathfrak{U}'|_{\mathcal{L}}$'nin o teoremin 2. özelliğini taşıdığını gösterin.
4. $\mathfrak{U}'$ içinde $\mathcal{L}$-tipi aynı olan ve $R(a)$ ile $\neg R(b)$'yi sağlayan $a, b$ bulun. Bir çelişkiye ulaşın.
:::

::: exercise exr:mtyp-lean {level=2 lean=true}
Mathlib ile Lean'de `T : L.Theory` ve `p : L[[α]].Theory` olsun; `p` sonlu sağlanabilir olsun ve `T`'nin görüntüsünü içersin. `p`'nin, `T`'nin bir modelinde gerçeklenen bir `q : T.CompleteType α` içinde olduğunu ispatlayın.
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Doygun bir modelde betimleyebileceğiniz her eleman vardır.” Hangi betimlemeler için eleman vardır, hangileri için yoktur?
- *Öğretin.* $\mathbb{R}$, $\mathbb{Q}$'nun boşluklarını doldurduğu hâlde neden $(\mathbb{Q}, <)$'nun doygun olduğunu, $(\mathbb{R}, <)$'nin ise olmadığını @fig:mtyp-cuts ile açıklayın.
