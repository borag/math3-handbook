---
title: O(m α(n)) sınırı
source: content/D12-algorithms/05-union-find/05-dsu-alpha.md
source_hash: "1f90128d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım R. E. Tarjan'ın 1975 tarihli teoremini ispatlar: ranka göre birleştirme ve yol sıkıştırma ile $m$ işlemin maliyeti $O(m \, \alpha(n))$'dir [@tarjan1975]. İspat, Bölüm 1'deki potansiyel yöntemini (@def:amz-potential, @thm:amz-potential-method) [@cormen2022, Kısım 19.4] içindeki biçimiyle izler. Her düğüme, ebeveyninin rankının kendi rankının ne kadar üzerinde olduğunu Ackermann fonksiyonunun ölçeğinde ölçen bir potansiyel verir.

Analiz her birleştirmeyi iki bulma işlemine ve bir bağlama işlemine ayırır. Bağlama, bir kökü öbür kökün çocuğu yapan adımdır. O zaman işlemler MakeSet, Find ve Link olur. MakeSet işlemlerinin sayısı $n$ önceden belirlidir, bu yüzden $\alpha(n)$ bütün dizi boyunca sabittir. $\alpha(n)$ yerine $\alpha$ yazın ve $x$'in ebeveyninin rankını $\mathrm{rank}(p(x))$ ile gösterin.

## Düzey ve yineleme

::: definition def:dsu-level (Düzey ve yineleme)
$x$, kök olmayan ve $\mathrm{rank}(x) \geq 1$ olan bir düğüm olsun. Düzeyi ve yinelemesi şunlardır:
$$ \mathrm{level}(x) = \max \{ k : A_k(\mathrm{rank}(x)) \le \mathrm{rank}(p(x)) \} , $$
$$ \mathrm{iter}(x) = \max \{ i : A_{\mathrm{level}(x)}^{(i)}(\mathrm{rank}(x)) \le \mathrm{rank}(p(x)) \} . $$
:::

::: lean def:dsu-level
:::

Düzey, $x$'in rankından başlayan tek bir $A_k$ adımının ebeveynin rankını aşmadığı en büyük $k$'dir. Yineleme, o düzeyde $A_k$'nin kaç adımının ebeveynin rankını aşmadığını sayar. @fig:dsu-level içindeki resim bir örnek gösterir.

::: figure fig:dsu-level {fig=d12-dsu-level width=0.9}
Bir rank doğrusu üzerinde rankı 2 olan bir $x$ düğümü ve rankı 20 olan ebeveyni. $A_0(2) = 3$ ve $A_1(2) = 5$ sayıları 20'yi aşmaz ama $A_2(2) = 23$ aşar, bu yüzden $x$'in düzeyi 1'dir. $A_1$'in iki adımı 5 ve 11 verir, üçüncü adım 23 verir, bu yüzden $x$'in yinelemesi 2'dir. $\alpha = 4$ için $x$'in potansiyeli $(4 - 1) \cdot 2 - 2 = 4$'tür.
:::

İki maksimum da vardır ve belirli aralıklarda bulunurlar. $r = \mathrm{rank}(x) \ge 1$ ve $R = \mathrm{rank}(p(x))$ olsun.

- $0 \le \mathrm{level}(x) < \alpha$. @prop:dsu-rank-properties gereğince $R \geq r + 1 = A_0(r)$ olur, yani $k = 0$ kümededir. @def:dsu-inverse-ackermann ve @prop:dsu-ackermann-values gereğince $A_{\alpha}(r) \geq A_{\alpha}(1) \geq n > R$ olur, çünkü her rank $n$'den küçüktür. $A_k(r)$ sayısı $k$ ile arttığından $k \geq \alpha$ olan hiçbir $k$ kümede değildir.
- $1 \le \mathrm{iter}(x) \le r$. $\ell = \mathrm{level}(x)$ olsun. $A_{\ell}(r) \le R$ olduğundan $i = 1$ kümededir. Ayrıca $\ell$'nin seçimi gereğince $A_{\ell}^{(r+1)}(r) = A_{\ell+1}(r) > R$ olur. Yinelemeler $i$ ile arttığından $i \geq r + 1$ olan hiçbir $i$ kümede değildir.

## Potansiyel

