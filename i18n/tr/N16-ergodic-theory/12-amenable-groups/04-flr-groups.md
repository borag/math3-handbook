---
title: "Hangi gruplar?"
source: content/N16-ergodic-theory/12-amenable-groups/04-flr-groups.md
source_hash: "1bed07b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her sonlu grup amenabldır: bütün $n$'ler için $F_n = \Gamma$ alın. $\mathbb{Z}^d$ grupları @ex:flr-cubes gereğince amenabldır. Dört işlem daha çok grup verir.

::: proposition prop:flr-closure (Dört işlem)
$\Gamma$ sayılabilir bir grup olsun.

1. $\Gamma$ amenabl ise her alt grubu da amenabldır.
2. $\Gamma$ amenabl ise her $\Gamma / N$ bölüm grubu da amenabldır.
3. $N$, $\Gamma$'nın normal bir alt grubuysa ve $N$ ile $\Gamma / N$ amenabl ise $\Gamma$ amenabldır.
4. $\Gamma$, amenabl $\Gamma_1 \subseteq \Gamma_2 \subseteq \cdots$ alt gruplarının birleşimiyse $\Gamma$ amenabldır.
:::

::: proof
*Madde 1.* $m$, $\Gamma$ üzerinde bir değişmez ortalama ve $H$ bir alt grup olsun. Her $Hg$ kümesinden bir eleman seçin ve $R$ bu elemanların kümesi olsun. $\Gamma$'nın her elemanı, yalnız bir $h \in H$ ve yalnız bir $r \in R$ için $hr$'dir. $H$ üzerindeki sınırlı bir $\varphi$ için $\tilde\varphi(hr) = \varphi(h)$ olsun. $s \in H$ için $\tilde\varphi(shr) = \varphi(sh)$'dir. Böylece $\varphi \mapsto m(\tilde\varphi)$, $H$ üzerinde bir değişmez ortalamadır.

*Madde 2.* $q : \Gamma \to \Gamma / N$ bölüm dönüşümü olsun. O zaman $\varphi \mapsto m(\varphi \circ q)$, $\Gamma / N$ üzerinde bir değişmez ortalamadır, çünkü $(L_{q(s)}\varphi) \circ q = L_s(\varphi \circ q)$'dur.

*Madde 3.* $m_N$ ve $m_Q$, $N$ ve $\Gamma / N$ üzerinde değişmez ortalamalar olsun. $\Gamma$ üzerindeki sınırlı bir $\varphi$ için $\psi(g)$, $n \mapsto \varphi(gn)$ fonksiyonunun $m_N$ ortalaması olsun. $k \in N$ için $\psi(gk)$ değeri $n \mapsto \varphi(gkn)$'nin ortalamasıdır ve $m_N$ değişmez olduğundan bu, $\psi(g)$'dir. Demek ki $\psi$, $\Gamma / N$ üzerinde bir fonksiyondur ve $m(\varphi) = m_Q(\psi)$ koyarız. Bu doğrusal ve pozitiftir ve $m(1) = 1$'dir. $L_s\varphi$ fonksiyonu $g \mapsto \psi(sg)$'yi verir, dolayısıyla $m(L_s\varphi) = m(\varphi)$'dir.

*Madde 4.* Sonlu bir $K \subseteq \Gamma$ kümesi bir $\Gamma_i$'nin içindedir. $K$ ve $\varepsilon$ için @thm:flr-folner içindeki madde 2'nin $F \subseteq \Gamma_i$ kümesi $\Gamma$'da da işe yarar.
:::

::: corollary cor:flr-abelian (Değişmeli gruplar)
Her sayılabilir değişmeli grup amenabldır. Daha genel olarak, her $\Gamma_{i-1}$ alt grubu $\Gamma_i$'de normal ve bölüm grubu değişmeli olacak biçimde $\{1\} = \Gamma_0 \subseteq \Gamma_1 \subseteq \dots \subseteq \Gamma_k = \Gamma$ alt grupları varsa $\Gamma$ amenabldır.
:::

::: proof
$\Gamma = \{g_1, g_2, \dots\}$ değişmeli olsun. $g_1, \dots, g_k$'nin ürettiği alt grup $\mathbb{Z}^k$'nin bir bölüm grubudur, dolayısıyla amenabldır. Bu alt gruplar $\Gamma$'ya artar. İkinci ifade için @prop:flr-closure içindeki madde 3'ü $k$ kez uygulayın.
:::

## Serbest grup

::: theorem thm:flr-free (Serbest grup amenabl değildir)
$a$ ve $b$ üzerindeki $F$ serbest grubu amenabl değildir. Demek ki $F$'ye izomorf bir alt grubu olan sayılabilir bir grup amenabl değildir.
:::

