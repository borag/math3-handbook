---
title: Çarpanlara ayırmanın başarısız olduğu yer
source: content/A4-rings/04-factorization-domains/07-ufd-failure.md
source_hash: "4fcdc035"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}[\sqrt{-5}]$ halkasında sıfırdan farklı, tersinir olmayan her eleman indirgenemez elemanların çarpımıdır (@exr:ufd-factor-length), ama bu çarpım tek türlü değildir (@prop:ufd-sqrt-minus-five). Bu kısım bu türden üç halkaya ve Kummer ile Dedekind'in bulduğu çözüme bakar.

## Elemanların yerine idealler

$\mathbb{Z}[\sqrt{-5}]$ halkasında şu idealleri alalım:
$$ P = (2, 1 + \sqrt{-5}), \qquad Q = (3, 1 + \sqrt{-5}), \qquad Q' = (3, 1 - \sqrt{-5}) . $$
Bu ideallerin hiçbiri esas değildir. $P$'nin bir üreteci $2$'yi ve $1 + \sqrt{-5}$'i böler, dolayısıyla normu $4$'ü ve $6$'yı böler. Normu $2$ olamaz. Norm $1$ ise $P$'yi bütün halka yapar, oysa $P$'nin indeksi 2'dir (@exr:ufd-3-sqrt-minus-five). $9$ ve $6$ ile aynı akıl yürütme $Q$ ve $Q'$ için de işler.

