---
title: "İki yönde zincirler"
source: content/A7-commutative-algebra/03-noetherian-artinian/01-nart-opening.md
source_hash: "ddcc5697"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümdeki halkalar değişmeli ve $1$ elemanlıdır. A4, her artan ideal zinciri duran bir halkaya Noether halkası dedi (A4, @def:noeth-acc). A4, @thm:noeth-equivalent gereğince bu, ancak ve ancak ideallerin boş olmayan her kümesinin bir maksimal elemanı varsa ve ancak ve ancak her ideal sonlu üreteçli ise geçerlidir. A4, her azalan ideal zinciri duran bir halkaya Artin halkası dedi (A4, @def:noeth-artinian).

Artin koşulunun ikinci bir biçimi, minimal koşulu vardır: ideallerin boş olmayan her kümesinin bir minimal elemanı vardır. A4, @thm:noeth-equivalent ispatında 1'den 2'ye giden adım, her kapsama tersine çevrildiğinde, bir yönü verir. Tersine, azalan bir zincirin terimlerinin kümesinin bir $I_n$ minimal elemanı vardır ve zincir $n$'de durur. Aşağıda iki biçimi de ayrıca belirtmeden kullanıyoruz ve aynısı modüller için de geçerlidir.

Artan zincirler $\mathbb{Z}$ içinde neden durur? Bir ideal, $a \ge 0$ olmak üzere $(a)$'dır ve $a \neq 0$ olduğunda $(a) \subsetneq (b)$, $b$'nin $a$'yı böldüğü ve $b < a$ olduğu anlamına gelir. Demek ki $(a) \neq 0$ idealinden başlayan kesin bir artan zincirin en çok, $a$'nın tekrarlarıyla sayılan asal çarpanlarının sayısı kadar adımı vardır. $(0)$'dan başlayan bir zincir ilk adımda sıfırdan farklı bir ideale geçer. Azalan zincirlerde durum başkadır, çünkü her $n$ için $(2^n) \supsetneq (2^{n + 1})$ olur. Demek ki $\mathbb{Z}$ Noether halkasıdır ve Artin halkası değildir; $(x) \supsetneq (x^2) \supsetneq \cdots$ zinciriyle $k[x]$ de öyledir.

$\mathbb{Z}/12$ içinde idealler, $12$'nin altı $d$ böleni için $(d)$'dir ve ancak ve ancak $e \mid d$ ise $(d) \subseteq (e)$ olur. Sonlu bir halkanın sonlu sayıda ideali vardır, dolayısıyla iki zincir koşulunu da sağlar. @fig:nart-lattice-z12 altı ideali çizer. Her maksimal zincirin uzunluğu $3$'tür, örneğin
$$ (0) \subsetneq (4) \subsetneq (2) \subsetneq (1) , $$ {#eq:nart-chain-z12}
ve böyle üç zincir vardır. $3$ sayısı, $12 = 2 \cdot 2 \cdot 3$'ün asal çarpanlarını sayar. A6'nın diliyle bu sayı, $\mathbb{Z}/12$'nin kendi üzerinde bir modül olarak uzunluğudur (A6, @def:flen-length). @sec:nart-akizuki, her Artin halkasının bu anlamda sonlu uzunluklu olduğunu gösterir.

::: figure fig:nart-lattice-z12 {fig=a7-nart-lattice-z12 width=0.5}
$\mathbb{Z}/12$'nin idealleri; daha büyük idealler daha yukarıdadır. İki maksimal ideal $(2)$ ve $(3)$ doludur. $(0)$'dan $(1)$'e giden her yolun üç adımı vardır.
:::

Sayılabilir çoklukta değişkenin polinomlarından oluşan $k[x_1, x_2, \dots]$ halkası iki koşulun hiçbirini sağlamaz. $(x_1) \subsetneq (x_1, x_2) \subsetneq (x_1, x_2, x_3) \subsetneq \cdots$ zinciri sonsuza kadar artar. $(x_1) \supsetneq (x_1^2) \supsetneq \cdots$ zinciri sonsuza kadar azalır. $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ bölüm halkasında yalnız bir asal ideal vardır. Yine de $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ zinciri sonsuza kadar artar ve $(x_1, x_2, \dots) \supsetneq (x_2, x_3, \dots) \supsetneq \cdots$ zinciri sonsuza kadar azalır. Bu halka @sec:nart-noetherian ve @sec:nart-artinian kısımlarında bir uyarı olarak geri gelir.

::: example ex:nart-four (Dört deneme halkası)
1. $\mathbb{Z}$ ve $k[x]$: Noether halkasıdır, Artin halkası değildir, boyutu $1$'dir.
2. $\mathbb{Z}/12$, $k[x]/(x^n)$ ve her sonlu halka: Noether ve Artin halkasıdır, boyutu $0$'dır.
3. $k[x_1, x_2, \dots]$: ikisi de değildir, boyutu sonsuzdur.
4. $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$: ikisi de değildir, boyutu $0$'dır.
:::

Bu listedeki örüntü, @sec:nart-akizuki kısmının teoremidir. Artin halkaları, boyutu $0$ olan Noether halkalarıdır. 4 numaralı halka, Noether koşulu olmadan boyutun $0$ olmasının yetmediğini gösterir.

::: check chk:nart-opening
1. $\mathbb{Z}$ içinde $(360)$'tan başlayan, uzunluğu $6$ olan kesin bir artan ideal zinciri bulun ve hiçbirinin daha uzun olmadığını gösterin.
2. $\mathbb{Q}$ bir Artin halkası mıdır? $\mathbb{Z}_{(p)}$ bir Artin halkası mıdır?
3. $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ ve $(x_1) \supsetneq (x_1^2) \supsetneq \cdots$ zincirleri neden durmaz?
:::
