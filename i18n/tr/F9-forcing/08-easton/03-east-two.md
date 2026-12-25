---
title: İki kardinal ve sıraları
source: content/F9-forcing/08-easton/03-east-two.md
source_hash: "35e5bf6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$'de GCH doğru olsun. Aynı kardinallere sahip olan ve $2^{\aleph_0} = \aleph_3$ ile $2^{\aleph_1} = \aleph_5$ eşitliklerini sağlayan bir genişleme istiyoruz. Bu iki değerin her biri için bir kısmi sıralı küme vardır, bu yüzden iki kez zorlarız. Hangisi önce gelir? Daha küçük olan $\aleph_0$ kardinaliyle başlamak doğal görünür. Deneyelim.

## Önce gerçek sayılar

*Adım 1.* $\mathbb{P}_0 = \operatorname{Fn}(\omega_3 \times \omega, 2)$ olsun ve $G_0$, $M$ üzerinde $\mathbb{P}_0$ için jenerik olsun. $\kappa = \aleph_0$ ve $\lambda = \aleph_3$ alınırsa, @thm:east-one gereğince $M[G_0]$ modelinin kardinalleri $M$'nin kardinalleridir ve bu model şunu sağlar:
$$ 2^{\aleph_0} = 2^{\aleph_1} = 2^{\aleph_2} = \aleph_3 , \qquad 2^{\aleph_3} = \aleph_4 , \qquad 2^{\aleph_4} = \aleph_5 . $$

*Adım 2.* Şimdi $\omega_1$'in $\aleph_5$ tane alt kümesini istiyoruz. $M[G_0]$'da $\operatorname{Fn}(\omega_5 \times \omega_1, 2, \omega_1)$ kısmi sıralı kümesini alırız. Bunun koşulları sayılabilirdir ve 0 ile 1'lerden oluşan $2^{\aleph_0} = \aleph_3$ tane sayılabilir dizi vardır. Bu, @ex:pcar-lost içindeki durumdur. Jenerik fonksiyonun ilk satırı $2^\omega \cap M[G_0]$ içindeki bütün dizilerden geçer. Böylece $\omega_1$ adımda $\aleph_3$ tane gerçek sayıyı listeler ve $\aleph_2$ ile $\aleph_3$ kardinalleri kaybolur.

Öbür sırada hiçbir şey ters gitmez. Sıradaki önerme tam olarak ne olduğunu söyler. Önermenin ifadesinde ve ispatında $\omega_n$ her zaman $\omega_n^M$ ordinalidir.

::: proposition prop:east-order (İki adımın sırası)
$M$'de GCH doğru olsun, $\mathbb{P}_0 = \operatorname{Fn}(\omega_3 \times \omega, 2)$ ve $\mathbb{P}_1 = \operatorname{Fn}(\omega_5 \times \omega_1, 2, \omega_1)^M$ olsun.

1. *Önce gerçek sayılar.* $G_0$, $M$ üzerinde $\mathbb{P}_0$ için jenerik olsun, $\mathbb{Q} = \operatorname{Fn}(\omega_5 \times \omega_1, 2, \omega_1)^{M[G_0]}$ olsun ve $K$, $M[G_0]$ üzerinde $\mathbb{Q}$ için jenerik olsun. O zaman $M[G_0][K]$'nin kardinalleri, $\omega_2$ ve $\omega_3$ dışında $M$'nin kardinalleridir. $M[G_0][K]$'de $\omega_4$ ordinali ikinci sayılamaz kardinaldir, $\omega_5$ üçüncüsüdür ve $2^{\aleph_0} = \aleph_1$ ile $2^{\aleph_1} = \aleph_3$ doğrudur.
2. *Önce $\omega_1$'in alt kümeleri.* $H$, $M$ üzerinde $\mathbb{P}_1$ için jenerik olsun ve $G$, $M[H]$ üzerinde $\mathbb{P}_0$ için jenerik olsun. O zaman $M$ ve $M[H][G]$ aynı kardinallere ve kofinalitelere sahiptir. $M[H][G]$'de $2^{\aleph_0} = \aleph_3$ ve $2^{\aleph_1} = 2^{\aleph_2} = 2^{\aleph_3} = 2^{\aleph_4} = \aleph_5$ olur.
:::

::: proof
*Madde 1, kardinaller.* $M[G_0]$ modeli üzerinde çalışırız. Orada $\mathbb{Q}$, @lem:pcar-fn-closed gereğince $\omega_1$-kapalıdır. Bu yüzden $\omega_1$ korunur ve yeni gerçek sayı yoktur. $g_0 : \omega_1 \to 2$, $\bigcup K$'nin ilk satırı olsun. $x \in 2^\omega \cap M[G_0]$ olsun. Bir koşul sayılabilirdir, bu yüzden bir $\gamma < \omega_1$ limit ordinali için $x$'i $0$ satırında $\gamma + n$ yerlerine yazan bir koşula genişletilebilir. Demek ki böyle her $x$, en az bir $\gamma$ için $(g_0(\gamma + n))_{n \in \omega}$ dizisidir. Bu, $M[G_0][K]$'de $\omega_1$'in bir alt kümesinden $2^\omega \cap M[G_0]$ üzerine örten bir fonksiyon verir. $M[G_0]$'da bu kümenin büyüklüğü $\omega_3$'tür. Bu yüzden $\omega_2$ ve $\omega_3$'ün büyüklüğü $M[G_0][K]$'de $\aleph_1$'dir ve bu kardinaller kaybolur.

