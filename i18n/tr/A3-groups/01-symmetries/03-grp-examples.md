---
title: Sayıların ve matrislerin grupları
source: content/A3-groups/01-symmetries/03-grp-examples.md
source_hash: "9dde050a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gruplar, bir adları olmadan önce pek çok yerde bulundu: sayılarda, kalanlarda, matrislerde. Bu kısım, kitabın geri kalanında tekrar tekrar kullanılan örnekleri bir araya getirir. Her biri için kapalılığı, birleşme özelliğini, bir birim elemanı ve tersleri kontrol ederiz.

## Toplama ve çarpma altında sayılar

$\mathbb{Z}$ tam sayıları, $\mathbb{Q}$ rasyonel sayıları, $\mathbb{R}$ gerçek sayıları ve $\mathbb{C}$ karmaşık sayıları toplama altında değişmeli gruplardır. Birim eleman $0$'dır ve $a$'nın tersi $-a$'dır. Birleşme ve değişme özellikleri aritmetik kurallarıdır. Bu gruplar sonsuzdur.

Çarpma altında $0$'ın tersi yoktur. Onu dışarıda bırakın. Sıfırdan farklı rasyonel sayılar $\mathbb{Q}^\times$, sıfırdan farklı gerçek sayılar $\mathbb{R}^\times$ ve sıfırdan farklı karmaşık sayılar $\mathbb{C}^\times$, birim elemanı $1$ ve tersi $1/a$ olan, çarpma altında değişmeli gruplardır. Sıfırdan farklı iki sayının çarpımı sıfırdan farklıdır, bu yüzden kapalılık sağlanır. Pozitif gerçek sayılar $\mathbb{R}_{>0}$ da çarpma altında bir grup oluşturur, $\{1, -1\}$ kümesi de öyle. Sıfırdan farklı tam sayılar oluşturmaz: $2$'nin bunlar arasında tersi yoktur.

## n modülünde tam sayılar

$n \geq 1$ olsun. F1, tam sayıların $n$ modülündeki $[0], [1], \dots, [n - 1]$ kalan sınıflarından oluşan $\mathbb{Z}_n$ kümesini kurdu (@def:residue-class) ve
$$ [a] + [b] = [a + b], \qquad [a] \cdot [b] = [ab] $$
kurallarının temsilcilere bağlı olmadığını gösterdi (@ex:rel-addition-mod-n). Bu kitapta bu küme için $\mathbb{Z}/n$ yazarız. Çoğu zaman parantezleri atar ve $[a]$ sınıfını $\{0, 1, \dots, n - 1\}$ içindeki $a$ sayısı olarak yazarız.

::: example ex:grp-integers-mod-n (Z/n grubu)
$n$ modülündeki sınıflar, toplama altında $n$ mertebeli bir değişmeli grup oluşturur. Birleşme ve değişme özellikleri temsilciler için geçerli olduğundan sınıflar için de geçerlidir: $([a] + [b]) + [c] = [(a + b) + c] = [a + (b + c)] = [a] + ([b] + [c])$. Birim eleman $[0]$'dır ve $[a]$'nın tersi $[-a] = [n - a]$'dır. İki sınıfın toplamı, toplamın $n$'ye bölümünden kalandır.
:::

Bir saatte saatler $\mathbb{Z}/12$'yi oluşturur: saat 7'den sekiz saat sonra saat 3'tür, çünkü $7 + 8 = 15 = 12 + 3$. @fig:grp-clock içindeki resim bu toplamı çizer. $\mathbb{Z}/12$ grubu, bir saat akrebini bir saat işaretinde tutan on iki dönmenin grubudur. @sec:grp-symmetries kısmındaki üçgenin dönüşleri de aynı biçimde $\mathbb{Z}/3$ gibi davranır.

