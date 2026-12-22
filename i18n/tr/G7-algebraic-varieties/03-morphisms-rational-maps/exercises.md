---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/exercises.md
source_hash: "84084672"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta her zaman olduğu gibi, $k$ cebirsel kapalı bir cisimdir.

::: exercise exr:mrat-conic {level=1}
$[s : t] \mapsto [s^2 : st : t^2]$'nin, her karakteristikte, $\mathbb{P}^1$'den $\mathbb{P}^2$ içindeki $xz = y^2$ koniğine bir izomorfizma olduğunu gösterin. Tersini iki formülle yazın. Bunlardan biri tersi koniğin tamamı üzerinde tanımlar mı?
:::

::: exercise exr:mrat-cusp-domain {level=1}
$Y = V(y^2 - x^3) \subseteq \mathbb{A}^2$ olsun. $Y$ üzerindeki $y/x$ rasyonel fonksiyonunun tanım bölgesini bulun. $(y/x)^2$ daha çok noktada mı tanımlıdır?
:::

::: exercise exr:mrat-segre-image {level=1}
$\sigma$, $\mathbb{P}^1 \times \mathbb{P}^1$'in $\mathbb{P}^3$'e, görüntüsü $xw = yz$ olan Segre gömmesi olsun. $\{ [1 : 2] \} \times \mathbb{P}^1$'in, $\mathbb{P}^1 \times \{ [1 : 2] \}$'nin ve köşegenin görüntülerinin denklemlerini bulun. Bunlardan hangileri bir doğrudur?
:::

::: exercise exr:mrat-node-inverse {level=1}
$\varphi(t) = (t^2 - 1, t^3 - t)$ dönüşümü $\mathbb{A}^1$'den $C = V(y^2 - x^3 - x^2)$ düğümlü kübiğine gider. $\varphi$'nin tersi olan bir $C \dashrightarrow \mathbb{A}^1$ rasyonel dönüşümü bulun. $\operatorname{char} k \ne 2$ olsun. Bu tersin $(0, 0)$'da tanımlı olmadığını gösterin.
:::

::: exercise exr:mrat-line-minus-point {level=2}
$\mathbb{A}^1 \setminus \{ 0 \}$'ın afin olduğunu ve $\mathbb{A}^1$'e izomorf olmadığını ispatlayın. Sonra $\mathbb{A}^1 \setminus \{ 0 \}$'dan kendisine bütün izomorfizmaları bulun.
:::

::: exercise exr:mrat-line-to-affine {level=2}
Bu alıştırmada @thm:mrat-complete teoremini kullanmayın.

1. $\mathbb{P}^1$ üzerindeki her regüler fonksiyonun sabit olduğunu ispatlayın. Bunun iki standart afin parçaya kısıtlamalarını kullanın.
2. $\mathbb{P}^1$'den bir afin varyeteye giden her morfizmanın sabit olduğu sonucunu çıkarın.
3. $\mathbb{P}^n$'den bir afin varyeteye giden her morfizmanın sabit olduğunu ispatlayın.
:::

::: exercise exr:mrat-graph {level=2}
@prop:mrat-graph önermesini ispatlayın.
:::

::: exercise exr:mrat-cremona-line {level=2}
$\kappa$ kuadratik Cremona dönüşümü ve $L$, $\mathbb{P}^2$ içindeki $ax + by + cz = 0$ doğrusu olsun. $L \cap \operatorname{dom} \kappa$'nın görüntüsünü ve bunun kapanışını şu durumlarda bulun: $abc \ne 0$; $a, b, c$'den yalnız biri $0$; bunlardan yalnız ikisi $0$. Hangi doğruların görüntüsünün kapanışı bir doğrudur?
:::

::: exercise exr:mrat-complement {level=2}
$F$, $S = k[x_0, \dots, x_n]$ içinde derecesi $d \ge 1$ olan sıfırdan farklı bir form ve $X = \mathbb{P}^n \setminus V(F)$ olsun.

1. $n = 2$ ve $F = xy - z^2$ olsun. @eq:mrat-hyperplane-section gereğince $\nu_2$, $X$'i $\mathbb{P}^5 \setminus H_F \cong \mathbb{A}^5$'in kapalı bir alt kümesine götürür. Bu $\mathbb{A}^5$ üzerinde koordinatlar seçin, bunları $X$ üzerinde fonksiyonlar olarak yazın ve kapalı alt kümenin denklemlerini bulun.
2. $X$ üzerindeki regüler fonksiyonların, $m \ge 0$ ve $G$, derecesi $md$ olan bir form olmak üzere $G/F^m$ oranları olduğunu ispatlayın.
3. $n \ge 1$ ve $F = x_0x_1$ olsun. $X$'in $\mathbb{A}^n$'ye izomorf olmadığını ispatlayın.
:::