$M[G_0]$'da $2^{<\omega_1} = \aleph_3$ olur. @cor:pcar-fn gereğince $\mathbb{Q}$ kısmi sıralı kümesi $\omega_4$-zincir koşulunu sağlar ve @thm:pcar-cc gereğince $\omega_4$'ten itibaren bütün kardinaller korunur. Demek ki kaybolanlar tam olarak $\omega_2$ ve $\omega_3$'tür.

*Madde 1, kuvvetler.* $M[G_0][K]$'nin gerçek sayıları $M[G_0]$'ın gerçek sayılarıdır ve artık büyüklükleri $\aleph_1$'dir. Bu yüzden $2^{\aleph_0} = \aleph_1$ olur. $\bigcup K$'nin satırları $\omega_1$'in birbirinden farklı alt kümeleridir ve bunlardan $|\omega_5|$ tane vardır. Şimdi $\omega_5$ üçüncü sayılamaz kardinaldir, bu yüzden $2^{\aleph_1} \ge \aleph_3$ olur.

Üst sınır için $M[G_0]$'da hesap yaparız. Hausdorff formülü (@thm:cof-hausdorff) şunu verir:
$$ \aleph_5^{\aleph_0} = \aleph_5 \cdot \aleph_4 \cdot \aleph_3^{\aleph_0} = \aleph_5, \qquad \aleph_5^{\aleph_3} = \aleph_5 \cdot \aleph_4 \cdot \aleph_3^{\aleph_3} = \aleph_5 \cdot 2^{\aleph_3} = \aleph_5 , $$
çünkü $\aleph_3^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = \aleph_3$. Bu yüzden $|\mathbb{Q}| \le \aleph_5$ olur. @prop:pcar-power-bound önermesini $M[G_0]$'ın $\omega_3$ kardinaliyle kullanırız. Genişlemede $\mathcal{P}(\omega_3)$ kümesinin en çok $|\omega_5|$ elemanı vardır. Orada $\omega_3$'ün büyüklüğü $\aleph_1$'dir ve $|\omega_5| = \aleph_3$ olur. Bu yüzden $2^{\aleph_1} \le \aleph_3$ olur.

*Madde 2.* $\kappa = \aleph_1$ ve $\lambda = \aleph_5$ alınırsa, @thm:east-one gereğince $M[H]$ modelinin kardinalleri ve kofinaliteleri $M$'ninkilerdir. Bu modelde CH doğrudur ve $1 \le n \le 4$ için $2^{\aleph_n} = \aleph_5$ olur. $\operatorname{Fn}(\omega_3 \times \omega, 2)$ kümesi $M$'de ve $M[H]$'de aynıdır, çünkü elemanları sonludur. Bu küme, ZFC'nin her modelinde olduğu gibi, $M[H]$'de de ccc'yi sağlar. Bu yüzden ikinci adım da kardinalleri ve kofinaliteleri korur. Bu adım $\aleph_3$ tane farklı gerçek sayı verir, dolayısıyla $2^{\aleph_0} \ge \aleph_3$ olur.

Güzel adları yeniden, bu kez $M[H]$'de sayarız. Hausdorff formülü gereğince şunlar doğrudur:
$$ \aleph_3^{\aleph_0} = \aleph_3 \cdot \aleph_2 \cdot \aleph_1^{\aleph_0} = \aleph_3 \cdot 2^{\aleph_0} = \aleph_3, \qquad \aleph_3^{\aleph_n} \le (2^{\aleph_n})^{\aleph_n} = \aleph_5 \text{ şu değerler için: } 1 \le n \le 4 . $$
@prop:pcar-power-bound gereğince $M[H][G]$ modeli $2^{\aleph_0} \le \aleph_3$ eşitsizliğini ve $1 \le n \le 4$ için $2^{\aleph_n} \le \aleph_5$ eşitsizliğini sağlar. Öbür yönde, $\omega_1$'in $M[H]$'deki $\aleph_5$ tane alt kümesi hâlâ oradadır, bu yüzden $2^{\aleph_1} \ge \aleph_5$ olur. Sıra yasası $n = 2, 3, 4$ için değerleri verir. @fig:east-order iki sırayı karşılaştırır.
:::

