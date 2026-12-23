---
title: "Katlılık ve teğetler"
source: content/G7-algebraic-varieties/06-plane-curves/03-pcrv-multiplicity.md
source_hash: "d0445c7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En düşük dereceli kısım

$y^2 = x^3 - 3x + 2$ eğrisi $(1, 0)$ noktasını içerir. Bu noktayı orijine taşırız. $f = y^2 - x^3 + 3x - 2$ ile şunu elde ederiz:
$$ f(1 + x, y) = y^2 - (1 + x)^3 + 3(1 + x) - 2 = y^2 - 3x^2 - x^3 . $$
En düşük dereceli terimler $y^2 - 3x^2$'dir. Demek ki $\operatorname{char} k \ne 2, 3$ ise eğimleri $\pm\sqrt{3}$ olan iki teğet doğru bekleriz.

::: definition def:pcrv-multiplicity (Katlılık ve teğet doğrular)
$f \in k[x, y]$ sıfırdan farklı ve $p = (a, b) \in \mathbb{A}^2$ olsun. $f(a + x, b + y)$'nin terimlerini dereceye göre sıralayın:
$$ f(a + x, b + y) = f_m(x, y) + f_{m + 1}(x, y) + \cdots , \qquad f_m \ne 0 , $$
burada $f_j$, $0$ ya da derecesi $j$ olan bir formdur. $m_p(f) = m$ sayısı, $f = 0$ eğrisi üzerindeki $p$ için **noktanın katlılığı**dır (multiplicity of a point) ve $f_m$, $f$'nin $p$'deki *en düşük dereceli kısmıdır*. $m \ge 1$ ise $f_m$, $m$ tane $\ell_1, \dots, \ell_m$ doğrusal formunun çarpımıdır. Her $\ell_i(x - a, y - b) = 0$ doğrusu bir **eğrinin teğet doğrusu**dur (tangent line to a curve), burada $f = 0$'ın $p$'deki teğet doğrusudur. $\ell_i$'lerden bu doğruyu tanımlayanların sayısı *teğet doğrunun katlılığıdır*.

$F$, $k[x, y, z]$ içinde sıfırdan farklı bir form ve $p \in \mathbb{P}^2$ olsun. O zaman $m_p(F)$ ve $F$'nin $p$'deki teğet doğruları, $p$'yi içeren bir afin parçada $F$'nin homojenlikten çıkarılmış hâlininkilerdir.
:::

::: lean def:pcrv-multiplicity
:::

$k$ cebirsel kapalı olduğundan $f_m$'nin çarpanlara ayrılışı vardır (@prop:pvar-line-hypersurface). Tanım, sıfırdan farklı her $f$ için, katlı çarpanlar varken de geçerlidir. Ancak ve ancak $f(p) \ne 0$ ise $m_p(f) = 0$ olur. $p$ birden çok afin parçada bulunduğundan tanımın ikinci kısmı bir ispat gerektirir (@prop:pcrv-invariant).

$m_p(F) = 1$, $2$, $3$ olan bir noktaya sırasıyla *basit*, *çift katlı*, *üç katlı* nokta denir. Basit bir noktanın tek bir teğet doğrusu vardır.

::: definition def:pcrv-ordinary (Adi katlı nokta)
$m \ge 2$ olsun. $m_p(F) = m$ olan bir $p$ noktasına, $F$'nin $p$'de $m$ farklı teğet doğrusu varsa, $F$'nin bir **adi katlı nokta**sı (ordinary multiple point) denir. Adi bir çift katlı noktaya *düğüm* de denir.
:::

::: lean def:pcrv-ordinary
:::

::: example ex:pcrv-lemniscate (Lemniskat)
$\operatorname{char} k \ne 2$ ve $f = (x^2 + y^2)^2 - x^2 + y^2$ olsun. Orijindeki en düşük dereceli kısım $y^2 - x^2 = (y - x)(y + x)$'tir. Demek ki orijin, teğetleri $y = x$ ve $y = -x$ olan bir düğümdür.