Her $x$ düğümüne şu potansiyeli verin:
$$ \phi(x) = \begin{cases} \alpha \cdot \mathrm{rank}(x) & \text{eğer } x \text{ kök ise ya da } \mathrm{rank}(x) = 0, \\ (\alpha - \mathrm{level}(x)) \, \mathrm{rank}(x) - \mathrm{iter}(x) & \text{aksi hâlde,} \end{cases} $$
$\Phi$ da bütün düğümler üzerinden $\phi(x)$ değerlerinin toplamı olsun. Rankı 0 olan bir düğüm için $\phi(x) = 0$ olur. İkinci türden bir $x$ düğümünde $\alpha - \mathrm{level}(x) \geq 1$ ve $\mathrm{iter}(x) \le \mathrm{rank}(x)$ olduğundan
$$ 0 \le \phi(x) \le \alpha \cdot \mathrm{rank}(x) - 1 . $$
Demek ki $\Phi \geq 0$ olur. Başlangıçta düğüm yoktur ve $\Phi = 0$'dır, bu yüzden $\Phi$, @def:amz-potential anlamında bir potansiyeldir. Bir işlemin maliyeti, MakeSet ya da bağlama için 1, bulma için yoldaki düğüm sayısıdır.

::: lemma lem:dsu-potential-drop (Kök olmayan bir düğümün potansiyeli) {lean="none: the statement uses the potential of a node under path compression, which this library has not stated yet"}
$x$, bir bağlama ya da bulma işleminden önce ve sonra kök olmayan bir düğüm olsun. O zaman $\phi(x)$ büyümez. $\mathrm{rank}(x) \geq 1$ ise ve işlem $\mathrm{level}(x)$ ya da $\mathrm{iter}(x)$ değerini değiştirirse, $\phi(x)$ en az 1 küçülür.
:::

::: proof
@prop:dsu-rank-properties gereğince $x$'in rankı sabit kalır. Rank 0 ise önce de sonra da $\phi(x) = 0$'dır. $r = \mathrm{rank}(x) \geq 1$ olsun. $x$'in ebeveyninin rankı küçülmez, bu yüzden $\mathrm{level}(x)$ tanımındaki küme yalnızca büyüyebilir ve $\mathrm{level}(x)$ yalnızca artabilir.

Düzey aynı kalırsa aynı argümanla $\mathrm{iter}(x)$ yalnızca artabilir. Artarsa $\phi(x)$ en az 1 düşer. Düzey en az 1 artarsa $(\alpha - \mathrm{level}(x)) \, r$ en az $r$ düşer. Yineleme düşebilir, ama yalnızca en çok $r$ olan bir değerden en az 1 olan bir değere düşer, bu yüzden $-\mathrm{iter}(x)$ en çok $r - 1$ artar. Böylece $\phi(x)$ en az 1 düşer.
:::

## Amortize maliyetler

Bir işlemin amortize maliyeti, maliyeti ile $\Phi$'deki değişimin toplamıdır. MakeSet rankı 0 olan bir kök ekler, bu yüzden amortize maliyeti 1'dir.

*Bir bağlama.* $s$ kökü, $r$ kökünün çocuğu olsun. Potansiyel yalnızca $r$'de, $s$'de ve $r$'nin çocuklarında değişebilir, çünkü başka hiçbir düğümün rankı ya da ebeveyninin rankı değişmez. $r$'nin çocukları @lem:dsu-potential-drop koşulunu sağlar, bu yüzden potansiyelleri büyümez. Bağlamadan önce $\phi(s) = \alpha \cdot \mathrm{rank}(s)$'dir, sonra $\phi(s) \le \alpha \cdot \mathrm{rank}(s)$'dir. $r$'nin rankı en çok 1 artar, bu yüzden $\phi(r)$ en çok $\alpha$ artar. Böylece bir bağlamanın amortize maliyeti en çok $\alpha + 1$'dir.

*Bir bulma.* Yol $x_0, x_1, \dots, x_{s-1}$ olsun ve kök $x_{s-1}$ olsun, yani maliyet $s$'dir. Kök potansiyelini korur ve yol dışındaki düğümler ebeveynlerini ve potansiyellerini korur. Yoldaki düğümler @lem:dsu-potential-drop koşulunu sağlar. Yoldaki her $x$ düğümünün potansiyelinin, en çok $\alpha + 2$ istisna dışında, en az 1 düştüğünü gösteririz. İstisnalar şunlardır:

