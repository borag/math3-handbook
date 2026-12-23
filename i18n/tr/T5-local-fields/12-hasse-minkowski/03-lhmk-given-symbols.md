---
title: "Sembolleri verilen bir sayı"
source: content/T5-local-fields/12-hasse-minkowski/03-lhmk-given-symbols.md
source_hash: "93cd3f14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teoremin dört değişken için olan ispatında, sabit tutulan bazı sayılarla sembolü her yerde verilmiş olan bir $x$ rasyonel sayısı gerekecektir. $\mathbb{Q}_v$ yerel cismi, $v$'de hangi işaretleri istediğimizi söyler. Bütün yerler için aynı anda geçerli olan ortak bir $x$ var mıdır? Çarpım formülü bir engeldir. Bunun biricik engel olduğu ortaya çıkar.

::: theorem thm:lhmk-given-symbols (Verilen semboller) {lean="none: the proof needs the product formula for the Hilbert symbol, which this library has not stated yet"}
$a_1, \dots, a_m \in \mathbb{Q}^\times$ olsun ve her $i = 1, \dots, m$ ve her $v$ yeri için $s_{i,v} \in \{1, -1\}$ bir işaret olsun. Şu eşitlikleri sağlayan bir $x \in \mathbb{Q}^\times$,
$$ (a_i, x)_v = s_{i,v} \qquad \text{şunların hepsi için: } i \text{ ve } v $$ {#eq:lhmk-given-symbols}
ancak ve ancak şu üç koşul geçerliyse vardır:

1. $s_{i,v}$ işaretlerinin hemen hemen hepsi, yani sonlu sayıda işaret dışında hepsi, $1$'dir;
2. her $i$ için $\prod_v s_{i,v} = 1$'dir;
3. her $v$ yeri için öyle bir $x_v \in \mathbb{Q}_v^\times$ vardır ki $i = 1, \dots, m$ için $(a_i, x_v)_v = s_{i,v}$'dir.
:::

::: proof
$x$ varsa 1. ve 2. koşullar çarpım formülüdür ve $x_v = x$, 3. koşulu gösterir. Şimdi üç koşul geçerli olsun.

*Plan.* $T$, bir işareti $-1$ olan yerlerin kümesi olsun. $T$'deki hiçbir yer sorun çıkarmazsa $T$'deki asalların çarpımını alıyor ve bir asalla daha çarpıyoruz. Bu asalı Dirichlet teoremiyle, $x$ zor yerlerde bir kare olacak biçimde seçiyoruz. Yeni asal için gerekeni çarpım formülü sağlar. Genel durumda zayıf yaklaşım bizi bu duruma geri getirir.

Her $a_i$'yi bir kareyle çarpabiliriz, dolayısıyla bütün $a_i$'ler tam sayı olsun. $S$, $\infty$'u, $2$'yi ve bir $a_i$'yi bölen bütün asalları içeren, yerlerden oluşan sonlu küme olsun. $T$, bir $i$ için $s_{i,v} = -1$ olan $v$ yerlerinin kümesi olsun. 1. koşul gereğince sonludur.

*Durum 1: $S$ ve $T$'nin ortak hiçbir yeri yoktur.* O zaman $T$, tek sayı olan asallardan oluşur. Şöyle koyuyoruz:
$$ t = \prod_{\ell \in T} \ell , \qquad M = 8\prod_{\ell \in S,\ \ell \neq 2, \infty} \ell . $$
Bu sayıların ortak hiçbir çarpanı yoktur. @thm:dzet-dirichlet gereğince $S \cup T$'de olmayan bir $r \equiv t \pmod M$ asalı vardır. $x = tr$'nin verilen bütün sembolleri taşıdığını iddia ediyoruz.

- *$S$'deki yerler.* Burada verilen işaretler $1$'dir. $x > 0$ olduğundan $(a_i, x)_\infty = 1$'dir. $S$'deki asallar için $x \equiv t^2 \pmod M$ kullanıyoruz. Demek ki $t$ tek sayı olduğundan $x \equiv 1 \pmod 8$'dir ve tek sayı olan $\ell \in S$ için $x$ sayısı $\ell$ modülünde bir karedir ve $0$ değildir. @prop:padl-squares gereğince $x$, $\mathbb{Q}_2$'de ve $\mathbb{Q}_\ell$'de bir karedir ve oradaki bütün sembolleri $1$'dir.
- *$\ell \notin S \cup T$, $\ell \neq r$ asalları.* $a_i$ ve $x$ sayıları $\ell$'de birimdir ve $\ell$ tek sayıdır. Demek ki $(a_i, x)_\ell = 1 = s_{i,\ell}$'dir.
- *$\ell \in T$ asalları.* $a_i$ sayıları $\ell$'de birimdir ve $v_\ell(x) = 1$'dir. Demek ki @eq:lqfm-odd gereğince $(a_i, x)_\ell = \left(\frac{a_i}\ell\right)$'dir. 3. koşul öyle bir $x_\ell$ verir ki bütün $i$'ler için $s_{i,\ell} = (a_i, x_\ell)_\ell = \left(\frac{a_i}\ell\right)^{v_\ell(x_\ell)}$'dir. $\ell \in T$ olduğundan bir $i$ için bu $-1$'dir. Demek ki $v_\ell(x_\ell)$ tek sayıdır ve her $i$ için $s_{i,\ell} = \left(\frac{a_i}\ell\right) = (a_i, x)_\ell$'dir.
- *$r$ asalı.* Öteki bütün yerlerde @eq:lhmk-given-symbols eşitliğini biliyoruz. Çarpım formülü ve 2. koşul gereğince
$$ (a_i, x)_r = \prod_{v \neq r} (a_i, x)_v = \prod_{v \neq r} s_{i,v} = s_{i,r} . $$

*Durum 2: genel durum.* $v \in S$ için $x_v$'yi 3. koşuldan alın. Kareler $\mathbb{Q}_v^\times$'in açık bir alt grubunu oluşturur: $v = \infty$ için bunlar pozitif sayılardır, $v = p$ için ise @prop:padl-squares gereğince $1 + 8p\mathbb{Z}_p$'deki bütün sayılar karedir. Demek ki $x_v\mathbb{Q}_v^{\times 2}$ açıktır ve rasyonel sayılar içerir. @thm:labs-weak-approximation gereğince öyle bir $x' \in \mathbb{Q}^\times$ vardır ki bütün $v \in S$ için $x'/x_v \in \mathbb{Q}_v^{\times 2}$'dir. Şöyle koyuyoruz:
$$ s'_{i,v} = s_{i,v} \cdot (a_i, x')_v . $$
Bu işaretler, çarpım formülü gereğince, 1. ve 2. koşulları sağlar. 3. koşulu $x_vx'$ ile sağlarlar. $v \in S$ için $(a_i, x')_v = (a_i, x_v)_v = s_{i,v}$'dir, dolayısıyla $s'_{i,v} = 1$'dir. Bu, Durum 1'dir. Demek ki öyle bir $y \in \mathbb{Q}^\times$ vardır ki bütün $i$ ve $v$ için $(a_i, y)_v = s'_{i,v}$'dir ve $x = yx'$'nün sembolleri $s_{i,v}$'dir.
:::