$F = (x^2 + y^2)^2 - x^2z^2 + y^2z^2$'nin $z = 0$ doğrusu üzerinde $x^2 + y^2 = 0$'dır. $x = 1$ afin parçasında, $i^2 = -1$ olmak üzere, $y = i + u$ koyun. O zaman $1 + y^2 = 2iu + u^2$'dir ve en düşük dereceli kısım $-4u^2 - 2z^2$'dir. Demek ki $[1 : i : 0]$ da bir düğümdür ve aynı biçimde $[1 : -i : 0]$ da. Gerçek resim üç düğümden birini gösterir.
:::

::: example ex:pcrv-trefoil (Üç teğet)
$\operatorname{char} k \ne 2, 3$ ve $f = (x^2 + y^2)^2 + 3x^2y - y^3$ olsun. Orijindeki en düşük dereceli kısım şudur:
$$ 3x^2y - y^3 = y\,(\sqrt{3}\,x - y)(\sqrt{3}\,x + y) . $$
Orijin, teğetleri $y = 0$, $y = \sqrt{3}\,x$ ve $y = -\sqrt{3}\,x$ olan adi bir üç katlı noktadır (@fig:pcrv-trefoil).
:::

::: figure fig:pcrv-trefoil {fig=g7-pcrv-trefoil width=0.55}
$(x^2 + y^2)^2 + 3x^2y = y^3$ eğrisi ve üç katlı noktadaki üç teğet doğrusu.
:::

## Koordinatlardan bağımsızlık

::: proposition prop:pcrv-invariant (Katlılık ve koordinatlar) {lean="none: the Lean files state the multiplicity in one affine piece, but the independence of the piece and of the coordinates needs the multiplicity under linear changes of variables, which Mathlib does not have"}
$F \in S$ sıfırdan farklı bir form ve $p \in \mathbb{P}^2$ olsun.

1. $m_p(F)$ sayısı ve $p$'deki teğet doğrular, katlılıklarıyla birlikte, onları hesaplamak için kullanılan afin parçaya bağlı değildir.
2. $T$, $\mathbb{P}^2$'nin bir $A$ matrisiyle verilen bir koordinat değişikliği olsun. O zaman $m_p(F \circ A) = m_{T(p)}(F)$'dir ve $T$, $F \circ A$'nın $p$'deki teğet doğrularını, katlılıklarıyla birlikte, $F$'nin $T(p)$'deki teğet doğrularına taşır.
3. $f \in k[x, y]$ sıfırdan farklı ve orijindeki en düşük dereceli kısmı $f_m$ olsun. $X, Y \in k[[x, y]]$, sabit terimi olmayan ve $X_1, Y_1$ doğrusal kısımları doğrusal bağımsız olan kuvvet serileri olsun. O zaman $f(X, Y)$ kuvvet serisinin en düşük dereceli kısmı $f_m(X_1, Y_1)$'dir. Özel olarak $f(X, Y)$'nin mertebesi $m$'dir.
:::

::: proof
İlk iki maddeyi burada ispatlıyor, üçüncüyü @exr:pcrv-invariant alıştırmasına bırakıyoruz.

$a \in k^3$ olmak üzere $p = [a]$ olsun. $p$'nin orijin olduğu koordinatlarıyla bir afin parçayı, $0$'dan geçen ve $a \notin W$ olan bir $W \subset k^3$ düzlemi ve $W$'nin bir tabanı ile betimleriz. $w \in W$ vektörü $[a + w]$ noktasını gösterir. Homojenlikten çıkarılmış hâl, $W$ üzerindeki $w \mapsto F(a + w)$ polinom fonksiyonudur. $f_m$ bunun en düşük dereceli kısmı olsun.

$p$ için başka bir vektör, $\mu \ne 0$ olmak üzere $\mu a$'dır. $d$, $F$'nin derecesi olsun. O zaman $F(\mu a + w) = \mu^d F(a + \mu^{-1}w)$'dir, dolayısıyla $f_m$ en düşük dereceli kısmı yalnızca $\mu^{d - m}$ sabitiyle çarpılır. Katlılık ve teğet doğrular aynı kalır ve bütün afin parçalar için aynı $a$'yı kullanabiliriz.

