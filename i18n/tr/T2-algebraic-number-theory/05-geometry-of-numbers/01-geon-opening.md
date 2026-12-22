---
title: "Her idealde küçük bir eleman"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/01-geon-opening.md
source_hash: "057986fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{O}_K$'nin bir $\mathfrak{a}$ ideali ancak ve ancak normu $\pm\operatorname{N}\mathfrak{a}$ olan bir eleman içeriyorsa esastır (@prop:idfn-norm-principal). $\mathfrak{a}$'nın sıfırdan farklı öteki her elemanının normunun mutlak değeri daha büyüktür ve $\operatorname{N}\mathfrak{a}$'nın bir katıdır. Demek ki $\mathfrak{a}$'daki en küçük norm, $\mathfrak{a}$'nın bir esas idealden ne kadar uzak olduğunu söyler. Bu kısımda bir çizimle, onun için bir üst sınır arıyoruz.

## Bir ideal bir kafestir

$K = \mathbb{Q}(\sqrt{-5})$'i ve normu $7$ olan $\mathfrak{a} = (7, 3 + \sqrt{-5})$ idealini alın. Bir değişmeli grup olarak tabanı $7$, $3 + \sqrt{-5}$'tir. Karmaşık düzlemde elemanları düzenli bir örüntünün noktalarıdır, yani @fig:geon-opening içindeki noktalardır. Kenarları $7$ ve $3 + \sqrt{-5}$ olan paralelkenarın alanı $7\sqrt5 = 15.65\ldots$'tir ve kopyaları düzlemi döşer; her kopya için bir nokta vardır.

$\alpha \in K$'nin normu $\alpha\bar\alpha = \lvert\alpha\rvert^2$, yani $0$'a olan uzaklığın karesidir. Demek ki normu küçük olan bir eleman $0$'ın yakınında bir noktadır ve soru şudur: $0$ çevresindeki bir disk, $0$'dan başka nokta içermiyorsa ne kadar büyük olabilir?

Her noktanın çevresine yarıçapı $\rho$ olan bir disk koyun. Her paralelkenar için bir disk vardır. Bir diskin $\pi\rho^2$ alanı, bir paralelkenarın $7\sqrt5$ alanından büyükse yeterince yer yoktur ve iki disk örtüşmek zorundadır. $\alpha$ ve $\beta$ merkezleri arasındaki uzaklık $2\rho$'dan küçüktür. $\alpha - \beta$ farkı yine $\mathfrak{a}$'dadır, çünkü $\mathfrak{a}$ bir gruptur. Demek ki $\mathfrak{a}$, $0$ olmayan ve şunu sağlayan bir eleman içerir:
$$ \lvert\alpha - \beta\rvert^2 < 4\rho^2, \qquad \text{şu koşulu sağlayan her } \rho \text{ için: } \pi\rho^2 > 7\sqrt5 . $$
Bir diskte sonlu sayıda nokta vardır, dolayısıyla bunlardan biri $\lvert\alpha\rvert^2 \leq \frac{4}{\pi} \cdot 7\sqrt5 = 19.92\ldots$'yi sağlar. $\mathfrak{a}$'nın bir elemanının normu $7$'nin bir katıdır, dolayısıyla normu $7$ ya da $14$ olan bir eleman vardır. Çizim onu gösterir. En yakın noktalar, normu $14$ olan $\pm(3 + \sqrt{-5})$'tir. Demek ki $\mathfrak{a}$ esas değildir, ama bunu yalnızca $2$ çarpanıyla kaçırır.

Argüman $7$ sayısını kullanmadı. $\mathbb{Z}[\sqrt{-5}]$'in bir $\mathfrak{a}$ ideali, hücrelerinin alanı $\operatorname{N}\mathfrak{a} \cdot \sqrt5$ olan bir örüntü verir ve şunu sağlayan bir $\alpha \neq 0$ içerir:
$$ \operatorname{N}(\alpha) \leq \frac{4}{\pi}\sqrt5 \cdot \operatorname{N}\mathfrak{a} = 2.847\ldots \cdot \operatorname{N}\mathfrak{a} . $$ {#eq:geon-opening-bound}
Demek ki bu halkanın her ideali, normu idealin normunun $1$ ya da $2$ katı olan bir eleman içerir. Tek bir sayı sonsuz sayıda ideale hizmet eder.

## Çizimin açık bıraktığı

A7 ve @prop:idfn-class-bound sanal kuadratik cisimleri başka bir yoldan, bir düzlem kafesinin en kısa vektörüyle ele alır. O ispatta $\frac{4}{\pi} = 1.27\ldots$ yerine daha iyi olan $\frac{2}{\sqrt3} = 1.15\ldots$ sabiti vardır. Ama o, iki boyut üzerine bir ispattır. Disklerle yapılan argüman iki hacmi karşılaştırır ve her $n$ için $\mathbb{R}^n$'de işlediğini göreceğiz. Üç nokta özen ister.

1. “Yeterince yer yoktur” sözleri bir ispat ister. Hangi kümelerin hacmi olduğunu ve hacimler için hangi kuralları kullandığımızı da söylemeliyiz (@sec:geon-lattices ve @sec:geon-minkowski).
2. $K = \mathbb{Q}(\sqrt2)$ için tek bir gömme örüntü oluşturmaz, çünkü $a + b\sqrt2$ sayıları doğruda yoğundur. Bütün gömmeler birlikte $\mathbb{R}^n$'de bir kafes verir (@sec:geon-embedding).
3. O zaman norm artık bir uzaklığın karesi değildir. Üzerinde normun küçük olduğu bir dışbükey cisme ve onun hacmine ihtiyacımız vardır (@sec:geon-bodies).

Sonuç @thm:geon-small-element teoremidir: her sayı cismi için @eq:geon-opening-bound gibi bir sınır. İlk sonucu cismin idealleri üzerine değil, cismin kendisi üzerinedir. $\mathcal{O}_K$ idealinin normu $1$'dir ve onun içindeki bir $\alpha \neq 0$'ın normunun mutlak değeri en az $1$'dir. Demek ki cismin sabiti $1$'den küçük olamaz ve bu, diskriminantı büyük olmaya zorlar.

::: check chk:geon-opening
1. $\mathbb{Z}[\sqrt{-5}]$'in $(3, 1 + \sqrt{-5})$ idealinin normu $3$'tür. Onun içinde, $0$ olmayan ve normu en küçük olan bir eleman bulun.
2. $\mathbb{Z}[i]$'de bir $\mathfrak{a}$ idealinin hücrelerinin alanı $\operatorname{N}\mathfrak{a}$'dır. Disklerle yapılan argüman $\mathfrak{a}$ hakkında ne söyler?
3. Argüman neden $\mathfrak{a}$'nın bir grup olmasını gerektirir? Düzlemde, her birim kare için bir tane olmak üzere, iki noktasının hiçbir farkını içermeyen bir noktalar kümesi verin.
:::