Durum 1'de $r$ asalı bir yardımcıdır. Sembollerini elle denetlemiyoruz, ama çarpım formülü onlara hiçbir seçenek bırakmaz.

::: example ex:lhmk-given-symbols (Dirichlet'nin asalı iş başında)
$m = 1$ ve $a_1 = 3$ olsun. Ancak ve ancak $v = 5$ ve $v = 7$ için $(3, x)_v = -1$ olan bir $x$ arıyoruz. Koşullar geçerlidir: iki tane $-1$ işareti vardır ve $3$, $5$ modülünde de $7$ modülünde de bir kare değildir. Burada $S = \{\infty, 2, 3\}$ ve $T = \{5, 7\}$'nin ortak hiçbir yeri yoktur, $t = 35$ ve $M = 24$'tür.

İlk düşünce $x = 35$'tir. Ama o zaman $(3, 35)_2 = -1$ ve $(3, 35)_3 = \left(\frac{35}3\right) = -1$'dir. İşareti $-1$ olan iki yeni yer vardır. İspat bir $r \equiv 35 \equiv 11 \pmod{24}$ asalı alır. $r = 11$ ve $x = 385$ alıyoruz. Şimdi $385 \equiv 1 \pmod{24}$'tür ve $x$, $\mathbb{Q}_2$ ve $\mathbb{Q}_3$'te bir karedir. $11$'de sembol $\left(\frac3{11}\right)$'dir. $1$ olmalıdır ve gerçekten $5^2 = 25 \equiv 3$'tür.

Demek ki $3X^2 + 385Y^2 = Z^2$'nin, $\mathbb{Q}_5$ ve $\mathbb{Q}_7$ dışında bütün $\mathbb{Q}_v$ cisimlerinde bir sıfırı vardır.
:::

::: corollary cor:lhmk-even-sets (Eleman sayısı çift sayı olan her küme ortaya çıkar) {lean="none: the proof needs the theorem on given symbols, which this library has not stated yet"}
$B$, $\mathbb{Q}$'nun yerlerinin, eleman sayısı çift sayı olan sonlu bir kümesi olsun. $\mathbb{Q}$ üzerinde rankı $3$ olan, $v \in B$ için $\mathbb{Q}_v$'de hiçbir sıfırı olmayan ve öteki bütün $v$'ler için bir sıfırı olan bir form vardır.
:::

::: proof
$v \in B$ için $\mathbb{Q}_v^\times$'in kare olmayan bir elemanını seçin. Son ispattaki gibi, zayıf yaklaşım gereğince, öyle bir $a \in \mathbb{Q}^\times$ vardır ki $a$, her $v \in B$ için $\mathbb{Q}_v$'de bir kare değildir. $v \in B$ için $s_v = -1$, $v \notin B$ için $s_v = 1$ olsun. $B$ sonlu olduğundan ve eleman sayısı çift sayı olduğundan, $m = 1$ ve $a_1 = a$ için teoremin 1. ve 2. koşulları geçerlidir. $v \in B$ için, @thm:lqfm-symbol gereğince ya da $v = \infty$ için $a < 0$ olduğundan, $(a, x_v)_v = -1$ olan bir $x_v$ vardır. $v \notin B$ için $x_v = 1$ alın. Demek ki $(a, x)_v = s_v$ olan bir $x$ vardır ve $\langle a, x, -1 \rangle$ formunun kötü yerleri $B$'dir.
:::

::: pitfall pit:lhmk-condition-three (Üçüncü koşul bozulurken iki koşul geçerli olabilir)
$a_1 = 5$ olsun. $(5, x)_v = -1$'in ancak ve ancak $v = 11$ ve $v = 3$ için olmasını istiyoruz. 1. ve 2. koşullar geçerlidir. Ama $5 \equiv 4^2 \pmod{11}$, $\mathbb{Q}_{11}$'de bir karedir, dolayısıyla bütün $x$'ler için $(5, x)_{11} = 1$'dir. Birkaç $a_i$ sayısıyla bağıntılar da vardır: $a_1a_2a_3$ bir kareyse her yerdeki üç işaretin çarpımı $1$ olmalıdır.
:::

::: check chk:lhmk-given-symbols
1. Ancak ve ancak $v = 2$ ve $v = 3$ için $(5, x)_v = -1$ olan bir $x$ bulun.
2. Ancak ve ancak $v = 3$ ve $v = \infty$ için $(-1, x)_v = -1$ olan bir $x$ var mıdır? $v = 5$ ve $v = 7$ için var mıdır?
3. İspat $T$'nin sonlu olduğunu nerede, $\ell \in T$'nin tek sayı olduğunu nerede kullanır?
:::