::: figure fig:grp-clock {fig=a3-grp-clock width=0.4}
Bir saat olarak $\mathbb{Z}/12$ grubu. 7'ye 8 eklemek için 7'den saat yönünde sekiz adım gidin: yay 3'te biter, yani $\mathbb{Z}/12$ içinde $7 + 8 = 3$.
:::

Çarpma altında $\mathbb{Z}/n$, $n \geq 2$ için bir grup değildir: $[0]$ sınıfının tersi yoktur, çünkü $[0][b] = [0] \neq [1]$. Başka sınıfların da tersi olmayabilir. $\mathbb{Z}/6$ içinde $[2]$'nin tersi yoktur, çünkü $2b$ çifttir ve hiçbir zaman $6$'nın bir katından $1$ fazla olmaz. F1, hangi sınıfların tersi olduğunu buldu: $n$ ile aralarında asal olan sayıların sınıfları (@prop:inverse-mod-n).

::: definition def:grp-units-mod-n (n modülünde tersinir elemanlar grubu)
$n \geq 2$ olsun. $n$ modülünde **tersinir elemanlar grubu** (group of units)
$$ U(n) = \{ [a] \in \mathbb{Z}/n : \gcd(a, n) = 1 \} $$
kümesidir ve çarpımı $[a][b] = [ab]$ ile verilir. Elemanlarına $n$ modülündeki [tersinir eleman]{.idx}lar denir.
:::

::: lean def:grp-units-mod-n
:::

$\gcd(a, n) = 1$ koşulu, sınıfın $a$ temsilcisine bağlı değildir. Gerçekten, $a' = a + kn$ ise $a'$ ile $n$'nin bir ortak böleni $a$'yı da böler ve karşıtı da geçerlidir.

::: proposition prop:grp-units-group (Tersinir elemanlar bir grup oluşturur)
$n \geq 2$ için $U(n)$, mertebesi $\varphi(n)$ olan bir değişmeli gruptur. Burada $\varphi$ Euler fonksiyonudur.
:::

::: proof
@prop:inverse-mod-n gereğince $U(n)$, $n$ modülünde tersi olan $[a]$ sınıflarının kümesidir; tersi, $[a][x] = [1]$ eşitliğini sağlayan bir $[x]$ sınıfıdır. Kapalılık: $[a]$ ve $[b]$'nin tersleri $[x]$ ve $[y]$ ise $[ab][yx] = [a(by)x] = [ax] = [1]$ olur, yani $[ab]$'nin tersi vardır ve $U(n)$ içindedir. Birleşme ve değişme özellikleri temsilciler için geçerli olduğundan burada da geçerlidir. $[1]$ sınıfı $U(n)$ içindedir ve birim elemandır. $[a]$'nın tersi olan $[x]$'in tersi $[a]$'dır, bu yüzden $[x]$ de $U(n)$ içindedir. Son olarak $U(n)$ içindeki sınıflar, $1 \leq k \leq n$ ve $\gcd(k, n) = 1$ olan $k$ sayılarının sınıflarıdır. $n \geq 2$ olduğundan $n$ sayısının kendisi $n$ ile aralarında asal değildir, bu yüzden bu $k$ sayıları $n$ modülünde farklıdır ve $\varphi(n)$ tanedir (@def:euler-phi).
:::

::: lean prop:grp-units-group
:::

Örneğin $U(10) = \{1, 3, 7, 9\}$, mertebesi $\varphi(10) = 4$'tür ve $3 \cdot 7 = 21 = 1$ olduğundan $3$ ile $7$ birbirinin tersidir. Bir $p$ asalı için sıfırdan farklı her sınıf tersinir bir elemandır ve $U(p)$'nin mertebesi $p - 1$'dir. @fig:grp-units-table içindeki resim, mertebesi $\varphi(15) = 8$ olan $U(15)$'in tablosunu gösterir.

