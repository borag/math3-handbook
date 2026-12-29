---
title: Bütün asal cisimlerden yapılmış bir cisim
source: content/F8-model-theory/03-ultraproducts/01-ulpr-opening.md
source_hash: "1103ed09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her $p$ asalı bir $\mathbb{F}_p$ sonlu cismi verir. Bu kısım bunların hepsinden bir cisim yapar ve onda hangi cümlelerin doğru olduğunu sorar.

## Her asal için bir kalan

$P$ asal sayıların kümesi, $U$ da $P$ üzerinde esas olmayan bir ultrafiltre olsun. F2, bir küme üzerindeki ultrafiltreyi alt kümelerin Boole cebri aracılığıyla, F3 ise bir filtre olarak tanımlar (@def:club-ultrafilter). İkisi de aynı anlama gelir: $\emptyset$ kümesini içermeyen, sonlu kesişimler ve üst kümeler altında kapalı olan ve her $S \subseteq P$ için $S$'yi ya da $P \setminus S$'yi içeren, $P$'nin alt kümelerinden oluşan bir $U$ kümesi. Her sonsuz küme üzerinde böyle bir ultrafiltre vardır (@thm:club-ultrafilter-exists). $U$ esas olmadığından hiçbir sonlu küme içermez, dolayısıyla tümleyeni sonlu olan her kümeyi içerir.

Bir önermenin doğru olduğu asalların kümesi $U$ içindeyse, önerme *$U$'ya göre hemen hemen bütün $p$ için* doğrudur. Şu cismi alalım:
$$ \mathbb{K} = \prod_{p \in P} \mathbb{F}_p / U . $$
$\mathbb{K}$'nin bir elemanı, her $p$ için $a(p) \in \mathbb{F}_p$ olan, $P$ üzerindeki bir $a$ fonksiyonunun $[a]$ sınıfıdır. $a$ ve $b$ fonksiyonları, $U$'ya göre hemen hemen bütün $p$ için $a(p) = b(p)$ ise aynı sınıftadır. Sınıfları her asalda toplar ve çarparız: $[a] + [b] = [a + b]$ ve $[a] \cdot [b] = [a \cdot b]$.

::: example ex:ulpr-five-entries (İki sınıfın toplamı, beş terimle)
$p$, $2, 3, 5, 7, 11, \dots$ listesindeki $n$ numaralı asal ise $a(p) = n$ olsun. Ayrıca $b(p) = p - 1$ olsun; ikisini de $p$ modülünde alalım. İlk beş terim şöyledir.

| $p$ | 2 | 3 | 5 | 7 | 11 |
| --- | --- | --- | --- | --- | --- |
| $a(p)$ | 1 | 2 | 3 | 4 | 5 |
| $b(p)$ | 1 | 2 | 4 | 6 | 10 |
| $a(p) + b(p)$ | 0 | 1 | 2 | 3 | 4 |
| $a(p) \cdot b(p)$ | 1 | 1 | 2 | 3 | 6 |

Burada $[b] = -1$ olur, çünkü her $p$ için $b(p) + 1 = 0$'dır. Demek ki üçüncü satır $[a] - 1$'i, dördüncü satır $-[a]$'yı verir. $a$'nın ilk üç terimini $0$ ile değiştirirsek toplamın ilk üç terimi $1, 2, 4$ olur. Toplamın sınıfı aynı kalır, çünkü yalnızca sonlu sayıda terim değişmiştir.

$[a]$ elemanı bir tam sayı değildir: bir $m$ tam sayısı için $\mathbb{F}_p$ içinde $a(p) = m$ eşitliği yalnızca sonlu sayıda $p$ için geçerlidir. Gerçekten de $n$ numaralı $p$ asalı için $0 < n < p$ olur. $p > \lvert m \rvert$ ise $n = m$ ya da $n = p + m$ olur. Birincisi en çok bir $p$ için olur. İkincisi $p - n = -m$ der ve bu, sonlu sayıda $p$ için olur, çünkü $p - n$ farkı, tek sayı olan her asaldan bir sonrakine geçerken en az 1 artar.
:::

## Yeni cisimde ne doğrudur

Łoś teoremi (@thm:lsk-los) gereğince bir $\sigma$ cümlesi, ancak ve ancak $\{p \in P : \mathbb{F}_p \models \sigma\}$ kümesi $U$ içindeyse $\mathbb{K}$ içinde doğrudur. Özel olarak $\sigma$, sonlu sayıda $p$ dışında bütün $p$ için $\mathbb{F}_p$ içinde doğruysa $\mathbb{K}$ içinde de doğrudur.

::: example ex:ulpr-characteristic (Karakteristik sıfır)
Cisim aksiyomları, halkaların $\{0, 1, +, -, \cdot\}$ dilinde sonlu sayıda cümledir. Her $\mathbb{F}_p$ içinde doğrudurlar, dolayısıyla $\mathbb{K}$ bir cisimdir.

$\exists x \, (x \cdot (1 + 1) = 1)$ cümlesi $\mathbb{F}_2$ içinde yanlış, öbür her $\mathbb{F}_p$ içinde doğrudur. Dolayısıyla $\mathbb{K}$ içinde doğrudur: $1 + 1$ elemanının bir tersi vardır. Bu, @fig:ulpr-opening içindeki $h$ listesidir. Aynı biçimde $q$ bir asal olsun ve $\chi_q$, $q$ tane $1$ teriminin toplamının $0$ olduğunu söyleyen cümle olsun. Bu cümle $\mathbb{F}_q$ içinde doğrudur ve başka hiçbir $\mathbb{F}_p$ içinde doğru değildir. $\{q\}$ kümesi $U$ içinde değildir, bu yüzden $\chi_q$, $\mathbb{K}$ içinde yanlıştır. Bu her $q$ için geçerlidir, dolayısıyla $\mathbb{K}$'nin karakteristiği 0'dır ve $\mathbb{K}$, $\mathbb{Q}$ cismini içerir.
:::