::: exercise exr:mrat-quadric-plane {level=3}
1. $F, G \in k[x, y, z]$, dereceleri $m, n \ge 1$ olan formlar olsun. $V(F, G) \subseteq \mathbb{P}^2$'nin boş olmadığını ispatlayın. İpucu: boş olduğunu varsayın ve büyük $d$ için $(F, G)$ idealinin $d$ dereceli kısmının boyutunu kestirin.
2. $\mathbb{P}^1 \times \mathbb{P}^1$ ile $\mathbb{P}^2$'nin birasyonel olduğunu ispatlayın.
3. $\mathbb{P}^1 \times \mathbb{P}^1$ ile $\mathbb{P}^2$'nin izomorf olmadığını ispatlayın.
:::

::: exercise exr:mrat-to-affine {level=3}
@prop:mrat-to-affine önermesini ispatlayın.
:::

::: exercise exr:mrat-curve-extend {level=3}
1. $X \subseteq \mathbb{P}^m$ projektif bir varyete olsun. Her $\mathbb{P}^1 \dashrightarrow X$ rasyonel dönüşümünün bir morfizma olduğunu, yani tanım bölgesinin $\mathbb{P}^1$ olduğunu ispatlayın.
2. $\mathbb{P}^1$'in yerinde $\mathbb{P}^2$ olduğunda ve $X$'in yerinde $\mathbb{A}^1$ olduğunda bunun yanlış olduğunu gösterin.
:::

::: exercise exr:mrat-pgl2 {level=3}
$\mathbb{P}^1$'den kendisine her izomorfizmanın, $ae - bc \ne 0$ olmak üzere $[s : t] \mapsto [as + bt : cs + et]$ biçiminde olduğunu ispatlayın. @exr:mrat-pgln alıştırmasını kullanmayın.
:::

::: exercise exr:mrat-resultant {level=3}
$m, n \ge 1$ olsun. $F = \sum a_is^{m - i}t^i$ ve $G = \sum b_js^{n - j}t^j$ ikili formlarının bir ikilisi $\mathbb{A}^{m + n + 2}$'nin bir noktasıdır. $R$, $\mathbb{P}^1$ içinde bir ortak sıfırı olan ikililerin kümesi olsun.

1. $R$'nin kapalı olduğunu @thm:mrat-complete ile ispatlayın.
2. $\operatorname{Res}(F, G)$, tek terimlilerden oluşan tabanlarda $S_{n - 1} \times S_{m - 1} \to S_{m + n - 1}$, $(A, B) \mapsto AF + BG$ doğrusal dönüşümünün determinantı olsun. $R$'nin, $a_0 = 0$ ya da $b_0 = 0$ olan ikililer için de, $\operatorname{Res} = 0$ hiperyüzeyi olduğunu ispatlayın.
3. $\operatorname{Res}$'i, A5'teki iki polinomun resültantıyla (@def:splf-resultant) karşılaştırın. $F(s, 1)$ ve $G(s, 1)$'in resültantı neyi kaçırabilir?
:::

::: exercise exr:mrat-pgln {level=4 source=harris1992}
1. $\varphi : \mathbb{P}^n \dashrightarrow \mathbb{P}^m$ bir rasyonel dönüşüm olsun. $\varphi$'yi boş olmayan bir açık küme üzerinde veren, aynı dereceden ve ortak çarpanı olmayan $F_0, \dots, F_m$ formlarının bulunduğunu ve bunların ortak bir sabit farkıyla biricik olduğunu ispatlayın. $\operatorname{dom} \varphi$'nin, bunların hepsinin birden sıfır olmadığı küme olduğunu ispatlayın.
2. $\mathbb{P}^n$'den kendisine her izomorfizmanın tersinir bir matrisle verildiğini, dolayısıyla bu izomorfizmaların grubunun $\mathrm{PGL}_{n + 1}(k)$ olduğunu ispatlayın.
:::

::: exercise exr:mrat-cubic-threefold {level=4 source=clemensgriffiths1972}
$\operatorname{char} k \ne 2$ ve $X = V(F) \subseteq \mathbb{P}^4$, *pürüzsüz* bir kübik hiperyüzey olsun: derecesi $3$ olan $F$ formunun ve beş kısmi türevinin ortak sıfırı yoktur. $X$'in bir $L$ doğrusunu içerdiğini varsayın. (Üç boyutlu her kübik varyete doğrular içerir.) $X$'in ünirasyonel olduğunu şu adımlarla ispatlayın.

