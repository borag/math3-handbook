---
title: Totolojik demet
source: content/G4-manifolds/06-vector-bundles/06-vbd-tautological.md
source_hash: "81684d27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}P^n$ uzayının bir noktası, $\mathbb{R}^{n+1}$ uzayının orijininden geçen bir doğrudur. Yani $\mathbb{R}P^n$ uzayının her noktası yanında bir doğru taşır: noktanın kendisi, bir alt uzay olarak görülür. Bu doğrular $\mathbb{R}P^n$ üzerinde bir doğru demeti oluşturur ve Möbius şeridi bunun ilk örneğidir.

::: definition def:vbd-tautological (Totolojik demet)
$\mathbb{R}P^n$ üzerindeki **totolojik demet** (tautological bundle)
$$ \gamma^1_n = \{ ([\mathbf{x}], \mathbf{v}) \in \mathbb{R}P^n \times \mathbb{R}^{n+1} : \mathbf{v} \in \mathbb{R}\mathbf{x} \} , \qquad ([\mathbf{x}], \mathbf{v}) \mapsto [\mathbf{x}] . $$ {#eq:vbd-tautological}
ile verilir. $[\mathbf{x}]$ noktasının üzerindeki lif, $\mathbb{R}\mathbf{x}$ doğrusunun kendisidir. Daha genel olarak, @def:smf-grassmannian içindeki $\mathrm{Gr}(k, \mathbb{R}^n)$ Grassmann manifoldu üzerindeki $\gamma^k(\mathbb{R}^n)$ totolojik demetinin $S$ noktası üzerindeki lifi $S$'dir.
:::

$\gamma^1_n$ demeti, $\mathbb{R}P^n \times \mathbb{R}^{n+1}$ çarpımının bir doğru altdemetidir. @eq:smf-affine-chart ile verilen $U_i = \{ x^i \ne 0 \}$ afin haritası üzerinde
$$ s_i[\mathbf{x}] = \Big( [\mathbf{x}], \ \frac{\mathbf{x}}{x^i} \Big) $$
kesiti, doğru üzerindeki $\mathbf{x}$ seçimine bağlı değildir ve lifi gerer. Haritada $\mathbf{x}/x^i$, @thm:smf-projective içindeki $\mathbf{v}$ vektörüdür: $i$ yerinde $1$, başka yerlerde harita koordinatları bulunur. Bu yüzden $s_i$ pürüzsüzdür. @thm:vbd-frame-trivial ile bu kesit, $U_i$ üzerinde $\Phi_i([\mathbf{x}], \mathbf{v}) = ([\mathbf{x}], v^i)$ yerel aşikârlaştırmasını verir, çünkü $\mathbf{v} = v^i \, \mathbf{x}/x^i$. Geçiş fonksiyonları şöyle çıkar: $\mathbf{v} = c\,\mathbf{x}/x^j$ ise $v^i = c\,x^i/x^j$ olur. Böylece
$$ g_{ij}[\mathbf{x}] = \frac{x^i}{x^j} , \qquad [\mathbf{x}] \in U_i \cap U_j . $$ {#eq:vbd-tautological-transition}
Bu oran $\mathbf{x}$ seçimine bağlı değildir ve $U_i \cap U_j$ üzerinde hiçbir yerde $0$ olmaz. Koçevrim koşulu $(x^i/x^j)(x^j/x^l) = x^i/x^l$ eşitliğidir.

## n = 1 durumu

$\mathbb{R}P^1$ uzayı bir çemberdir. $h(\cos t, \sin t) = [\cos\tfrac{t}{2} : \sin\tfrac{t}{2}]$ dönüşümü bir $S^1 \to \mathbb{R}P^1$ difeomorfizmasıdır: $t$ değeri $2\pi$ kadar değişince $(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})$ vektörü kendi negatifine geçer ve bu aynı doğrudur. Nokta $S^1$ üzerinde bir kez dönerken doğru yarım tur döner. $\gamma^1_1$ demetinin lifi de onunla birlikte döner, bu yüzden Möbius şeridindeki gibi ters dönmüş olarak geri gelir.

::: proposition prop:vbd-tautological-mobius (Projektif doğru üzerindeki totolojik demet)
$$ [t, v] \mapsto \Big( \big[ \cos\tfrac{t}{2} : \sin\tfrac{t}{2} \big], \ v \big( \cos\tfrac{t}{2}, \sin\tfrac{t}{2} \big) \Big) $$ {#eq:vbd-tautological-mobius}
dönüşümü, $h$ difeomorfizması üzerinden, Möbius şeridi $E_1$'den $\gamma^1_1$'e bir demet izomorfizmasıdır. Yani $\gamma^1_1$ bir Möbius şerididir.
:::

::: proof
Dönüşüm iyi tanımlıdır: noktanın öbür adı $[t + 2\pi, -v]$, $-(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})$ vektörünün doğrusuna gider ki bu aynı doğrudur. Ayrıca $-v \cdot (-(\cos\tfrac{t}{2}, \sin\tfrac{t}{2}))$ vektörüne gider ki bu da aynı vektördür. Dönüşüme $F$ diyelim. $F$ her lif üzerinde doğrusaldır ve $(\cos t, \sin t)$ üzerindeki lifte $v \mapsto v\,\mathbf{x}$ biçimindedir. Burada $\mathbf{x} = (\cos\tfrac{t}{2}, \sin\tfrac{t}{2}) \ne \mathbf{0}$ olup bu, $\mathbb{R}$'den $\mathbb{R}\mathbf{x}$ doğrusuna bir doğrusal izomorfizmadır. $h$ bire bir örten olduğundan $F$ de bire bir örtendir. $\cos\tfrac{t}{2} \ne 0$ olan bir noktanın yakınında $E_1$'in @eq:vbd-mobius-chart aşikârlaştırmasını ve $\gamma^1_1$'in $\Phi_1$ aşikârlaştırmasını kullanın. Bunlarda $F$, $(t, v) \mapsto (h(t), \, v\cos\tfrac{t}{2})$ biçiminde okunur; burada $h$ bir haritada okunur. Bu dönüşüm pürüzsüzdür ve Jacobi matrisi üçgendir, köşegen elemanları $h'(t) \ne 0$ ve $\cos\tfrac{t}{2} \ne 0$'dır. $\sin\tfrac{t}{2} \ne 0$ olan bir noktanın yakınında aynı biçimde $\Phi_2$ kullanılır. Böylece @thm:tgt-inverse-function ile $F$ bire bir örten bir yerel difeomorfizmadır ve tersi pürüzsüzdür.
:::

@exr:vbd-tautological-rp1, aynı olguyu @eq:vbd-tautological-transition geçiş fonksiyonuyla kontrol eder. @fig:vbd-tautological, $\gamma^1_1$ doğrularını ve onların oluşturduğu şeridi çizer.

::: figure fig:vbd-tautological {fig=g4-vbd-tautological width=1.0}
(a) $\mathbb{R}^2$ uzayının orijininden geçen ve $t = 0, \tfrac{\pi}{6}, \dots, \tfrac{11\pi}{6}$ için $\tfrac{t}{2}$ açısını yapan doğrular, yani $\gamma^1_1$ demetinin lifleri. (b) Aynı doğrular, uzunluğu $2$ olarak, bir çemberin $(2\cos t, 2\sin t)$ noktalarının üzerine yerleştirilmiştir. $\tfrac{t}{2}$ açısındaki doğru, yarıçapın ve düşeyin düzlemindedir. Birlikte bir Möbius şeridi oluştururlar.
:::

## Sıfırsız kesit yoktur

::: proposition prop:vbd-tautological-nontrivial (Totolojik demet aşikâr değildir)
$n \ge 1$ için $\gamma^1_n$ demetinin her sürekli kesitinin bir sıfırı vardır. Yani $\gamma^1_n$ aşikâr değildir.
:::

::: proof
$s$ sürekli bir kesit olsun ve $\mathbf{x} \in S^n$ için $s[\mathbf{x}] = ([\mathbf{x}], \lambda(\mathbf{x})\,\mathbf{x})$ yazalım. O zaman $\lambda(\mathbf{x}) = \langle s[\mathbf{x}], \mathbf{x} \rangle$ olur; burada $s$'nin ikinci bileşeni kullanılır. Bu yüzden $\lambda$, $S^n$ üzerinde sürekli bir fonksiyondur. $\mathbf{x}$ ve $-\mathbf{x}$ noktaları aynı doğruyu verir, dolayısıyla $\lambda(-\mathbf{x})(-\mathbf{x}) = \lambda(\mathbf{x})\,\mathbf{x}$ ve $\lambda(-\mathbf{x}) = -\lambda(\mathbf{x})$ olur. $\mathbf{x}$ noktasını $-\mathbf{x}$ noktasına, $n \ge 1$ için bağlantılı olan $S^n$ içinde bir yolla bağlayın. Yol boyunca $\lambda$, $\lambda(\mathbf{x})$ değerinden $-\lambda(\mathbf{x})$ değerine gider, bu yüzden ara değer teoremi gereğince bir yerde $0$ olur. O noktada $s$ sıfırdır. @thm:vbd-frame-trivial gereğince aşikâr bir doğru demetinin sıfırı olmayan bir kesiti vardır.
:::

$\gamma^1_n$ demetinin kesitleri, bu anlamda, $S^n$ üzerindeki tek fonksiyonlardır. $n = 1$ için aynı argüman, @ex:vbd-mobius-section içindeki argümandır.

## Grassmann manifoldu

$\mathrm{Gr}(k, \mathbb{R}^n)$ üzerindeki $\gamma^k(\mathbb{R}^n)$ demeti, $\mathrm{Gr}(k, \mathbb{R}^n) \times \mathbb{R}^n$ çarpımının rankı $k$ olan bir altdemetidir. $\mathbb{R}^n = P \oplus Q$ ayrışımının $U_Q$ haritası üzerinde, bir $S$ alt uzayı, @eq:smf-grassmann-graph ile bir $A \colon P \to Q$ doğrusal dönüşümünün grafiğidir. $P$'nin bir $\mathbf{e}_1, \dots, \mathbf{e}_k$ tabanı için $s_i(S) = \mathbf{e}_i + A\mathbf{e}_i$ vektörleri $S$'nin bir tabanıdır ve $A$'nın elemanları harita koordinatları olduğundan $S$'ye göre pürüzsüzdürler. Böylece $s_1, \dots, s_k$, $U_Q$ üzerinde $\gamma^k(\mathbb{R}^n)$ demetinin bir yerel çatısıdır. $S^\perp$ ortogonal tümleyenleri, rankı $n - k$ olan ikinci bir altdemet oluşturur ve $\gamma^k(\mathbb{R}^n) \oplus (\gamma^k(\mathbb{R}^n))^\perp$, @prop:vbd-normal-subbundle içindeki $TM$ ve $NM$ için olduğu gibi, $\mathrm{Gr}(k, \mathbb{R}^n) \times \mathbb{R}^n$ aşikâr demetidir.

Totolojik demetler şu anlamda evrenseldir. $M \subseteq \mathbb{R}^n$, boyutu $k$ olan gömülü bir altmanifold olsun. $G(p) = T_pM$ ile verilen $G \colon M \to \mathrm{Gr}(k, \mathbb{R}^n)$ Gauss dönüşümü pürüzsüzdür ve $G^*\gamma^k(\mathbb{R}^n) \cong TM$ olur, çünkü ikisinin de $p$ üzerindeki lifi $T_pM$'dir. Aynı biçimde $G^*(\gamma^k(\mathbb{R}^n))^\perp \cong NM$ olur. $\mathbb{R}^3$ içindeki bir yüzeyde $T_pM$ düzlemi, birim normali ile işaret farkına kadar belirlenir ve $G$, G3'teki Gauss dönüşümüdür; normal doğru aracılığıyla $\mathbb{R}P^2 = \mathrm{Gr}(1, \mathbb{R}^3)$ içinde okunur. Kompakt bir manifold üzerindeki her vektör demeti, büyük bir $n$ için, bir $\gamma^k(\mathbb{R}^n)$ demetinin geri çekmesidir ve $n$ yeterince büyükse bu dönüşüm homotopiye kadar tektir. Bu, karakteristik sınıflar kuramının başlangıcıdır, bkz. [@milnorstasheff1974].

::: check chk:vbd-tautological
1. $\gamma^1_2$ demetinin $g_{12}$ geçiş fonksiyonunu, @eq:vbd-tautological-transition içindeki gibi, $[1 : -2 : 3]$ noktasında verin.
2. $\gamma^1_n$ demetinin $[\mathbf{x}] \mapsto ([\mathbf{x}], \, x^1 \mathbf{x} / \lvert \mathbf{x} \rvert^2)$ kesiti iyi tanımlı mıdır? Nerede sıfırdır?
3. $\gamma^2(\mathbb{R}^4)$ demetinin rankı ve tabanının boyutu nedir?
:::
