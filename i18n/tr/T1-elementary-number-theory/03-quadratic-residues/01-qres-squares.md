---
title: Bir asal modülünde kareler
source: content/T1-elementary-number-theory/03-quadratic-residues/01-qres-squares.md
source_hash: "d4647fc1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm boyunca $p$ tek sayı olan bir asaldır. 2 asalı basittir, çünkü her tam sayı 2 modülünde $\equiv 0$ ya da $1 \equiv 1^2$ olur.

::: definition def:qres-residue (Karesel kalan)
$p$ tek sayı olan bir asal ve $a$, $p \nmid a$ koşulunu sağlayan bir tam sayı olsun. $x^2 \equiv a \pmod p$ denkliğinin bir çözümü varsa $a$'ya $p$ modülünde **karesel kalan** (quadratic residue), hiç çözümü yoksa $p$ modülünde **karesel kalan olmayan** (quadratic nonresidue) denir.
:::

::: lean def:qres-residue
:::

$p$'nin katları ne kalandır ne de kalan olmayan. $a$'nın kalan olup olmadığı yalnızca $p$ modülündeki sınıfına bağlıdır, bu yüzden $1, \dots, p - 1$ sınıflarını listeleriz. 13 modülünde kalanlar, @fig:qres-opening içindeki resimde olduğu gibi 1, 3, 4, 9, 10, 12'dir. 17 modülünde $1, \dots, 8$ sayılarının kareleri $1, 4, 9, 16, 8, 2, 15, 13$'tür, bu yüzden kalanlar şunlardır:
$$
1, 2, 4, 8, 9, 13, 15, 16,
$$
kalan olmayanlar ise 3, 5, 6, 7, 10, 11, 12, 14'tür. Her iki durumda da tersinir elemanların yarısı kalandır.

::: proposition prop:qres-half (Tersinir elemanların yarısı karedir)
$p$ tek sayı olan bir asal olsun. $1, \dots, p - 1$ arasında tam olarak $(p - 1)/2$ karesel kalan vardır; bunlar $1^2, 2^2, \dots, \bigl(\frac{p-1}{2}\bigr)^2$ sayılarının sınıflarıdır. Her $a$ kalanının $p$ modülünde tam olarak iki karekökü vardır ve bunlar $x$ ve $-x$ biçimindedir.
:::

::: proof
$x^2 \equiv y^2 \pmod p$ ise $p \mid (x - y)(x + y)$ olur, bu yüzden Öklid lemması gereğince $y \equiv x$ ya da $y \equiv -x$ olur. $p$ tek sayı olduğundan $p \nmid x$ için $x \not\equiv -x$ olur; dolayısıyla her kalanın tam olarak iki kökü vardır: $\pm x$. Her tersinir eleman, $1 \leq x \leq (p - 1)/2$ koşulunu sağlayan bir $x$ için $\equiv \pm x$ olur. Demek ki kalanlar bu $x$ sayılarının kareleridir ve bunlar birbirinden farklıdır, çünkü bu aralıktaki iki farklı $x, y$ için $x \not\equiv \pm y$ olur.
:::

İspat, 13 modülündeki kareler tablosunun iki uçtan neden aynı okunduğunu da açıklar: $(p - x)^2 \equiv x^2$. $p$ modülündeki kalanları listelemek için yalnızca $1, \dots, (p - 1)/2$ sayılarının karesini alın.

## Kalanlar ve ilkel kökler

Bir ilkel kök, tersinir elemanları bir anda kalanlara ve kalan olmayanlara ayırır. $g$, $p$ modülünde bir ilkel kök olsun (@thm:ord-primitive-p). Her tersinir eleman, $0 \leq k < p - 1$ koşulunu sağlayan tek bir $k$ için $g^k$ biçimindedir; bu $k$ elemanın indeksidir.

