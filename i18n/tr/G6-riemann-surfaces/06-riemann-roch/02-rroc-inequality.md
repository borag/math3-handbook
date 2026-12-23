---
title: "Riemann eşitsizliği"
source: content/G6-riemann-surfaces/06-riemann-roch/02-rroc-inequality.md
source_hash: "d992b23d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 4.7, fonksiyonları diferansiyelleri sayarak buldu. Bu sayımı yineliyor ve neyin yitirildiğinin kaydını tutuyoruz.

## Rezidüleri sıfır olan diferansiyeller

$D = \sum_{i} n_i \, p_i$, farklı $p_i$ noktaları ve $n_i \geq 1$ ile, $X$ üzerinde efektif bir bölen olsun. $W(D)$, $X$ üzerindeki, $p_i$'lerin dışında holomorf olan ve her $p_i$'de iki koşulu sağlayan $\sigma$ meromorf diferansiyellerinin kümesi olsun. Rezidü $0$'dır ve $\sigma$'nın kutbu yoktur ya da mertebesi en çok $n_i + 1$ olan bir kutbu vardır. $0$ diferansiyeli $W(D)$'ye aittir. $D = 0$ için bu küme $\Omega(X)$'tir. $f \in L(D)$ ise $df \in W(D)$'dir, çünkü $z^{-n}$'nin türevi $-n z^{-n - 1}$'dir ve tam bir diferansiyelin rezidüsü yoktur.

Her $\sigma \in W(D)$'nin $H^1(X; \mathbb{C})$'de bir sınıfı vardır. @eq:hodg-smooth-representative içindeki gibi, $G_i$, $\sigma$'nın $p_i$ yakınındaki bir ilkeli ve $\chi_i$, $p_i$ yakınında $1$ olan bir kesme fonksiyonu olsun. O zaman $\tilde\sigma = \sigma - \sum_i d(\chi_i G_i)$, $X$ üzerinde pürüzsüz ve kapalıdır ve $[\tilde\sigma]$ sınıfı yalnızca $\sigma$'ya bağlıdır. Periyotları, $\sigma$'nın $p_i$'lerden geçmeyen çevrimler boyunca integralleridir.

::: lemma lem:rroc-second-kind (Diferansiyelleri saymak) {lean="none: the proof needs differentials with given singularities and the count of harmonic differentials, which Mathlib does not have"}
$D \geq 0$ olsun.

1. $\dim W(D) = \deg D + g$.
2. $d \colon L(D) \to W(D)$ dönüşümü, çekirdeği $\mathbb{C}$ olan doğrusal bir dönüşümdür ve görüntüsü, $W(D) \to H^1(X; \mathbb{C})$, $\sigma \mapsto [\tilde\sigma]$ dönüşümünün çekirdeğidir.
:::

::: proof
1. $1 \leq m \leq n_i$ için $\sigma_{i, m}$, biricik kutbu $p_i$ olan ve $p_i$ merkezli bir $z_i$ haritasında esas kısmı $dz_i/z_i^{m + 1}$ olan bir diferansiyel olsun (@thm:hodg-singularities). $\sigma \in W(D)$ olsun. $p_i$'deki esas kısmı, rezidü $0$ olduğundan, $1 \leq m \leq n_i$ olan $dz_i/z_i^{m + 1}$'lerin bir bileşimidir. Demek ki $c_{i, m}$ sayılarının yalnız bir seçimi için $\sigma - \sum c_{i, m} \sigma_{i, m}$, $X$ üzerinde holomorftur. O hâlde $\deg D$ tane $\sigma_{i, m}$ diferansiyeli, $\Omega(X)$'in bir tabanıyla birlikte $W(D)$'nin bir tabanını oluşturur. Şimdi @thm:hodg-dimension gereğince $\dim \Omega(X) = g$'dir.
2. $d$'nin çekirdeği sabitlerden oluşur. $f \in L(D)$ ile $\sigma = df$ ise $p_i$ yakınında $G_i = f$ alabiliriz. O zaman $\tilde\sigma = d(f - \sum_i \chi_i G_i)$'dir ve parantez içindeki fonksiyon, her $p_i$ yakınında $0$ olduğundan $X$ üzerinde pürüzsüzdür. Demek ki $[\tilde\sigma] = 0$'dır. Tersine, $[\tilde\sigma] = 0$ ise, @thm:hodg-functions-exist teoreminin ispatındaki son adım gereğince, bir $f \in L(D)$ ile $\sigma = df$'dir.
:::