$a \notin W'$ olan ikinci bir $W'$ düzlemi alın. $k^3 = W \oplus ka$ olduğundan her $w' \in W'$, $\varphi : W' \to W$ ve $\lambda : W' \to k$ doğrusal dönüşümleriyle $w' = \varphi(w') + \lambda(w')a$'dır. $a \notin W'$ olduğundan $\varphi$ dönüşümü birebirdir, dolayısıyla bir izomorfizmadır. O zaman $F(a + w) = \sum_{j = m}^{d} f_j(w)$'dir ve
$$ F(a + w') = F\bigl((1 + \lambda(w'))a + \varphi(w')\bigr) = \sum_{j = m}^{d} (1 + \lambda(w'))^{d - j} f_j(\varphi(w')) . $$ {#eq:pcrv-two-charts}
Son adım $F(sa + w) = \sum_j s^{d - j} f_j(w)$ eşitliğini kullanır. Bu, $F$ derecesi $d$ olan bir form olduğu için geçerlidir. @eq:pcrv-two-charts eşitliğinin sağındaki en düşük dereceli terimler $f_m(\varphi(w'))$'dür ve bu $0$ değildir. Demek ki iki parçada da katlılık $m$'dir. $f_m \circ \varphi$'nin bir $w'$ sıfırı, $a$ ve $w'$'den geçen teğet doğruya aittir. $a$ ve $\varphi(w')$ vektörleri $k^3$ içinde $a$ ve $w'$ ile aynı düzlemi gerer. Demek ki teğet doğrular, katlılıklarıyla birlikte, çakışır.

İkinci madde için, $w \mapsto F(Aa + Aw)$, $F$'nin $T(p) = [Aa]$'da $AW$ düzlemi üzerindeki fonksiyonudur. $A$'nın $W$'den $AW$'ye taşıdığı koordinatlarda bu, $F \circ A$'nın $p$'de $W$ üzerindeki fonksiyonuyla aynı polinomdur.
:::

Yerel halka, katlılığın koordinatlara bağlı olmadığının ikinci bir ispatını verir.

::: proposition prop:pcrv-local-ring (Yerel halkanın katlılığı) {lean="none: Mathlib has no Hilbert-Samuel multiplicity of a local ring, so the multiplicity e(A) has no statement there"}
$f \in k[x, y]$ sıfırdan farklı ve $f(p) = 0$ olsun. O zaman $m_p(f)$, $A = \mathcal{O}_{\mathbb{A}^2, p}/(f)$ yerel halkasının $e(A)$ katlılığıdır. $f$'nin katlı çarpanı yoksa $A$, $V(f)$ varyetesinin $p$'deki yerel halkasıdır.
:::

::: proof
$p$'yi orijine taşıyın. @prop:mrat-local-ring gereğince $\mathcal{O}_{\mathbb{A}^2, p}$, $R = k[x, y]_{(x, y)}$'dir ve birinci iddia iki değişken için @prop:hsam-plane-curve önermesidir. $f$'nin katlı çarpanı yoksa $I(V(f)) = (f)$'dir, dolayısıyla $k[V(f)] = k[x, y]/(f)$'dir ve noktada yerelleştirme $R/(f)$'yi verir.
:::

@lem:hsam-lowest-form gereğince $A$'nın ilişkili dereceli halkası $k[x, y]/(f_m)$'dir. Demek ki yerel halka teğet doğruları da bilir.

::: proposition prop:pcrv-simple (Basit ve pürüzsüz noktalar) {lean="none: Mathlib has no local ring of a plane curve at a point and no components through a point, so the equivalence of the three conditions has no statement there"}
$F$, derecesi $d$ olan bir eğri ve $p \in V(F)$ olsun. Aşağıdakiler denktir.

1. $m_p(F) = 1$.
2. $\partial F/\partial x$, $\partial F/\partial y$, $\partial F/\partial z$ türevlerinden en az biri $p$'de sıfırdan farklıdır.
3. $p$ yalnızca bir bileşenin üzerindedir, bu bileşen katlı değildir ve $p$, $V(F)$ varyetesinin pürüzsüz bir noktasıdır.
:::

::: proof
$p = [a : b : 1]$ varsayabiliriz. $f = F(x, y, 1)$ olsun. $f$'nin $p$'deki doğrusal kısmının katsayıları $\partial f/\partial x$ ve $\partial f/\partial y$'nin $(a, b)$'deki değerleridir. Bunlar $\partial F/\partial x$ ve $\partial F/\partial y$'nin $(a, b, 1)$'deki değerleridir. İkisi de $0$ ise $x\,\partial F/\partial x + y\,\partial F/\partial y + z\,\partial F/\partial z = dF$ Euler özdeşliği ve $F(p) = 0$, $p$'de $\partial F/\partial z = 0$ verir. Demek ki 1 ile 2 denktir.

Katlılıklar toplanır, $m_p(GH) = m_p(G) + m_p(H)$, çünkü en düşük dereceli kısımların çarpımı $0$ değildir (@exr:pcrv-product). Demek ki 1, ancak ve ancak bir indirgenemez $F_i$ çarpanının $p$'deki katlılığı $1$ ise, üssü $1$ ise ve başka hiçbir çarpan $p$'de sıfır olmuyorsa geçerlidir. O zaman $p$'nin yakınında $V(F)$ varyetesi $V(F_i)$'dir ve idealini $F_i$ üretir. $\dim V(F_i) = 1$ olduğundan, @def:tspc-smooth gereğince, varyete $p$'de ancak ve ancak $F_i$'nin doğrusal kısmı $0$ değilse pürüzsüzdür.
:::

$m_p(F) = 1$ ise $p$'ye *$F$ eğrisinin pürüzsüz noktası*, $m_p(F) \ge 2$ ise *tekil nokta* deriz. Bütün noktaları pürüzsüzse bir eğri *pürüzsüzdür*. Demek ki katlı bir bileşenin bütün noktaları tekildir. Pürüzsüz bir noktada teğet doğru, $V(F)$'nin @def:tspc-projective tanımındaki projektif teğet uzayıdır.

## Bir program

::: algorithm alg:pcrv-multiplicity (Katlılık ve en düşük dereceli kısım)
*Girdi:* sıfırdan farklı bir $f \in k[x, y]$'nin katsayıları ve bir $(a, b)$ noktası. *Çıktı:* $m$ katlılığı ve en düşük dereceli $f_m$ kısmı.

1. $f(a + x, b + y)$'nin katsayılarını hesaplayın.
2. $m = 0, 1, 2, \dots$ için $0 \le i \le m$ olmak üzere $x^iy^{m - i}$'nin katsayılarına bakın. Bunlardan en az birinin $0$ olmadığı ilk $m$'de durun.
:::

```go file=examples/G7/curves/curves.go region=multiplicity
g := f.Shift(a, b, p) // f(a + x, b + y)
for m := 0; ; m++ {
    low := make([]int, m+1) // low[i] is the coefficient of x^i y^(m-i)
    found := false
    for i := range low {
        low[i] = g.at(i, m-i)
        found = found || low[i] != 0
    }
    if found {
        return m, low
    }
}
```

Program $\mathbb{F}_p$ üzerinde çalışır. $\mathbb{F}_{11}$ üzerinde @ex:pcrv-trefoil örneğinin eğrisi için $m = 3$'ü ve $3x^2y - y^3$'ün katsayılarını döndürür. Burada $5^2 = 3$'tür, dolayısıyla teğet doğruların eğimleri $0$, $5$ ve $6$'dır.

::: check chk:pcrv-multiplicity
1. $\operatorname{char} k \ne 2$ iken $x^2y^2 + x^3 - xy^2$'nin orijindeki katlılığını ve teğet doğrularını bulun. Orijin adi bir üç katlı nokta mıdır?
2. Bir $L$ doğrusu ve onun üzerindeki bir $p$ noktası için $m_p(L^3)$ nedir? $L^3$ eğrisinin $p$'deki teğet doğruları hangileridir?
3. Derecesi $d$ olan bir eğrinin her noktada $m_p(F) \le d$ sağladığını gösterin. Ne zaman $m_p(F) = d$'dir?
:::