::: proposition prop:qres-even-index (Kalanlar çift kuvvetlerdir)
$g$, tek sayı olan bir $p$ asalı modülünde bir ilkel kök olsun. $g^k$ tersinir elemanı ancak ve ancak $k$ çift ise karesel kalandır. Bunun sonucu olarak:

1. iki kalanın çarpımı kalandır;
2. bir kalanla bir kalan olmayanın çarpımı kalan olmayandır;
3. iki kalan olmayanın çarpımı kalandır.
:::

::: proof
$g^0, g^2, \dots, g^{p-3}$ çift kuvvetleri karedir ve bunlardan $(p - 1)/2$ tane vardır. $g$'nin mertebesi $p - 1$ olduğundan bunlar birbirinden farklıdır. @prop:qres-half gereğince tam olarak $(p - 1)/2$ kalan vardır; demek ki kalanların hepsi bunlardır ve üssü tek sayı olan kuvvetler kalan olmayanlardır. Tersinir elemanlar çarpılınca indeksler toplanır (@prop:ord-index-rules) ve iki indeksin toplamı ancak ve ancak ikisi de çift sayı ya da ikisi de tek sayı ise çift sayıdır.
:::

Bu, @thm:ord-power-residue teoreminin $k = 2$ durumudur. 13 modülünde 2 bir ilkel köktür ve kuvvetleri $1, 2, 4, 8, 3, 6, 12, 11, 9, 5, 10, 7$'dir. Çift sıradakiler yine kalanları verir: $1, 4, 3, 12, 9, 10$. Üçüncü kural ilk bakışta şaşırtıcıdır: 13 modülünde kalan olmayan 2 ile 5'in çarpımı 10'dur ve bu bir kalandır, çünkü $6^2 = 36 \equiv 10$.

::: pitfall pit:qres-composite (Üçüncü kural bir asal ister)
Bileşik bir sayı modülünde üçüncü kural bozulabilir. 15 modülünde tersinir elemanların kareleri yalnızca 1 ve 4'tür. Bu yüzden 2 ve 7 tersinir elemanların karesi değildir, çarpımları 14 de değildir. Kurallar $p$ modülünde geçerlidir, çünkü tersinir elemanlar tek bir ilkel kökün kuvvetleridir ve bunların yarısı karedir.
:::

@fig:qres-pattern içindeki resim, 60'tan küçük asallar için kalanları gösterir. Her satırın yarısı koyudur. $p \equiv 1 \pmod 4$ için her satır iki uçtan aynı okunur, yani $a$ ile $p - a$ ya ikisi birden kalandır ya da ikisi birden kalan olmayandır. $p \equiv 3 \pmod 4$ için iki uç birbirinin tersidir. @sec:qres-minus-one-two kısmı bunu açıklar: $-1$ ancak ve ancak $p \equiv 1 \pmod 4$ ise kalandır ve $p - a \equiv (-1) \cdot a$ olur. Bu simetri dışında hiçbir örüntü görünmez; @sec:qres-sums kısmında buna geri dönülür.

::: figure fig:qres-pattern {fig=t1-qres-pattern width=0.95}
$p < 60$ olan ve tek sayı olan $p$ asalları modülünde karesel kalanlar. $p$ satırında her $a = 1, \dots, p - 1$ için bir hücre vardır: kalan için koyu, kalan olmayan için açık renkli. $p \equiv 1 \pmod 4$ asalları turuncudur ve satırları ortaya göre simetriktir.
:::

::: check chk:qres-squares
1. 11 modülünde ve 19 modülünde karesel kalanları listeleyin.
2. 17 modülünde 3 bir ilkel köktür. 3, 9, 10 ve 13 sayılarından hangileri kalandır? $3^2 = 9$, $3^3 \equiv 10$ ve $3^4 \equiv 13$ kuvvetlerini kullanın.
3. 23 modülünde 5 kalan olmayan, 2 ise kalandır. 10 kalan mıdır? Ya 25?
:::