::: theorem thm:rroc-riemann-inequality (Riemann eşitsizliği) {lean="none: the proof needs the meromorphic functions that the Hodge decomposition gives, and the genus, and Mathlib has neither"}
$D$, cinsi $g$ olan kompakt bir $X$ Riemann yüzeyi üzerinde efektif bir bölen olsun. O zaman **Riemann eşitsizliği** (Riemann's inequality)
$$ l(D) \geq \deg D + 1 - g $$ {#eq:rroc-riemann-inequality}
geçerlidir. Daha kesin olarak, $r(D)$, $W(D) \to H^1(X; \mathbb{C})$ dönüşümünün rankı ise
$$ l(D) = \deg D + 1 - g + (2g - r(D)) . $$ {#eq:rroc-inequality-rank}
:::

::: proof
@lem:rroc-second-kind lemmasının 2. maddesi gereğince $l(D) - 1$, $W(D)$'den çıkan doğrusal bir dönüşümün çekirdeğinin boyutudur. 1. madde gereğince bu boyut $\deg D + g - r(D)$'dir. Bu, @eq:rroc-inequality-rank eşitliğidir. @thm:hodg-dimension gereğince $\dim H^1(X; \mathbb{C}) = 2g$'dir, dolayısıyla $r(D) \leq 2g$ olur.
:::

İspat $D \geq 0$ olmasını gerektirir, çünkü $W(D)$ yalnızca o zaman tanımlandı. Eşitsizlik her bölen için geçerlidir ve Kısım 6.3 bunu ispatlar. O zamana kadar onu yalnızca efektif bölenler için kullanacağız.

::: example ex:rroc-torus-rank (Bir simit üzerinde rank)
$X = \mathbb{C}/\Lambda$ ve $D = n [0]$ olsun. $W(0)$ uzayını $dz$ gerer; $dz$'nin periyotları $\Lambda$'nın elemanlarıdır ve bunların en az biri $0$'dan farklıdır. Demek ki $r(0) = 1$'dir ve @eq:rroc-inequality-rank, $l(0) = 0 + 1 - 1 + (2 - 1) = 1$ verir. $n \geq 1$ için $W(n [0])$ uzayının tabanı $dz, \wp \, dz, \wp' \, dz, \dots, \wp^{(n - 1)} \, dz$'dir. $k \geq 1$ olan $\wp^{(k)} \, dz = d \wp^{(k - 1)}$ diferansiyellerinin sınıfı $0$'dır. $(a, b) \neq (0, 0)$ olan hiçbir $a \, dz + b \wp \, dz$ bileşimi tam değildir, çünkü ilkeli, yalnız bir basit kutbu olan bir fonksiyon ya da kutbu olmayan, sabit olmayan bir fonksiyon olurdu. Demek ki $n \geq 1$ için $r(n [0]) = 2$ ve $l(n [0]) = n$'dir.
:::

## Fazlalık hiç büyümez

$D \leq E$ efektif ise $W(D) \subseteq W(E)$'dir, dolayısıyla $r(D) \leq r(E)$ olur. Demek ki @eq:rroc-excess ile verilen $2g - r(D)$ fazlalığı, noktalar eklendiğinde hiç büyümez. Bir $p$ noktası için
$$ l(n p) - (n + 1 - g) , \qquad n = 0, 1, 2, \dots $$
sayıları, hiç artmayan ve hiç negatif olmayan bir tam sayı dizisi oluşturur. Dizi $l(0) - (1 - g) = g$ ile başlar, dolayısıyla büyük $n$ için sabittir. Kısım 6.1'in tablolarında son değer $0$'dır, yani büyük $n$ için $l(np) = n + 1 - g$'dir. Buna denk olarak, büyük $n$ için $W(n p)$'deki diferansiyellerin periyotları bütün mümkün değerleri alır. Bunun her yüzey üzerinde geçerli olduğunu henüz bilmiyoruz. Bu, @prop:rroc-large-degree önermesinin gösterdiği gibi, Riemann-Roch teoreminden çıkar ve $n \geq 2g - 1$ yeterlidir.

::: check chk:rroc-inequality
1. $y^2 = x^5 - 1$ üzerinde, $n = 0, 1, 2, 3, 4$ için $r(n \infty)$'u bulmak üzere Kısım 6.1'in tablosunu kullanın.
2. $g \geq 1$ ve $p \in X$ olsun. $r(p) = r(0) + 1$ olduğunu gösterin. @cor:brc-simple-pole gereğince $l(p) = 1$ olduğunu kullanın.
3. $\mathbb{P}^1$ üzerinde $D = 2 [0]$ için $W(D)$'yi bulun ve @lem:rroc-second-kind lemmasının 1. maddesini kontrol edin.
:::