::: example ex:ufd-ideal-factorization (6'nın ideal çarpanları)
Bu ideallerin çarpımları esastır:
$$ P^2 = (2), \qquad QQ' = (3), \qquad PQ = (1 + \sqrt{-5}), \qquad PQ' = (1 - \sqrt{-5}) . $$
İlki için $P^2$, üreteç ikililerinin çarpımlarıyla üretilir:
$$ P^2 = \bigl( 4, \; 2 + 2\sqrt{-5}, \; (1 + \sqrt{-5})^2 \bigr) = \bigl( 4, \; 2 + 2\sqrt{-5}, \; -4 + 2\sqrt{-5} \bigr) . $$
Her üreteç $2$'nin katıdır, bu yüzden $P^2 \subseteq (2)$. Ayrıca $(2 + 2\sqrt{-5}) - (-4 + 2\sqrt{-5}) - 4 = 2$, dolayısıyla $2 \in P^2$. Öbür üç çarpım benzerdir (@exr:ufd-3-sqrt-minus-five).
:::

Böylece $6$'nın iki çarpanlara ayrılışı, aynı dört ideal çarpanın iki farklı gruplanışıdır:
$$ (6) = (2)(3) = P^2 \cdot QQ' = (PQ)(PQ') = (1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
$P$, $Q$ ve $Q'$ idealleri maksimaldir ve bölüm halkaları $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_3$'tür. $2$, $3$ ve $1 \pm \sqrt{-5}$ elemanları indirgenemezdir ama asal değildir, çünkü üreteci olmayan iki idealin çarpımıdırlar. Dedekind, her cebirsel tam sayılar halkasında sıfırdan farklı her idealin asal ideallerin çarpımı olarak tek bir biçimde yazıldığını ispatladı. T2 Cebirsel Sayı Teorisi bu teoremi ispatlar.

## Fazla küçük bir halka

$\mathbb{Z}[\sqrt{-3}]$ halkası başka türlü başarısız olur. Burada
$$ 4 = 2 \cdot 2 = (1 + \sqrt{-3})(1 - \sqrt{-3}) . $$
Norm $N(a + b\sqrt{-3}) = a^2 + 3b^2$'dir ve hiçbir elemanın normu 2 değildir. Bu yüzden $2$ ve normu 4 olan $1 \pm \sqrt{-3}$ indirgenemezdir. Tersinir elemanlar $\pm 1$'dir, dolayısıyla $1 + \sqrt{-3}$, $2$'nin ilişkili elemanı değildir ve $4$'ün iki çarpanlara ayrılışı vardır.

Şimdi $\omega = (-1 + \sqrt{-3})/2$ olsun; bu, $x^2 + x + 1$'in bir köküdür. *Eisenstein tam sayıları* halkası $\mathbb{Z}[\omega]$, $\mathbb{Z}[\sqrt{-3}]$'ü indeksi 2 olan bir alt halka olarak içerir. Altı tersinir elemanı $\pm 1, \pm \omega, \pm \omega^2$'dir ve
$$ 1 + \sqrt{-3} = -2\omega^2, \qquad 1 - \sqrt{-3} = -2\omega . $$
$\mathbb{Z}[\omega]$ içinde $4$'ün iki çarpanlara ayrılışı, tersinir elemanlar farkıyla aynıdır. Hatta $\mathbb{Z}[\omega]$ norma göre Öklid bölgesidir (@exr:ufd-eisenstein-integers), dolayısıyla bir UFD'dir. $\mathbb{Z}[\sqrt{-3}]$ halkası kafes noktalarının yarısını ve onlarla birlikte iki çarpanlara ayrılışı birleştiren tersinir elemanları içermez. @fig:ufd-sqrt-minus-three iki kafesi de gösteriyor.

::: figure fig:ufd-sqrt-minus-three {fig=a4-ufd-sqrt-minus-three width=0.9}
Solda: $\mathbb{Z}[\sqrt{-3}]$ kafesi dolu noktalarla, diğer noktaları boş noktalar olan üçgensel $\mathbb{Z}[\omega]$ kafesinin içinde. Yarıçapı 2 olan çember $\pm 2$ ve $\pm 1 \pm \sqrt{-3}$ noktalarından geçer. Sağda: $\mathbb{Z}[\omega]$ halkasının altı tersinir elemanı birim çember üzerinde, ayrıca $2$ ve ilişkili elemanları $-2\omega = 1 - \sqrt{-3}$ ile $-2\omega^2 = 1 + \sqrt{-3}$.
:::

Euler, $x^3 + y^3 = z^3$ denkleminin pozitif tam sayılarda çözümü olmadığına dair ispatında $a + b\sqrt{-3}$ sayılarını kullandı ve onları tek türlü çarpanlanıyormuş gibi ele aldı [@euler1770]. İspatındaki boşluk bu adımdır. Eisenstein tam sayılarıyla onarılabilir.

## Bir polinom halkası

$R = \mathbb{Z}[x^2, x^3]$ olsun; bu, $x$'in katsayısı sıfır olan, $\mathbb{Z}$ üzerindeki polinomların halkasıdır. $\mathbb{Z}[x]$'in bir alt halkasıdır, dolayısıyla bir tamlık bölgesidir. Burada şu eşitlik vardır:
$$ x^6 = x^2 \cdot x^2 \cdot x^2 = x^3 \cdot x^3 , $$
ve $x^2$ ile $x^3$, $R$ içinde indirgenemezdir (@exr:ufd-semigroup-ring). İki çarpanlara ayrılışın çarpan sayısı bile aynı değildir. $x^2$ elemanı asal değildir: $x^3 \cdot x^3$'ü böler ama $R$ içinde $x^3$'ü bölmez, çünkü $x \notin R$. Bu gibi halkalar sivri uçlu eğrilerden gelir. $R$ halkası $u = x^2$ ve $v = x^3$ ile üretilir ve bunlar $v^2 = u^3$ denklemini sağlar; bu, orijinde sivri ucu olan bir eğrinin denklemidir.

## Kummer ve Dedekind

1847'de Lamé, Paris Akademisi'ne Fermat'nın son teoreminin elinde bir ispatı olduğunu söyledi. $x^p + y^p$ ifadesini karmaşık birim kökleri yardımıyla $p$ tane doğrusal çarpana ayırdı ve bu sayılar için tek türlü çarpanlamayı varsaydı. Liouville bunun doğru olup olmadığını hemen sordu [@kleiner1998]. Kummer bunun $p = 23$ için başarısız olduğunu zaten bulmuştu. Aynı yıl ideal sayılar teorisini yayımladı [@kummer1847]. Bunlar eleman olarak var olmak zorunda olmayan ama elemanları kesin bir anlamda bölen çarpanlardır. Kummer bunlarla, 37'den küçük ve tek sayı olan her asalı içeren bir sınıf olan bütün düzenli asallar için Fermat'nın son teoremini ispatladı.

Dedekind her ideal sayıyı, onun böldüğü bütün elemanların kümesiyle değiştirdi. Bu kümeye ideal adını verdi ve bir tam sayılar halkasının idealleri asal ideallerin çarpımı olarak tek türlü çarpanlanır [@dedekind1996]. Halka teorisindeki “ideal” sözcüğü Kummer'in ideal sayılarından gelir.

::: check chk:ufd-failure
1. $\mathbb{Z}[\sqrt{-5}]$ halkasından $\mathbb{F}_3$'e giden, örten ve $3$ ile $1 + \sqrt{-5}$'i $0$'a götüren bir halka dönüşümü bulun. Bu neden $Q \neq \mathbb{Z}[\sqrt{-5}]$ olduğunu gösterir?
2. $-2\omega = 1 - \sqrt{-3}$ olduğunu kontrol edin.
3. $\mathbb{Z}[\sqrt{-3}]$ halkasının tersinir elemanlarını bulun.
4. $R = \mathbb{Z}[x^2, x^3]$ içinde $x^8$'i indirgenemez elemanların çarpımı olarak iki biçimde yazın. İki çarpımın çarpan sayısı aynı mı?
:::