1. $x_{s-1}$ kökü;
2. rankı 0 ise $x_0$ düğümü;
3. $0 \le k < \alpha$ olan her $k$ düzeyi için, yolda kökün altında bulunan ve düzeyi $k$ olan son düğüm.

Ranklar yol boyunca artar, bu yüzden yalnızca $x_0$'ın rankı 0 olabilir. İstisna olmayan bir $x$ düğümü alın. O zaman $x$ kök değildir, $\mathrm{rank}(x) \geq 1$'dir ve yolda daha sonra gelen, kök olmayan bir $y$ düğümü aynı $k = \mathrm{level}(x)$ düzeyine sahiptir. $i = \mathrm{iter}(x)$ olsun. $y$, $p(x)$ ya da onun bir atası olduğundan ve $A_k$ artan olduğundan,
$$ \mathrm{rank}(p(y)) \geq A_k(\mathrm{rank}(y)) \geq A_k(\mathrm{rank}(p(x))) \geq A_k(A_k^{(i)}(\mathrm{rank}(x))) = A_k^{(i+1)}(\mathrm{rank}(x)) . $$
Bulmadan sonra $x$'in ebeveyni köktür ve rankı en az $\mathrm{rank}(p(y))$'dir. Bu yüzden ya $\mathrm{iter}(x)$ değeri $k$ düzeyinde $i$'nin ötesine çıkar ya da $\mathrm{level}(x)$ artar. @lem:dsu-potential-drop gereğince $\phi(x)$ en az 1 düşer.

Böylece $s > \alpha + 2$ olduğunda $\Phi$ en az $s - (\alpha + 2)$ düşer, aksi hâlde büyümez. Bir bulmanın amortize maliyeti en çok $s - (s - \alpha - 2) = \alpha + 2$'dir.

::: theorem thm:dsu-alpha (Tarjan) {lean="none: the proof needs the potential of a non-root, which this library has not stated yet"}
Ranka göre birleştirme ve yol sıkıştırma kullanın ve $n$ tane MakeSet işlemi içeren $m$ tane MakeSet, Find ve Union işlemi yapın. Her MakeSet ve her bağlama için 1, her bulma için yoldaki düğüm sayısını sayın. O zaman işlemlerin maliyeti en çok $(3\alpha(n) + 5) \, m$'dir, dolayısıyla $O(m \, \alpha(n))$ adım sürerler.
:::

::: proof
Bir birleştirme iki bulma ve en çok bir bağlamadır, bu yüzden amortize maliyeti en çok $2(\alpha + 2) + \alpha + 1 = 3\alpha + 5$'tir. Bir bulmanın maliyeti en çok $\alpha + 2$, bir MakeSet'in maliyeti 1'dir. @thm:amz-potential-method gereğince toplam gerçek maliyet en çok amortize maliyetlerin toplamıdır, yani en çok $(3\alpha + 5) \, m$'dir.
:::

examples/D12/unionfind içindeki `TestPotentialProof` testi, $n = 300$ ve $n = 2500$ olan rastgele dizilerde her işlemden sonra her düğüm için $\phi$ değerini hesaplar. $\Phi \geq 0$ olduğunu, her bulmanın amortize maliyetinin en çok $\alpha + 2$ olduğunu ve her bağlamanın $\Phi$ değerini en çok $\alpha$ artırdığını kontrol eder.

@prop:dsu-alpha-small gereğince her $n \le 2^{2048}$ için sınır en çok 17 olan bir sabit çarpandır. Teoride bu bir sabit değildir: @sec:dsu-lower-bounds kısmı, bu türden hiçbir yapının $O(m)$ değerine ulaşamayacağını belirtir.

::: check chk:dsu-alpha
1. Bir düğümün rankı 3 ve ebeveyninin rankı 9'dur. $\alpha = 4$ için düğümün düzeyini, yinelemesini ve potansiyelini bulun.
2. İspat neden düzeylerin $\alpha$'nın altında kalmasına ihtiyaç duyar?
3. Bir bulma yolunda 10 düğüm var ve $\alpha = 3$'tür. En az kaç potansiyel düşer?
:::