::: figure fig:east-order {fig=f9-east-order width=0.95}
İki sıra. Solda: önce gerçek sayılar gelir, sonra yeni modelin kısmi sıralı kümesi $\aleph_2$ ve $\aleph_3$'ü yok eder. $M$'nin $\aleph_4$ ve $\aleph_5$ kardinalleri yeni numaralar alır. Sağda: önce $\omega_1$'in alt kümeleri gelir ve bütün kardinaller ayakta kalır.
:::

::: example ex:east-powers (İyi modelde başka kuvvetler)
$N = M[H][G]$ modelinde $2^{\aleph_0} = \aleph_3$ ve $2^{\aleph_1} = \aleph_5$ olur. Bu iki değer başka birçok kuvveti şimdiden belirler. $N$'de hesap yaparız.

- $\aleph_2^{\aleph_0} = \aleph_3$. İki sınır şudur: $2^{\aleph_0} \le \aleph_2^{\aleph_0} \le \aleph_3^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$.
- $\aleph_4^{\aleph_1} = \aleph_5$. Aynı yolla $2^{\aleph_1} \le \aleph_4^{\aleph_1} \le (2^{\aleph_1})^{\aleph_1} = 2^{\aleph_1}$ olur.
- $\aleph_4^{\aleph_0} = \aleph_4$. Burada $\aleph_4 > 2^{\aleph_0}$ olur ve ilk maddenin sınırları uygulanamaz. Hausdorff formülü $\aleph_4^{\aleph_0} = \aleph_4 \cdot \aleph_3^{\aleph_0} = \aleph_4 \cdot \aleph_3$ verir.
:::

## Eski modelin kısmi sıralı kümesi

İyi sırada her iki kısmi sıralı küme de $M$'den gelir, çünkü $\mathbb{P}_0$ her iki modelde aynı kümedir. Bu yüzden @thm:pcar-product uygulanır. $G \times H$ filtresi $M$ üzerinde $\mathbb{P}_0 \times \mathbb{P}_1$ için jeneriktir ve şu eşitlikler doğrudur:
$$ M[H][G] = M[G \times H] = M[G][H] . $$
Dolayısıyla önce $\mathbb{P}_0$ ile, sonra $\mathbb{P}_1$ ile de zorlayabiliriz. Bu, iyi modeli verir. Demek ki adımların sırası kendi başına zarar vermez. Madde 1'deki zarar ikinci kısmi sıralı kümenin seçiminden geldi. $\mathbb{Q}$ kısmi sıralı kümesi $M[G_0]$'ın yeni gerçek sayılarını taşıyan koşullar içerir, $\mathbb{P}_1$ ise yalnızca $M$'nin gerçek sayılarını taşıyan koşulları içerir.

Ama şimdi $\mathbb{P}_1$, $M[G]$ modeli için tuhaf bir kısmi sıralı kümedir. $M$'de $\omega_1$-kapalıdır. $M[G]$'de değildir. $c \in 2^\omega$, $M[G]$'de olan ama $M$'de olmayan bir gerçek sayı olsun ve $p_n$, $k < n$ için $p_n(0, k) = c(k)$ olan koşul olsun. Her $p_n$ sonlu bir fonksiyondur, bu yüzden $\mathbb{P}_1$'dedir. $(p_n)_{n \in \omega}$ dizisi azalandır. Bir $q \in \mathbb{P}_1$ alt sınırı $M$'de bir fonksiyon olurdu ve $c \in M$ sonucunu verirdi. Demek ki alt sınır yoktur.

@thm:pcar-closed, $\mathbb{P}_1$'in $M$'ye hiç gerçek sayı eklemediğini söyler. Peki $M[G]$'ye gerçek sayı ekler mi? @thm:pcar-closed teoremini $M[G]$ için kullanamayız. Önermenin 2. maddesi $M[G \times H]$'de en çok $\aleph_3$ tane gerçek sayı sayar ve bu da bir cevap değildir: yeni bir gerçek sayı yine de bunlardan biri olabilir. Cevap hayırdır ve bu cevap, bu iki kısmi sıralı kümeyle hiçbir ilgisi olmayan bir nedenle geçerlidir.

::: check chk:east-two
1. Kötü sırada, ikinci kısmi sıralı küme $M[G_0]$'ın $\operatorname{Fn}(\omega_5 \times \omega_2, 2, \omega_2)$ kısmi sıralı kümesi olsun. Hangi kardinaller kaybolur?
2. Madde 1'deki kötü modelde $2^{\aleph_2}$ değerini bulun; burada $\aleph_2$, $\omega_4^M$ kardinalidir.
3. $2^{\aleph_0} = \aleph_2$, $2^{\aleph_1} = \aleph_4$ ve $2^{\aleph_2} = \aleph_4$ istiyoruz. Hangi adımlara, hangi sırayla ihtiyacınız var?
4. $N$'de $\aleph_7^{\aleph_1}$ değerini hesaplayın.
:::
