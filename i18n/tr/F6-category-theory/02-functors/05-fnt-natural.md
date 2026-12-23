---
title: Doğal dönüşümler
source: content/F6-category-theory/02-functors/05-fnt-natural.md
source_hash: "0acad644"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kaynakları ve hedefleri aynı olan iki funktör, nesne nesne karşılaştırılabilir. Doğal dönüşüm, her morfizmayla değişmeli olan böyle bir karşılaştırmadır. A2'nin bir uzaydan ikinci dualine giden dönüşüm için kullandığı “doğal” sözcüğünü kesinleştirir.

## Tanım

::: definition def:fnt-natural (Doğal dönüşüm)
$F, G \colon \mathcal{C} \to \mathcal{D}$ birer funktör olsun. Bir **doğal dönüşüm** (natural transformation) $\alpha \colon F \Rightarrow G$, $\mathcal{C}$'nin her $X$ nesnesine $\mathcal{D}$'nin bir $\alpha_X \colon F(X) \to G(X)$ morfizmasını karşılık getirir. Bu karşılık getirme, $\mathcal{C}$'nin her $f \colon X \to Y$ morfizması için şu eşitliği sağlamalıdır:
$$ G(f) \circ \alpha_X = \alpha_Y \circ F(f) . $$
$\alpha_X$ morfizması, $\alpha$'nın $X$'teki bileşenidir. Bu eşitlik, $f$'nin doğallık karesidir.
:::

::: lean def:fnt-natural
:::

@fig:fnt-naturality içindeki resmin sol yarısı kareyi çizer. Önce sağa sonra aşağı gitmek ya da önce aşağı sonra sağa gitmek aynı $F(X) \to G(Y)$ morfizmasını verir. Bileşenler her seferinde tek bir nesne için seçilir ve kareler bu seçimleri birbirine bağlar.

::: figure fig:fnt-naturality {fig=f6-fnt-naturality width=0.9}
Solda: $\alpha \colon F \Rightarrow G$ için bir $f \colon X \to Y$ morfizmasının doğallık karesi. Sağda: $\mathsf{Set}$'in birim funktöründen kuvvet kümesi funktörüne giden $\eta_X \colon X \to \mathcal{P}(X)$, $x \mapsto \{x\}$ tek elemanlı küme dönüşümü için kare. İki yol da $x$'i $\{f(x)\}$'e gönderir. Program, en çok üç elemanlı kümeler arasındaki her dönüşüm için kareyi kontrol eder.
:::

Resmin sağ yarısı ilk örnektir. $\eta_X \colon X \to \mathcal{P}(X)$ tek elemanlı küme dönüşümleri bir $\eta \colon 1_{\mathsf{Set}} \Rightarrow \mathcal{P}$ doğal dönüşümü oluşturur, çünkü $\mathcal{P}(f)(\{x\}) = \{f(x)\} = \eta_Y(f(x))$. İkinci örnek grup teorisinden gelir.

::: proposition prop:fnt-abelianization-natural (Bölüm dönüşümü doğaldır)
$q_G \colon G \to G/G'$ bölüm dönüşümleri, $\mathsf{Grp}$'nin birim funktöründen, @ex:fnt-functors içindeki ve $\mathsf{Grp}$'ye giden bir funktör olarak görülen $G \mapsto G/G'$ funktörüne bir doğal dönüşüm oluşturur.
:::

::: proof
$f \colon G \to H$ bir homomorfizma ve $\bar f$ onun doğurduğu $gG' \mapsto f(g)H'$ dönüşümü olsun. O zaman her $g \in G$ için $\bar f(q_G(g)) = f(g) H' = q_H(f(g))$ olur.
:::

::: lean prop:fnt-abelianization-natural
:::

Doğallık güçlü bir koşuldur. $\mathsf{B}G$'nin birim funktöründen kendisine giden doğal dönüşümler, her $g$ için $g a = a g$ olan $a \in G$ elemanlarıdır. Yani $G$'nin merkezini oluştururlar. $S_3$ için tek bir tane vardır, o da birimdir. Dönüşüm ailelerinin çoğu doğal değildir.

