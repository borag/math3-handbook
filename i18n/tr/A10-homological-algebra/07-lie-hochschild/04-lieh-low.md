---
title: "Düşük dereceler"
source: content/A10-homological-algebra/07-lie-hochschild/04-lieh-low.md
source_hash: "56c841d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Türetmeler

$0$ derecesinde $H^0(\mathfrak{g}, M) = M^{\mathfrak{g}}$'dir. @eq:lieh-low gereğince $1$ dereceli bir koçevrim, şu eşitliği sağlayan doğrusal bir $f\colon \mathfrak{g} \to M$ dönüşümüdür:
$$ f([x, y]) = x f(y) - y f(x) . $$ {#eq:lieh-derivation}
Bu, $\mathfrak{g}$'den $M$'ye bir *türetme*dir. Kosınırlar $x \mapsto xm$ *iç* türetmeleridir. $M = \mathfrak{g}$ için koşul $f([x, y]) = [x, f(y)] + [f(x), y]$'dir, yani bir çarpımın türevi için kuraldır ve $m \in \mathfrak{g}$, $x \mapsto [x, m]$'yi verir.

::: proposition prop:lieh-h1 (Birinci kohomoloji) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
$H^1(\mathfrak{g}, M)$, $\mathfrak{g}$'den $M$'ye türetmelerin uzayının iç türetmelere göre bölüm uzayıdır. $[\mathfrak{g}, \mathfrak{g}]$ bütün parantezlerin gerdiği uzay olsun. O zaman $H^1(\mathfrak{g}, k) = \operatorname{Hom}_k(\mathfrak{g}/[\mathfrak{g}, \mathfrak{g}], k)$'dir.
:::

::: proof
Birinci iddia @eq:lieh-low formülüdür. $M = k$ için iç türetmeler $0$'dır ve @eq:lieh-derivation, $f$'nin parantezler üzerinde $0$ olduğunu söyler.
:::

## Değişmeli genişlemeler

$\mathfrak{g}$'nin değişmeli bir $M$ Lie cebiriyle bir *genişleme*si, çekirdeği $M$ olan örten bir $p\colon \mathfrak{e} \to \mathfrak{g}$ homomorfizmasıyla birlikte bir $\mathfrak{e}$ Lie cebiridir; burada $[M, M] = 0$'dır. O zaman $\mathfrak{g}$, $M$ üzerinde şöyle etki eder:
$$ x \cdot m = [\tilde x, m] \qquad (p(\tilde x) = x) , $$ {#eq:lieh-action}
çünkü farklı bir $\tilde x$ kaldırması ötekinden $M$'nin bir elemanı kadar farklıdır. $\mathfrak{e}$'nin Jacobi özdeşliği $M$'yi bir $\mathfrak{g}$-modülü yapar. Bir $\mathfrak{e} \to \mathfrak{e}'$ homomorfizması $M$ üzerinde ve $\mathfrak{g}$ üzerinde birim dönüşüm ise iki genişleme *denk*tir. Bu homomorfizma o zaman bir izomorfizmadır. Bir $s\colon \mathfrak{g} \to \mathfrak{e}$ homomorfizması için $ps = 1$ ise genişleme *parçalanır*.

$ps = 1$ olan doğrusal bir $s\colon \mathfrak{g} \to \mathfrak{e}$ dönüşümü, yani bir *kesit* seçin. Bunun parantezi koruması gerekmez. Korumadaki eksiklik şudur:
$$ f(x, y) = [s(x), s(y)] - s([x, y]) \in M , $$ {#eq:lieh-factor}
@fig:lieh-extension içindeki resimde olduğu gibi.

::: figure fig:lieh-extension {fig=a10-lieh-extension width=0.9}
$\mathfrak{g}$ üzerinde bir şerit olarak bir genişleme. $s$ kesiti, $\mathfrak{g}$'nin her noktasının üstünde tek bir nokta seçer. $s(x)$ ile $s(y)$'nin parantezi $[x, y]$'nin üstündedir ve $f(x, y)$, onun $s([x, y])$'ye $M$ yönündeki uzaklığıdır.
:::

::: theorem thm:lieh-extensions (Değişmeli genişlemeler ve $H^2$) {lean="none: Mathlib has no bijection between the extensions of Lie algebras and the second cohomology"}
$M$ bir $\mathfrak{g}$-modülü olsun. $\mathfrak{e} \mapsto [f]$ dönüşümü, $\mathfrak{g}$'nin $M$ ile, @eq:lieh-action etkisi verilen etkiye eşit olan genişlemelerinin denklik sınıflarından $H^2(\mathfrak{g}, M)$'ye birebir örten bir dönüşümdür. Bir genişleme ancak ve ancak sınıfı $0$ ise parçalanır.
:::

::: proof
Alterne bir $f \in C^2(\mathfrak{g}, M)$ dönüşümü için $M \oplus \mathfrak{g}$ üzerinde şu parantezi tanımlayın:
$$ [(m, x), (n, y)] = (x n - y m + f(x, y), \, [x, y]) . $$ {#eq:lieh-bracket}
Bu, çift doğrusaldır ve bir elemanın kendisiyle parantezi $0$'dır. Jacobi özdeşliği için $(m, x)$, $(n, y)$, $(l, z)$'yi alın. $M$ bir modül olduğundan, $m, n, l$'li kısım $0$ verir. $M$'de geriye kalan şudur:
$$ \sum_{\text{devirli}} \big(f([x, y], z) - z f(x, y)\big) = -(df)(x, y, z) , $$
burada toplam, $x, y, z$'nin devirli permütasyonları üzerinden alınır. Demek ki @eq:lieh-bracket ancak ve ancak $df = 0$ ise bir $\mathfrak{e}_f$ Lie cebiridir ve o zaman verilen etkiyle bir genişlemedir.

$\mathfrak{e}$, $s$ kesiti olan bir genişleme olsun. $(m, x) \mapsto m + s(x)$ dönüşümü $M \oplus \mathfrak{g} \to \mathfrak{e}$ biçiminde doğrusal ve birebir örtendir ve @eq:lieh-action ile @eq:lieh-factor gereğince @eq:lieh-bracket parantezini $\mathfrak{e}$'nin parantezine dönüştürür. Demek ki $df = 0$'dır ve $\mathfrak{e}$, $\mathfrak{e}_f$'ye denktir. Bütün öteki kesitler, $h\colon \mathfrak{g} \to M$ doğrusal bir dönüşüm olmak üzere $s' = s + h$'dir ve
$$ f'(x, y) = f(x, y) + x h(y) - y h(x) - h([x, y]) = (f + dh)(x, y) . $$
Demek ki $[f]$ sınıfı $s$'ye bağlı değildir. Bir $\varphi\colon \mathfrak{e} \to \mathfrak{e}'$ denkliği bir $s$ kesitini, aynı $f$'yi veren $\varphi s$ kesitine taşır, dolayısıyla denk genişlemelerin sınıfı aynıdır. $f' = f + dh$ ise $\mathfrak{e}$'nin $s + h$ kesiti ile $\mathfrak{e}'$'nün $s'$ kesitinin koçevrimi aynı $f'$'dür, dolayısıyla $\mathfrak{e}$ ve $\mathfrak{e}'$'nün ikisi de $\mathfrak{e}_{f'}$'ye denktir. Son olarak, $\mathfrak{e}$ ancak ve ancak bir kesitinin koçevrimi $0$ ise parçalanır.
:::

::: example ex:lieh-heisenberg (Heisenberg cebiri, iki kez)
$x^\ast, y^\ast, z^\ast$, $\mathfrak{h}$ Heisenberg cebirinin dual tabanı olsun ve $x^\ast y^\ast$ ile, $(x, y)$'deki değeri $1$, $(x, z)$ ve $(y, z)$'deki değeri $0$ olan alterne dönüşümü gösterin.

*Bir genişleme olarak.* Tabanı $x, y$ olan değişmeli $k^2$ cebiri ve aşikâr $k$ modülü için bütün diferansiyeller $0$'dır. $x^\ast y^\ast$ koçevrimi $k \oplus k^2$ üzerinde $[x, y] = z$ parantezini verir; burada $z = (1, 0)$'dır. Demek ki $\mathfrak{h}$, $k^2$'nin $k$ ile bu sınıftaki genişlemesidir. Parçalanmaz.

*Kendi kohomolojisi.* @eq:lieh-low gereğince $dx^\ast = dy^\ast = 0$ ve $dz^\ast = -x^\ast y^\ast$'dır. $f \in C^2(\mathfrak{h}, k)$ için $(df)(x, y, z) = -f(z, z) = 0$'dır. Demek ki $H^0, \dots, H^3$'ün boyutları her karakteristikte $1, 2, 2, 1$'dir ve sınıfları @fig:lieh-heisenberg içindedir.
:::

::: figure fig:lieh-heisenberg {fig=a10-lieh-heisenberg width=0.9}
Heisenberg cebirinin $k$'de değerli kozincirleri. $0$ olmayan yalnız bir diferansiyel vardır; o, $z^\ast$'ı $-x^\ast y^\ast$'a götürür. Bu iki kozincir düşer ve renkli olanlar kohomolojinin bir tabanıdır.
:::

::: check chk:lieh-low
1. $\mathfrak{h}$'den $\mathfrak{h}$'ye iç türetme olmayan bir türetme bulun.
2. $\mathfrak{b}$'nin aşikâr $k$ modülüyle her genişlemesi parçalanır mı?
3. $\mathfrak{g}$'nin boyutu $1$ olsun. $\mathfrak{g}$'nin her genişlemesinin parçalandığını gösterin. $H^1(\mathfrak{g}, M)$ nedir?
:::