::: figure fig:grp-units-table {fig=a3-grp-units-table width=0.6}
$U(15)$'in tablosu. $a$ satırı ile $b$ sütunundaki eleman, 15 modülünde $ab$'dir. Her satır ve her sütun her tersinir elemanı bir kez içerir. $a$ satırındaki daire içine alınmış $1$, $a^{-1}$ sütunundadır; örneğin $2 \cdot 8 = 16 = 1$. Renkler elemanın mertebesini verir; mertebe @sec:grp-order kısmında tanımlanır: $1$ için gri, $2$ için mavi, $4$ için turuncu.
:::

## Matrisler

A1, matrisleri çarptı ve tersini aldı. Aynı boyuttaki tersinir matrisler, sayı teorisi dışında en çok kullanılan grubu oluşturur.

::: definition def:grp-general-linear (Genel doğrusal grup)
$F$ bir cisim ve $n \geq 1$ olsun. Elemanları $F$ içinde olan tersinir $n \times n$ matrislerin kümesine, matris çarpımıyla birlikte, **genel doğrusal grup** (general linear group) denir ve bu grup $\mathrm{GL}_n(F)$ ile gösterilir.
:::

::: lean def:grp-general-linear
:::

İki tersinir matrisin çarpımı tersinirdir ve $(AB)^{-1} = B^{-1}A^{-1}$ olur (@prop:inverse-product). Matris çarpımı birleşmelidir (@prop:product-rules). $I_n$ birim matrisi grubun birim elemanıdır ve $A^{-1}$ ters matrisi tersidir. Demek ki $\mathrm{GL}_n(F)$ bir gruptur. $n = 1$ için bu grup $F^\times$ grubudur, yani $F$'nin sıfırdan farklı elemanlarının çarpma altındaki grubudur. $n \geq 2$ için değişmeli değildir. Örneğin her cisim üzerinde
$$ \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix} . $$

Bir matris, ancak ve ancak determinantı sıfır değilse tersinirdir (@thm:det-invertible). Bir çarpımın determinantı determinantların çarpımıdır (@thm:det-product). Bu yüzden determinantı $1$ olan matrisler çarpım ve ters altında kapalıdır ve onlar da bir grup oluşturur: [özel doğrusal grup]{.idx} $\mathrm{SL}_n(F)$. Gerçek elemanlı ortogonal $n \times n$ matrisler [ortogonal grup]{.idx} $\mathrm{O}(n)$'yi oluşturur: @prop:orth-matrix-group gereğince ortogonal matrislerin çarpımları ve tersleri ortogonaldir. Düzlemde $\mathrm{O}(2)$, orijin etrafındaki dönmelerden ve orijinden geçen doğrulara göre yansımalardan oluşur (@prop:orth-two-by-two). Bunlar uzaklıkları korur ve @sec:grp-dihedral kısmı, düzgün bir çokgenin simetrilerini bunlar arasında bulur.

İki elemanlı $\mathbb{F}_2$ cismi üzerinde $\mathrm{GL}_2(\mathbb{F}_2)$ sonludur. $\mathbb{F}_2$ üzerinde bir $2 \times 2$ matris, sütunları sıfırdan farklı ve birbirinden farklıysa tersinirdir. İlk sütun için $3$, ikinci sütun için $2$ seçenek vardır, bu yüzden $|\mathrm{GL}_2(\mathbb{F}_2)| = 6$. @exr:grp-gl2-f2 alıştırması, bu grubun bir üçgenin simetrileriyle aynı tabloya sahip olduğunu gösterir.

## Çember grubu

Modülü $1$ olan karmaşık sayılar birim çember üzerindedir. $|zw| = |z||w|$ olduğundan bunlardan ikisinin çarpımının modülü $1$'dir, $1/z = \bar z$'nin modülü de $1$'dir. Bu yüzden çarpma altında değişmeli bir grup oluştururlar: [çember grubu]{.idx}
$$ \mathbb{T} = \{ z \in \mathbb{C} : |z| = 1 \} . $$
$z = \cos\theta + i \sin\theta$ yazın. O zaman $z$ ile çarpmak düzlemi $\theta$ açısı kadar döndürür ve bu tür iki sayıyı çarpmak açılarını toplar. Böylece $\mathbb{T}$, düzlemin orijin etrafındaki dönmelerinin grubudur.