## İkinci dual

A2, $E_V \colon V \to V^{**}$, $E_V(v)(\varphi) = \varphi(v)$ değerlendirme dönüşümünü tanımladı ve $V$ sonlu boyutlu olduğunda bunun bir izomorfizma olduğunu ispatladı (A2, @thm:dual-double-dual). İkinci dual, kovaryant bir $\mathsf{Vect}_K \to \mathsf{Vect}_K$ funktörüdür: dual uzay funktörünün iki kez uygulanmasıdır ve $T$'yi $T'' = (T')'$'ye gönderir.

::: theorem thm:fnt-double-dual (İkinci dual doğaldır)
$E_V$ dönüşümleri, $\mathsf{Vect}_K$'nin birim funktöründen ikinci dual funktörüne bir $E$ doğal dönüşümü oluşturur. Sonlu boyutlu uzaylarda her $E_V$ bir izomorfizmadır.
:::

::: proof
$T \colon V \to W$ doğrusal, $v \in V$ ve $\varphi \in W^{*}$ olsun. O zaman şu eşitlik geçerlidir:
$$ T''(E_V(v))(\varphi) = E_V(v)(T'(\varphi)) = (\varphi \circ T)(v) = \varphi(T v) = E_W(T v)(\varphi) . $$
Yani $T'' \circ E_V = E_W \circ T$. İkinci iddia A2'deki teoremdir.
:::

::: lean thm:fnt-double-dual
:::

@fig:fnt-double-dual, bir $\mathbb{Q}^2 \to \mathbb{Q}^3$ dönüşümü için kareyi çizer. Program kareyi vektörler ve fonksiyoneller üzerinde kontrol eder.

::: figure fig:fnt-double-dual {fig=f6-fnt-double-dual width=0.6}
$A \colon \mathbb{Q}^2 \to \mathbb{Q}^3$ doğrusal dönüşümü için $A'' \circ E_V = E_W \circ A$ karesi. Program, test vektörleri $v$ ve $\mathbb{Q}^3$ üzerindeki bir fonksiyonel ızgarası $\varphi$ için iki yolun da aynı $\varphi(Av)$ sayısını verdiğini kontrol eder.
:::

Sonlu boyutlu bir uzay kendi dualine de izomorftur ama hiçbir izomorfizma seçimi doğal değildir. $V$'yi $V^{*}$ ile karşılaştırmak için her birinden bir funktör gerekir ve $V \mapsto V^{*}$ kontravaryanttır. İzomorfizmalar üzerinde kovaryant bir biçim vardır: $T \colon V \to W$'yi $(T')^{-1} \colon V^{*} \to W^{*}$'ye gönderin. O zaman doğal bir $\theta_V \colon V \to V^{*}$ ailesi, her $T \colon V \to W$ izomorfizması için $\theta_W \circ T = (T')^{-1} \circ \theta_V$ eşitliğini, yani $T' \circ \theta_W \circ T = \theta_V$ eşitliğini sağlamalıdır.

::: theorem thm:fnt-no-natural-dual (Duale doğal izomorfizma yoktur)
$\mathcal{V}$, $\mathbb{Q}$ üzerindeki sonlu boyutlu vektör uzaylarının ve izomorfizmalarının kategorisi olsun. $T' \circ \theta_W \circ T = \theta_V$ eşitliğini $\mathcal{V}$'nin her $T \colon V \to W$ izomorfizması için sağlayan bir $\theta_V \colon V \to V^{*}$ izomorfizma ailesi yoktur.
:::

::: proof
Böyle bir ailenin var olduğunu varsayalım. $V = W = \mathbb{Q}$ ve $T(x) = 2x$ alın. $\psi \in V^{*}$ için $T'(\psi) = \psi \circ T = 2\psi$ olur. Yani $v \in V$ için şu eşitlik geçerlidir:
$$ T'(\theta_V(T v)) = 2\, \theta_V(2v) = 4\, \theta_V(v) . $$
Doğallık $4\, \theta_V(v) = \theta_V(v)$ verir, yani her $v$ için $\theta_V(v) = 0$ olur. O zaman $\theta_V$ bir izomorfizma değildir, bu bir çelişkidir.
:::

::: lean thm:fnt-no-natural-dual
:::

İspat tek bir uzay ve tek bir skaler kullanır. $B(v, w) = \theta_V(v)(w)$ çift doğrusal formu cinsinden doğallık, her $T$ izomorfizması için $B(Tv, Tw) = B(v, w)$ demektir ve $2$ skaleri $B$'yi $4$ ile çarpar. Bu, A2'deki $V \to V^{*}$ dönüşümünün “tabana bağlı olduğu” sözünün kesin biçimidir.

## Determinant

$n \ge 1$ olsun. Genel doğrusal grup bir $\mathrm{GL}_n \colon \mathsf{CRing} \to \mathsf{Grp}$ funktörü verir. Bu funktör $R$'yi, $R$ üzerindeki tersi olan $n \times n$ matrislerin $\mathrm{GL}_n(R)$ grubuna gönderir. Bir halka homomorfizması $f$'yi ise $f$'yi her elemana uygulayan dönüşüme gönderir. Tersinir elemanlar grubu bir $\mathsf{CRing} \to \mathsf{Grp}$, $R \mapsto R^{\times}$ funktörü verir ve $f$, tersinir elemanlara kısıtlamasına gider.

::: proposition prop:fnt-determinant (Determinant doğaldır)
$\det_R \colon \mathrm{GL}_n(R) \to R^{\times}$ dönüşümleri, $\mathrm{GL}_n$ funktöründen tersinir elemanlar funktörüne bir doğal dönüşüm oluşturur.
:::

::: proof
Her $\det_R$, $\det(AB) = \det A \det B$ olduğundan bir grup homomorfizmasıdır ve $\det A \det A^{-1} = 1$ olduğundan değerlerini $R^{\times}$ içinde alır. Determinant, elemanların tam sayı katsayılı bir polinomudur, yani A1'deki permütasyonlar üzerinden toplamdır. Bir halka homomorfizması $f$ toplamları, çarpımları ve tam sayıları korur. Yani $f(\det A) = \det f(A)$ olur. Burada $f(A)$, $f$'yi elemanlara uygular.
:::

::: lean prop:fnt-determinant
:::

@fig:fnt-determinant, $f \colon \mathbb{Z} \to \mathbb{Z}/5$ için kareyi çizer.

::: figure fig:fnt-determinant {fig=f6-fnt-determinant width=0.6}
$f \colon \mathbb{Z} \to \mathbb{Z}/5$ indirgemesi için $\det \circ \mathrm{GL}_2(f) = f^{\times} \circ \det$ determinant karesi. Elemanları indirgeyip sonra determinantı almak, determinantı alıp sonra indirgemekle $\mathbb{Z}/5$'in aynı tersinir elemanını verir. Program bunu, $\mathrm{GL}_2(\mathbb{Z})$'nin, elemanları $-3$'ten $3$'e kadar olan her matrisi için kontrol eder.
:::

## Doğal izomorfizmalar

::: definition def:fnt-natural-iso (Doğal izomorfizma)
Her $\alpha_X$ bileşeni bir izomorfizma olduğunda, $\alpha \colon F \Rightarrow G$ doğal dönüşümüne **doğal izomorfizma** (natural isomorphism) denir. O zaman $F \cong G$ yazarız.
:::

::: lean def:fnt-natural-iso
:::

İkinci dual dönüşümü, sonlu boyutlu uzaylarda bir doğal izomorfizmadır. Bir izomorfizma testi her seferinde tek bir nesne için yapılır ve terslerin doğal olması için ek bir iş gerekmez.

::: theorem thm:fnt-componentwise-iso (Doğal izomorfizmaların tersleri)
$\alpha \colon F \Rightarrow G$ bir doğal dönüşüm olsun. O zaman $\alpha$, ancak ve ancak her $X$ için $\beta_X \circ \alpha_X = 1_{F(X)}$ ve $\alpha_X \circ \beta_X = 1_{G(X)}$ olan bir $\beta \colon G \Rightarrow F$ doğal dönüşümü varsa bir doğal izomorfizmadır.
:::

::: proof
Böyle bir $\beta$ varsa her $\alpha_X$'in tersi $\beta_X$'tir. Tersine, her $\alpha_X$ bir izomorfizma olsun ve $\beta_X = \alpha_X^{-1}$ alın. $f \colon X \to Y$ için $G(f) \circ \alpha_X = \alpha_Y \circ F(f)$ karesinin soldan $\alpha_Y^{-1}$ ile, sağdan $\alpha_X^{-1}$ ile bileşkesini alın. Bu $\alpha_Y^{-1} \circ G(f) = F(f) \circ \alpha_X^{-1}$ verir ve bu, $\beta$'nın doğallık karesidir.
:::

::: lean thm:fnt-componentwise-iso
:::

## Doğal dönüşümleri listelemek

Sonlu kategorilerin funktörleri arasındaki doğal dönüşümler listelenebilir. Her nesne için sonlu $\mathcal{D}(F(x), G(x))$ hom-kümesinden bir bileşen seçin ve her karenin değişmeli olduğu seçimleri tutun.

::: algorithm alg:fnt-natural (F'den G'ye doğal dönüşümleri listeleyin)
1. her $x$ nesnesi için bir tane olmak üzere $a_x \in \mathcal{D}(F(x), G(x))$ seçimlerinin her biri için
2. | her $f \colon x \to y$ için $G(f) \circ a_x = a_y \circ F(f)$ ise $(a_x)$ çıktısını verin
:::

::: lean alg:fnt-natural
:::

```go file=examples/F6/functors/functors.go region=natural
var out [][]int
a := make([]int, C.Objects)
var choose func(x int)
choose = func(x int) {
    if x == C.Objects {
        for f := range C.Src {
            s, t := C.Src[f], C.Tgt[f]
            if D.Comp[G.Mor[f]][a[s]] != D.Comp[a[t]][F.Mor[f]] {
                return // the naturality square of f does not commute
            }
        }
        out = append(out, append([]int{}, a...))
        return
    }
    for _, m := range D.Hom(F.Ob[x], G.Ob[x]) {
        a[x] = m
        choose(x + 1)
    }
}
choose(0)
```

Arama her seçimi dener, bu yüzden süresi hom-kümelerinin büyüklüklerinin çarpımıdır. `TestCenterAsNaturalTransformations` testi, $\mathsf{B}G$'nin birim funktöründen kendisine giden doğal dönüşümleri listeler: $S_3$ için $1$, $\mathbb{Z}/4$ için $4$ tane vardır. Bunlar merkezlerin mertebeleridir. `SetNats` fonksiyonu, bileşenin sonlu kümelerin bir dönüşümü olduğu, sonlu kümelere giden iki funktör arasındaki doğal dönüşümleri sayar.

::: check chk:fnt-natural
1. $f \colon \{1, 2\} \to \{a\}$ dönüşümü ve $1$ elemanı için $\eta \colon 1_{\mathsf{Set}} \Rightarrow \mathcal{P}$ doğal dönüşümünün doğallık karesini yazın.
2. $X \to X$ birim dönüşümlerinin ailesi, $1_{\mathsf{Set}}$'den kendisine bir doğal dönüşüm müdür? $X \to \{\ast\}$ dönüşümlerinin ailesi, $1_{\mathsf{Set}}$'den değeri $\{\ast\}$ olan sabit funktöre bir doğal dönüşüm müdür?
3. Satırları $(2, 1)$ ve $(1, 1)$ olan matris ve $f \colon \mathbb{Z} \to \mathbb{Z}/5$ için determinant karesinin iki yolunu da hesaplayın.
:::