Demek ki karakteristiği 0 olan bir cisim, bütün sonlu cisimlerin sağladığı her cümleyi sağlayabilir. Örneğin sonlu bir cismin, izomorfizma farkıyla, her dereceden tam olarak bir genişlemesi vardır ve Kısım 3.7 bu olguyu bir cümleler listesi olarak yazar. Bu yüzden $\mathbb{K}$'nin her dereceden tam olarak bir genişlemesi vardır. $\mathbb{Q}$ cismi farklıdır: 2. dereceden sonsuz sayıda genişlemesi vardır.

## Ultrafiltreye bağlı bir cümle

$-1$, $\mathbb{K}$ içinde bir kare midir? $\mathbb{F}_p$ içinde cevap, @fig:ulpr-squares içinde görüldüğü gibi, $p$ ile değişir.

::: figure fig:ulpr-squares {fig=f8-ulpr-squares width=0.9}
60'tan küçük asallar. Dolu kutular, $-1$'in $\mathbb{F}_p$ içinde bir kare olduğu $p$ asallarını içerir: 2 asalını ve $4k + 1$ biçimindeki asalları. Boş kutular $4k + 3$ biçimindeki asalları içerir. İki tür de sonu gelmeden sürer ve resim hangi türün $U$ içinde olduğunu söylemez.
:::

::: proposition prop:ulpr-minus-one ($-1$'in karekökü)
1. $-1$, ancak ve ancak $p = 2$ ise ya da $p$, $4k + 1$ biçimindeyse $\mathbb{F}_p$ içinde bir karedir.
2. Bu asalların $S$ kümesi ve onun $P$ içindeki tümleyeni sonsuzdur.
3. $P$ üzerinde esas olmayan öyle $U$ ve $V$ ultrafiltreleri vardır ki $-1$, $\prod_p \mathbb{F}_p / U$ içinde bir karedir ve $\prod_p \mathbb{F}_p / V$ içinde bir kare değildir.
:::

::: proof
1. $\mathbb{F}_2$ içinde $-1 = 1 = 1^2$ olur. $p$ tek sayı olsun. $\mathbb{F}_p^\times$ grubu devirlidir, mertebesi çift olan $p - 1$ sayısıdır (@prop:ffld-generators) ve $-1$ onun mertebesi 2 olan tek elemanıdır. $s^2 = -1$ ise $s$'nin mertebesi 4'tür, dolayısıyla 4, $p - 1$'i böler. Tersine, $p = 4k + 1$ olsun ve $g$ bir üreteç olsun. O zaman $g^{2k}$'nin mertebesi 2'dir, dolayısıyla $(g^k)^2 = -1$ olur.
2. $n \geq 2$ olsun. $(n!)^2 + 1$ sayısının bir $p$ asal çarpanı vardır. O zaman $p > n$ olur ve $n!$, $p$ modülünde $-1$'in bir kareköküdür, dolayısıyla $p \in S$. $4 \cdot n! - 1$ sayısı tek sayıdır. Bütün asal çarpanları $4k + 1$ biçiminde olsaydı çarpımları da bu biçimde olurdu, ama $4 \cdot n! - 1$ sayısı $4k + 3$ biçimindedir. Demek ki $4k + 3$ biçiminde bir $p$ asal çarpanı vardır ve $p > n$ olur. $n$ keyfî olduğundan iki küme de sonsuzdur.
3. $\mathcal{X}$, $S$'yi ve $P$'nin tümleyeni sonlu olan bütün alt kümelerini içersin. $\mathcal{X}$'in sonlu sayıda elemanının bir kesişimi, sonlu sayıda nokta dışında $S$'yi içerir, dolayısıyla boş değildir. @lem:lsk-fip gereğince bir $U \supseteq \mathcal{X}$ ultrafiltresi vardır. Bu ultrafiltre her noktanın tümleyenini içerir, dolayısıyla esas değildir. Łoś teoremi ve $S \in U$ gereğince $\exists x \, (x \cdot x + 1 = 0)$ cümlesi ultraçarpımda doğrudur. $S$ yerine $P \setminus S$ ile aynı argüman $V$'yi verir.
:::

Demek ki “bütün $\mathbb{F}_p$ cisimlerinin ultraçarpımı” sözünün $U$ olmadan bir anlamı yoktur ve 3. maddedeki iki cisim izomorf değildir. $U$'nun var olduğunun ispatı seçim aksiyomunu kullanır ve her asal kümesinin $U$ içinde olup olmadığına karar veren hiçbir kural vermez.

::: pitfall pit:ulpr-infinite-not-large (Sonsuz bir kümenin büyük olması gerekmez)
Sonsuz sayıda $\mathbb{F}_p$ içinde doğru olan bir cümlenin $\mathbb{K}$ içinde doğru olması gerekmez. Esas olmayan bir $U$ için “sonlu sayıda $p$ dışında bütün $p$” yeterlidir, “sonsuz sayıda $p$” ise gereklidir. İkisinin arasında ultrafiltre karar verir.
:::

::: check chk:ulpr-opening
1. $p < 100$ için $a(p) = 1$ ve $p > 100$ için $a(p) = 0$ olsun. $[a]$, $\mathbb{K}$'nin hangi elemanıdır?
2. $x^2 = -1$ denkleminin $\mathbb{K}$ içinde kaç çözümü olabilir?
3. $W$, 5 asalının esas ultrafiltresi olsun. $\prod_p \mathbb{F}_p / W$ hangi cisimdir? $-1$ onda bir kare midir?
:::