$\mathbb{T}$ içinde, eş ciltteki birim kökler bulunur. $n$. dereceden birim kökler, yani $z^n = 1$ denkleminin çözümleri, $\zeta = \cos(2\pi/n) + i \sin(2\pi/n)$ olmak üzere $k = 0, 1, \dots, n - 1$ için $\zeta^k$ sayılarıdır. İki $n$. dereceden birim kökün çarpımı yine bir $n$. dereceden birim köktür, tersi de öyledir, bu yüzden mertebesi $n$ olan bir grup oluştururlar (@fig:grp-roots-of-unity). $\zeta$ ile çarpmak düzlemi $360/n$ derece döndürür ve köşeleri $\zeta^k$ olan düzgün $n$-geni kendi üzerine taşır.

::: figure fig:grp-roots-of-unity {fig=a3-grp-roots-of-unity width=0.45}
$\zeta = \cos 60^\circ + i \sin 60^\circ$ ile altıncı dereceden birim kökler $1, \zeta, \dots, \zeta^5$. Bunlar bir düzgün altıgenin köşeleridir. $\zeta$ ile çarpmak her birini bir sonrakine döndürür (oklar) ve $\zeta^6 = 1$'dir.
:::

## Klein dörtlü grubu

Kare olmayan bir dikdörtgenin dört simetrisi vardır: birim eleman $e$, $180$ derecelik $h$ dönmesi, yatay eksene göre $a$ yansıması ve düşey eksene göre $b$ yansıması. Tablosu şöyledir:

| | $e$ | $a$ | $b$ | $h$ |
| --- | --- | --- | --- | --- |
| $e$ | $e$ | $a$ | $b$ | $h$ |
| $a$ | $a$ | $e$ | $h$ | $b$ |
| $b$ | $b$ | $h$ | $e$ | $a$ |
| $h$ | $h$ | $b$ | $a$ | $e$ |

Her eleman kendi tersidir ve $e$'den farklı iki farklı elemanın çarpımı üçüncüsüdür. İki eksene göre, hangi sırayla olursa olsun, yansıtmak dikdörtgeni $180$ derece döndürür.

::: definition def:grp-klein-four (Klein dörtlü grubu)
$a^2 = b^2 = c^2 = e$ olan ve $a$, $b$, $c$'den herhangi ikisinin çarpımının üçüncüsü olduğu, 4 mertebeli $\{e, a, b, c\}$ grubuna **Klein dörtlü grubu** (Klein four-group) denir ve bu grup $V_4$ ile gösterilir.
:::

::: lean def:grp-klein-four
:::

Yukarıdaki tablo, $c = h$ ile $V_4$'ün tablosudur. Başka bir kopyası $U(8) = \{1, 3, 5, 7\}$'dir: burada $3^2 = 9 = 1$, $5^2 = 25 = 1$, $7^2 = 49 = 1$ ve $3 \cdot 5 = 15 = 7$. Üçüncü bir kopyası, elemanları $\pm 1$ olan köşegen $2 \times 2$ matrislerin kümesidir. $\mathbb{Z}/4$ gibi, tek bir elemanın diğerlerinin hepsini ürettiği mertebesi 4 olan grubun tablosu farklıdır ve @sec:grp-isomorphic bu farkı kesinleştirir.

::: check chk:grp-examples
1. $U(12)$'nin elemanlarını sıralayın ve her birinin tersini bulun.
2. Determinantı $2$ olan $2 \times 2$ gerçek matrislerin kümesi, çarpım altında bir grup mudur?
3. $1$, $-1$, $i$, $-i$ sayılarından hangileri dördüncü dereceden birim köklerdir? Çarpma altında bir grup oluştururlar mı?
:::