1. $X$'in indirgenemez olduğunu ve hiçbir düzlem içermediğini ispatlayın.
2. $L$, $y = 0$ ile verilecek biçimde, $y = (y_1, y_2, y_3)$ olmak üzere $[s : t : y]$ koordinatlarını seçin. Şunu gösterin:
$$ F = a s^2 + b st + c t^2 + d s + e t + f , $$ {#eq:mrat-threefold}
burada $a, b, c$, $y$'nin doğrusal formlarıdır, $d, e$ derecesi $2$ olan formlar, $f$ ise derecesi $3$ olan bir formdur. $\ell_p = as^2 + bst + ct^2$'nin hiçbir $p = [s : t] \in L$ için $y$'nin sıfır formu olmadığını gösterin.
3. $p \in L$ ve $y \ne 0$ olmak üzere $\ell_p(y) = 0$ olsun. $p$'den ve bir $[u : v : y]$ noktasından geçen bir doğrunun $X$ ile $p$'de en az iki kez kesiştiğini gösterin ve $X$ ile üçüncü ortak noktasını bulun. Bundan bir $\mathbb{A}^4 \dashrightarrow X$ rasyonel dönüşümü kurun.
4. $L$'yi içeren bir düzlem $X$ ile $L$'de ve bir konikte kesişir. Bu koniğin en az bir düzlem için indirgenemez olduğunu ispatlayın.
5. Adım 3'teki dönüşümün baskın olduğunu ispatlayın.
:::

::: exercise exr:mrat-quadric-f7 {level=2 compute=true}
@eq:mrat-segre-plane içindeki $\pi$ ve $\rho$ dönüşümleri için $\mathbb{F}_7$ üzerinde bir program yazın. Düzlemin her noktası için, $xw = yz$ kuadriğinin $\pi$'nin ona gönderdiği noktalarını ve onun $\rho$ altındaki görüntüsünü listeleyin. Dönüşümler hangi noktalarda bir birebir eşleme olmaz? Sayıları elle kontrol edin.
:::

::: exercise exr:mrat-segre-lean {level=2 lean=true}
$\mathbb{P}^1 \times \mathbb{P}^1$'in Segre dönüşümünün birebir olduğunu, herhangi bir cisim üzerinde, koordinatlarla ispatlayın: $c \ne 0$ ve sıfırdan farklı $a, a', b, b'$ vektörleriyle bütün $i, j \in \{ 0, 1 \}$ için $a'_ib'_j = c\,a_ib_j$ ise $a'$, $a$'nın sıfırdan farklı bir katıdır. Sonra bunu Lean'de ispatlayın.

```lean
import Mathlib.Algebra.Field.Basic
import Mathlib.Tactic

example {k : Type*} [Field k] {a a' b b' : Fin 2 → k} (ha' : a' ≠ 0) (hb' : b' ≠ 0)
    {c : k} (h : ∀ i j, a' i * b' j = c * (a i * b j)) :
    ∃ r : k, r ≠ 0 ∧ ∀ i, a' i = r * a i := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınıza, $\mathbb{A}^1$ üzerinde kutbu olmayan birçok fonksiyon varken $\mathbb{P}^1$ üzerinde böyle bir fonksiyonun neden sabit olduğunu açıklayın. Sonsuzdaki noktayı nerede kullanırsınız?
- Grubunuzla tartışın: bir morfizmanın her noktada bir değeri vardır, bir rasyonel dönüşüm ise bazı noktaları kaçırabilir. İkinci bir formülün eksik değeri verdiği örnekler ve hiçbir formülün veremediği örnekler bulun. İkinci türü nasıl ispatlarsınız?
- Ana fikri kendi sözlerinizle anlatın: rasyonel fonksiyonların cismi bir varyete hakkında neden hemen hemen her şeyi bilir ve neyi unutur? Doğruyu, çemberi ve sivri noktalı kübiği kullanın.
- Proje: rasyonel bir noktası olan bir kuadrik seçin, örneğin $x^2 + y^2 = z^2 + 1$ hiperboloidi. @alg:mrat-param ile üzerindeki rasyonel noktaları listeleyen bir program yazın ve bunları çizin. Başkalarına resmi ve elle kontrol edebilecekleri üç noktayı gösterin.
