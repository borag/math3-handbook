---
title: "Sobolev eşitsizliği"
source: content/N11-elliptic-equations/02-sobolev-embeddings/02-esm-sobolev.md
source_hash: "e0d3bf60"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$i$ ekseni yönündeki türev, $u$'yu bu eksene paralel her doğru üzerinde denetler. $u \in C_c^1(\mathbb{R}^n)$ ve $x \in \mathbb{R}^n$ için soldan ve sağdan alınan integraller şunu verir:
$$ 2 |u(x)| \le \int_{-\infty}^\infty |\partial_i u| \, dx_i , \qquad i = 1, \dots, n . $$ {#eq:esm-lines}
Sağ taraf $x_i$'ye bağlı değildir. Demek ki $|u|$'nun $n$ sınırı vardır ve bunların her biri bir koordinatı unutur. Gelecek lemma böyle sınırların nasıl birleştirileceğini söyler.

## Hacim ve gölgeler

$x \in \mathbb{R}^n$ için $\hat x_i \in \mathbb{R}^{n-1}$, $x$ noktasının $x_i$ koordinatı atılmış hâli olsun.

::: lemma lem:esm-loomis-whitney (Loomis-Whitney eşitsizliği)
$n \ge 2$ olsun ve $f_1, \dots, f_n \colon \mathbb{R}^{n-1} \to [0, \infty]$ ölçülebilir olsun. $0 \cdot \infty = 0$ kuralıyla şu geçerlidir:
$$ \int_{\mathbb{R}^n} \prod_{i=1}^n f_i(\hat x_i) \, dx \le \prod_{i=1}^n \Big( \int_{\mathbb{R}^{n-1}} f_i^{\,n-1} \, dy \Big)^{1/(n-1)} . $$ {#eq:esm-loomis-whitney}
Bu, **Loomis-Whitney eşitsizliği**dir (Loomis-Whitney inequality).
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 2$ için Tonelli teoremi gereğince iki taraf da $\int f_1 \, dy \int f_2 \, dy$'dir.

*$n$'den $n + 1$'e adım.* Son $t = x_{n+1}$ koordinatını sabit tutar, $n$ için lemmayı kullanır ve sonra $t$ üzerinden integral alırız. $x' \in \mathbb{R}^n$ ile $x = (x', t)$ yazın. O zaman $f_{n+1}$, $x'$'nün bir fonksiyonudur ve $i \le n$ için $f_i(\hat x_i)$ fonksiyonu $\hat x'_i$ ve $t$'ye bağlıdır. $F(t)$, çarpımın $x' \in \mathbb{R}^n$ üzerinden integrali olsun. $n$ ve $n' = \frac{n}{n-1}$ üsleriyle Hölder eşitsizliği gereğince şu geçerlidir:
$$ F(t) \le \lVert f_{n+1} \rVert_{L^n(\mathbb{R}^n)} \Big( \int_{\mathbb{R}^n} \prod_{i=1}^n f_i(\hat x'_i, t)^{n'} \, dx' \Big)^{1/n'} . $$
Son integrale, $n$ ve $f_i(\cdot, t)^{n'}$ fonksiyonları için lemma uygulanır. $n' (n - 1) = n$ ve $\frac{1}{n'} \cdot \frac{1}{n-1} = \frac1n$ olduğundan sonuç şudur:
$$ F(t) \le \lVert f_{n+1} \rVert_{L^n(\mathbb{R}^n)} \prod_{i=1}^n h_i(t)^{1/n} , \qquad h_i(t) = \int_{\mathbb{R}^{n-1}} f_i(y, t)^n \, dy . $$
Şimdi $t$ üzerinden integral alın. Her birinin üssü $n$ olan $n$ çarpan için Hölder eşitsizliği, iki çarpan durumundan tümevarımla çıkar ve şunu verir:
$$ \int_{\mathbb{R}} \prod_{i=1}^n h_i^{1/n} \, dt \le \prod_{i=1}^n \Big( \int_{\mathbb{R}} h_i \, dt \Big)^{1/n} = \prod_{i=1}^n \lVert f_i \rVert_{L^n(\mathbb{R}^n)} . $$
Bu, $n + 1$ için @eq:esm-loomis-whitney eşitsizliğidir.
:::

Lemmanın geometride bir anlamı vardır. $E \subset \mathbb{R}^n$ açık ve sınırlı olsun ve $E_i$, onun $i$ yönündeki *gölgesi*, yani $x \in E$ olan bütün $\hat x_i$'lerin kümesi olsun. $f_i$, $E_i$ üzerinde $1$, başka yerlerde $0$ ise çarpım $E$ üzerinde en az $1$'dir. Demek ki şu geçerlidir:
$$ |E|^{n-1} \le |E_1| \, |E_2| \cdots |E_n| . $$ {#eq:esm-shadows}
@fig:esm-loomis-whitney içinde olduğu gibi, gölgeleri küçük olan bir cismin hacmi küçüktür.

::: figure fig:esm-loomis-whitney {fig=n11-esm-loomis-whitney width=0.75}
$\mathbb{R}^3$'te dört birim küpten yapılmış bir $E$ cismi ve duvarlardaki ve yerdeki üç gölgesi. Her gölgenin alanı $3$'tür. @eq:esm-shadows burada $4^2 = 16 \le 3 \cdot 3 \cdot 3 = 27$'dir.
:::

## Eşitsizlik

::: theorem thm:esm-sobolev (Gagliardo-Nirenberg-Sobolev eşitsizliği)
$n \ge 2$ ve $1 \le p < n$ olsun. Her $u \in W^{1,p}(\mathbb{R}^n)$, $L^{p^*}(\mathbb{R}^n)$'dedir ve şu geçerlidir:
$$ \lVert u \rVert_{L^{p^*}(\mathbb{R}^n)} \le K_{n,p} \, \lVert \nabla u \rVert_{L^p(\mathbb{R}^n)} , \qquad K_{n,p} = \frac{1}{2 \sqrt n} \cdot \frac{p (n - 1)}{n - p} . $$ {#eq:esm-sobolev}
Bu, **Gagliardo-Nirenberg-Sobolev eşitsizliği**dir (Gagliardo-Nirenberg-Sobolev inequality).
:::

::: proof
Plan: $p = 1$ ve $u \in C_c^1(\mathbb{R}^n)$ için lemma @eq:esm-lines sınırlarını birleştirir. $p > 1$ için $p = 1$ durumunu $|u|$'nun bir kuvveti için kullanırız. Sonra limit alırız.

*$p = 1$, $u \in C_c^1(\mathbb{R}^n)$ durumu.* Burada $1^* = \frac{n}{n-1}$'dir. $g_i(\hat x_i) = \frac12 \int_{\mathbb{R}} |\partial_i u| \, dx_i$ olsun. @eq:esm-lines gereğince $|u|^n \le \prod_i g_i$'dir, dolayısıyla $|u|^{n/(n-1)} \le \prod_i g_i^{1/(n-1)}$'dir. $f_i = g_i^{1/(n-1)}$ ile lemma şunu verir:
$$ \int_{\mathbb{R}^n} |u|^{n/(n-1)} \, dx \le \prod_{i=1}^n \Big( \int_{\mathbb{R}^{n-1}} g_i \, dy \Big)^{1/(n-1)} = \prod_{i=1}^n \Big( \frac12 \lVert \partial_i u \rVert_{L^1} \Big)^{1/(n-1)} . $$
Bunun $\frac{n-1}{n}$ kuvvetini alırız. Geometrik ortalama en çok aritmetik ortalamadır ve $\sum_i |\partial_i u| \le \sqrt n \, |\nabla u|$'dur. Demek ki şu geçerlidir:
$$ \lVert u \rVert_{L^{n/(n-1)}} \le \frac12 \prod_{i=1}^n \lVert \partial_i u \rVert_{L^1}^{1/n} \le \frac{1}{2n} \sum_{i=1}^n \lVert \partial_i u \rVert_{L^1} \le \frac{1}{2 \sqrt n} \, \lVert \nabla u \rVert_{L^1} . $$

*$1 < p < n$, $u \in C_c^\infty(\mathbb{R}^n)$, $u \ne 0$ durumu.* $s = \frac{p(n-1)}{n-p}$ olsun. O zaman $s > 1$'dir, dolayısıyla $|t|^s$, $C^1$ sınıfındandır ve $v = |u|^s$, $|\nabla v| = s |u|^{s-1} |\nabla u|$ ile $C_c^1(\mathbb{R}^n)$'dedir. $v$ için birinci durum ve Hölder eşitsizliği şunu verir:
$$ \Big( \int |u|^{sn/(n-1)} \, dx \Big)^{(n-1)/n} \le \frac{s}{2 \sqrt n} \int |u|^{s-1} |\nabla u| \, dx \le \frac{s}{2 \sqrt n} \Big( \int |u|^{(s-1) p'} \, dx \Big)^{1/p'} \lVert \nabla u \rVert_{L^p} . $$
$s$'yi, $|u|$'nun iki kuvveti de $p^*$ olacak biçimde seçtik. Gerçekten $\frac{sn}{n-1} = \frac{np}{n-p} = p^*$'dır. Ayrıca $s - 1 = \frac{n(p-1)}{n-p}$ ve dolayısıyla $(s - 1) p' = \frac{np}{n-p} = p^*$'dır. Eşitsizlik $\lVert u \rVert_{L^{p^*}}^s \le \frac{s}{2\sqrt n} \lVert u \rVert_{L^{p^*}}^{s-1} \lVert \nabla u \rVert_{L^p}$'dir. $0 < \lVert u \rVert_{L^{p^*}} < \infty$ olduğundan onun $s - 1$ kuvvetine bölebiliriz.

*Limitler.* $u \in W^{1,p}(\mathbb{R}^n)$ olsun ve $W^{1,p}(\mathbb{R}^n)$'de $u_j \to u$ test fonksiyonları alın (@prop:esb-local-approximation). $u_j - u_k$ için eşitsizlik, $(u_j)$'nin $L^{p^*}$'da bir Cauchy dizisi olduğunu gösterir. Bir alt dizi hemen her yerde onun $L^{p^*}$'daki limitine ve $u$'ya yakınsar, dolayısıyla iki limit aynıdır. Şimdi $u_j$ için eşitsizlikte $j \to \infty$ olsun.
:::

Akılda tutulacak hüner $|u|^s$'li adımdır. $u$'nun bir kuvveti yeni bir fonksiyondur ve onun için kolay olan eşitsizlik, $u$ için daha güçlü bir eşitsizliktir. @sec:esm-limit kısmındaki Trudinger eşitsizliği ve Bölüm 9'daki Moser yöntemi aynı fikri art arda birçok kez kullanır. Kuvvet, $p = n$'de ne olduğunu da gösterir: orada $s = \infty$'dur ve $p \to n$ için $K_{n,p}$, $\infty$'a gider.

$K_{n,p}$ sabiti açıktır, ama en iyisi değildir. $n = 3$ ve $p = 2$ için $\frac{2}{\sqrt 3} = 1.155$'tir. @sec:esm-best-constant en iyi sabiti, $0.427$'yi, bulur.

## Aradaki üsler

$L^a \cap L^b$'deki bir fonksiyon, aradaki bütün uzaylardadır. $1 \le a < q < b \le \infty$ olsun ve $0 < \theta < 1$ ile $\frac1q = \frac\theta a + \frac{1-\theta}{b}$ olsun. O zaman şu geçerlidir:
$$ \lVert u \rVert_{L^q} \le \lVert u \rVert_{L^a}^\theta \, \lVert u \rVert_{L^b}^{1-\theta} . $$ {#eq:esm-between}
$b < \infty$ için bu, terslerinin toplamı $1$ olan $\frac{a}{\theta q}$ ve $\frac{b}{(1-\theta) q}$ üsleriyle, $|u|^q = |u|^{\theta q} |u|^{(1-\theta) q}$ için Hölder eşitsizliğidir. $b = \infty$ için hemen her yerde $|u|^q \le |u|^a \, \lVert u \rVert_{L^\infty}^{q-a}$'dır.

Demek ki bütün $p \le q \le p^*$ için $W^{1,p}(\mathbb{R}^n) \subset L^q(\mathbb{R}^n)$'dir ve bunlar ölçeklemenin izin verdiği bütün üslerdir.

::: example ex:esm-h1-space (Enerji ile kütle arasında)
$n = 3$, $p = 2$ ve $q = 4$ olsun. $\frac14 = \frac\theta2 + \frac{1-\theta}{6}$'dan $\theta = \frac14$ elde ederiz. Demek ki $u \in H^1(\mathbb{R}^3)$ için şu geçerlidir:
$$ \lVert u \rVert_{L^4} \le \lVert u \rVert_{L^2}^{1/4} \lVert u \rVert_{L^6}^{3/4} \le K_{3,2}^{3/4} \, \lVert u \rVert_{L^2}^{1/4} \lVert \nabla u \rVert_{L^2}^{3/4} . $$
Düzlemde aynı kuvvetler, @eq:esb-ladyzhenskaya gereğince, $\frac12$ ve $\frac12$'dir. Navier-Stokes denklemleri için düzlemin kuvvetleri, zayıf çözümlerin biricik olduğunu ispatlamaya yetecek güçtedir, uzayın kuvvetleri ise bu ispat için fazla zayıftır.
:::

::: check chk:esm-sobolev
$p > 1$ için ispatta $\lVert u \rVert_{L^{p^*}}^{s-1}$'e böleriz. Bu sayı neden sonludur? İspat, $u = 1$ sabit fonksiyonu için nerede başarısız olurdu?
:::