::: proof
$W(x)$, $x$ harfiyle başlayan indirgenmiş kelimelerin kümesi olsun. @eq:riem-free-halves gereğince (@fig:flr-free içindeki resme bakın) $F = W(a) \cup aW(a^{-1}) = W(b) \cup bW(b^{-1})$'dir. $m$'nin $F$ üzerinde bir değişmez ortalama olduğunu varsayalım. $W(a), W(a^{-1}), W(b), W(b^{-1})$ dört kümesi ayrıktır ve $m(W(a^{-1})) = m(aW(a^{-1}))$'dir. Demek ki
$$ 1 \ge m(W(a)) + m(W(a^{-1})) + m(W(b)) + m(W(b^{-1})) \ge m(F) + m(F) = 2 . $$ {#eq:flr-one-two}
Bu bir çelişkidir. İkinci ifade @prop:flr-closure içindeki madde 1'den çıkar.
:::

::: figure fig:flr-free {fig=n16-flr-free width=0.95 panels=2}
Serbest grup, iki yoldan iki kümenin birleşimi olarak, en çok dört harfli kelimeler üzerinde. Solda: $W(a)$ (koyu) ve $aW(a^{-1})$ (açık). Sağda: $W(b)$ ve $bW(b^{-1})$. $w$'den $wa$'ya giden ayrıt sağa, $wb$'ye giden ayrıt yukarı gider.
:::

Bu iki birleşim $F$'nin bir [[paradoxical-decomposition|paradoksal ayrışımıdır]] (@def:riem-paradoxical) ve @eq:flr-one-two, @prop:riem-paradox-no-measure önermesidir. Bu, Banach ve Tarski paradoksunu (@thm:riem-banach-tarski) açıklar. Hausdorff teoremi gereğince uzayın bir serbest grup üreten iki dönmesi vardır. Düzlemde bu olamaz. $\Gamma$, düzlemin $x \mapsto Ux + c$ izometrilerinden oluşan sayılabilir bir grup olsun. $\Gamma$'daki ötelemeler değişmeli bir normal alt grup oluşturur. Bölüm grubu, $U$ ortogonal matrislerinden oluşan bir gruptur. Bunun dönmeleri değişmeli bir normal alt grup oluşturur ve bölüm grubunun en çok iki elemanı vardır. Demek ki @cor:flr-abelian gereğince $\Gamma$ amenabldır.

::: theorem thm:flr-tarski (Tarski, ispatsız)
Sayılabilir bir grup, ancak ve ancak kendi elemanlarıyla soldan çarpmalar altında paradoksal ayrışımı yoksa amenabldır [@tarski1938].
:::

Bir yön @prop:riem-paradox-no-measure önermesidir. Amenabl olmayan her grup $F$'nin bir kopyasını içerir mi?

::: theorem thm:flr-olshanskii (Olshanskii, ispatsız)
Amenabl olmayan ve $F$'ye izomorf hiçbir alt grubu olmayan sayılabilir bir grup vardır [@olshanskii1980].
:::

## Büyük yuvarlar ve küçük sınırlar

::: example ex:flr-lamplighter (Lambacı grubu)
Her tam sayıda bir lamba vardır. Bir $(A, k)$ elemanı, yanan lambaların sonlu bir $A \subset \mathbb{Z}$ kümesi ile lambacının $k$ yerinden oluşur. Çarpım $(A, k)(B, l) = (A \triangle (B + k), \, k + l)$'dir: ikinci eleman, birincinin ulaştığı yerden başlayarak yapılır. Birim eleman $(\emptyset, 0)$'dır. $t = (\emptyset, 1)$ ve $a = (\{0\}, 0)$ olsun. O zaman $(A, k)t = (A, k + 1)$ sağa bir adımdır ve $(A, k)a = (A \triangle \{k\}, k)$, $k$ yerindeki lambanın durumunu değiştirir. Demek ki $t$ ve $a$ grubu üretir (@fig:flr-lamplighter).

$k = 0$ olan elemanlar değişmeli bir normal alt grup oluşturur ve bölüm grubu $\mathbb{Z}$'dir. Demek ki grup amenabldır. Bir Følner dizisi şudur:
$$ F_n = \{ (A, k) : -n < k \le 0 , \; A \subseteq [k, k + n) \} , \qquad \lvert F_n \rvert = n \cdot 2^n . $$ {#eq:flr-lamp-folner}
$t(A, k) = (A + 1, k + 1)$'dir. Bu, yalnızca $k = 0$ için $F_n$'den çıkar, dolayısıyla değişen oran $2 \cdot 2^n / (n \cdot 2^n) = \frac2n$'dir. $a(A, k) = (A \triangle \{0\}, k)$ ise her zaman $F_n$'dedir, çünkü $0 \in [k, k + n)$'dir.

Ama $B_{2n}$ yuvarının en az $2^n$ elemanı vardır ve yuvarlar bir Følner dizisi değildir (@exr:flr-lamplighter).
:::

::: figure fig:flr-lamplighter {fig=n16-flr-lamplighter width=0.95}
Lambacı grubunun $(\{-2, 0, 3\}, 1)$ elemanı ve onun sağdan $t$ ve $a$ ile çarpımları. Yanan lambalar koyudur ve üçgen lambacının yerini gösterir.
:::

Yuvarlar her üstel fonksiyondan daha yavaş büyüyorsa, yuvarların bir alt dizisi bir Følner dizisidir (@exr:flr-subexponential).

::: theorem thm:flr-grigorchuk (Grigorchuk, ispatsız)
Yuvarları yarıçapın her kuvvetinden daha hızlı ve her üstel fonksiyondan daha yavaş büyüyen, sonlu üretilmiş bir grup vardır. Bu grup, sonlu gruplardan ve değişmeli gruplardan @prop:flr-closure içindeki dört işlemle kurulamaz [@grigorchuk1985].
:::

::: check chk:flr-groups
1. $\mathbb{N}$'nin yalnızca sonlu sayıda sayıyı yerinden oynatan bütün permütasyonlarının grubu sayılabilirdir. Bu grup amenabl mıdır?
2. Lambacı grubunda $t^2 a t^{-3} a$'yı hesaplayın.
:::
