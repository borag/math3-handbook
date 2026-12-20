---
title: "Bir uygulama, Ax-Grothendieck teoremi"
source: content/F2-logic/09-definability-theories/07-dfn-ax-grothendieck.md
source_hash: "6301c7ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, $\mathbb{C}$ üzerindeki polinomlar hakkında bir teoremi ispatlamak için $\mathrm{ACF}_p$ teorisinin tamlığını ve kompaktlığı kullanır. Bir $f \colon \mathbb{C}^n \to \mathbb{C}^n$ *polinom dönüşümü*, her $f_i$ karmaşık katsayılı ve $n$ değişkenli bir polinom olmak üzere $f = (f_1, \dots, f_n)$ biçiminde bir dönüşümdür. $\mathbb{C}$ üzerindeki $x \mapsto x^2$ dönüşümü örtendir ama bire bir değildir. Teorem, öbür yönün her zaman geçerli olduğunu söyler.

::: proposition prop:dfn-ax-grothendieck (Ax-Grothendieck)
Bire bir olan her $f \colon \mathbb{C}^n \to \mathbb{C}^n$ polinom dönüşümü örtendir.
:::

::: lean prop:dfn-ax-grothendieck
:::

İspat, @fig:dfn-ax-grothendieck ile gösterildiği gibi sonlu cisimler üzerinden gider. Sonlu bir küme için iddia, güvercin yuvası ilkesidir. $\mathbb{F}_p$ cisminin cebirsel kapanışı sonlu cisimlerin bir birleşimidir, bu yüzden iddia orada geçerlidir. Tamlık iddiayı $\mathrm{ACF}_p$ teorisinin bütün modellerine taşır, kompaktlık da onu büyük $p$ değerlerinden karakteristik $0$'a taşır.

::: figure fig:dfn-ax-grothendieck {fig=f2-dfn-ax-grothendieck width=0.95}
@prop:dfn-ax-grothendieck ispatının planı. Her ok, $\sigma_{n,d}$ cümlesini bir adım sağa taşıyan aracı gösterir.
:::

## Cümle

$f$'nin katsayıları $\mathcal{L}_{\mathrm{ring}}$ dilinin sembolleri değildir, bu yüzden onların üzerinden niceleme yaparız. $n$ ve $d$'yi sabitleyin. $x_1, \dots, x_n$ değişkenlerinde derecesi en çok $d$ olan sonlu sayıda $m_1, \dots, m_N$ tek terimlisi vardır. $i \leq n$ ve $j \leq N$ olan $c_{i,j}$ değişkenleri için $f_i(\bar{x})$, $c_{i,1} m_1 + \dots + c_{i,N} m_N$ terimi olsun. $\sigma_{n,d}$ şu cümle olsun:
$$
\forall \bar{c} \, \Big( \forall \bar{x} \, \forall \bar{y} \, \big( \textstyle\bigwedge_{i} f_i(\bar{x}) = f_i(\bar{y}) \to \bigwedge_{i} x_i = y_i \big) \to \forall \bar{z} \, \exists \bar{x} \, \textstyle\bigwedge_{i} f_i(\bar{x}) = z_i \Big) ,
$$
burada $\bar{c}$ bütün $c_{i,j}$ değişkenlerini sıralar ve her tümel evetleme $i = 1, \dots, n$ üzerinden alınır. Bir $K$ cismi, ancak ve ancak derecesi en çok $d$ olan ve bire bir olan her $K^n \to K^n$ polinom dönüşümü örten ise $\sigma_{n,d}$ cümlesini sağlar. Bu yüzden @prop:dfn-ax-grothendieck, her $n$ ve $d$ için $\mathbb{C} \models \sigma_{n,d}$ olduğunu söyler.

## Sonlu cisimler ve birleşimleri

::: lemma lem:dfn-ax-finite
$L$ sonlu bir cisim olsun. Bire bir her $L^n \to L^n$ polinom dönüşümü örtendir. Yani her $n$ ve $d$ için $L \models \sigma_{n,d}$.
:::

::: proof
$L^n$ kümesi sonludur ve sonlu bir kümeden kendisine giden bire bir bir dönüşüm örtendir.
:::

$p$ bir asal sayı olsun ve $K_p$, $\mathbb{F}_p$ cisminin bir cebirsel kapanışı olsun. Cebirden bir olgu alıyoruz: $K_p$'nin her sonlu alt kümesi, $K_p$'nin sonlu bir alt cisminde bulunur. $K_p$'nin her elemanı, katsayıları $\mathbb{F}_p$'de olan bir polinomun köküdür ve böyle sonlu sayıda kök, $\mathbb{F}_p$ üzerinde sonlu boyutlu bir cisim üretir; bu da sonlu bir cisimdir.

::: lemma lem:dfn-ax-closure
Her $p$ asalı için, her $n$ ve $d$ değerinde $K_p \models \sigma_{n,d}$. Yani $\mathrm{ACF}_p \models \sigma_{n,d}$.
:::

::: proof
$f \colon K_p^n \to K_p^n$ bire bir bir polinom dönüşümü olsun ve $\bar{b} \in K_p^n$ alalım. $L$, $f$'nin katsayılarını ve $\bar{b}$'nin koordinatlarını içeren, $K_p$'nin sonlu bir alt cismi olsun. $L$'nin elemanlarının toplamları ve çarpımları $L$'de kalır, bu yüzden $f$, $L^n$'yi $L^n$'ye gönderir ve kısıtlama bire birdir. @lem:dfn-ax-finite gereğince bu kısıtlama örtendir, dolayısıyla bir $\bar{a} \in L^n$ için $\bar{b} = f(\bar{a})$ olur. Bu, $K_p \models \sigma_{n,d}$ olduğunu ispatlar.

$K_p$ cismi $\mathrm{ACF}_p$ teorisinin bir modelidir ve @prop:dfn-acf-complete gereğince $\mathrm{ACF}_p$ tamdır. Bu yüzden $\neg \sigma_{n,d} \notin \mathrm{ACF}_p$ olur, dolayısıyla $\sigma_{n,d} \in \mathrm{ACF}_p$.
:::

## Karakteristik p'den karakteristik 0'a

::: lemma lem:dfn-lefschetz (Lefschetz ilkesi)
$\mathcal{L}_{\mathrm{ring}}$ dilinin her $\sigma$ cümlesi için şu önermeler denktir.

1. $\mathbb{C} \models \sigma$.
2. $\mathrm{ACF}_0 \models \sigma$.
3. Öyle bir $N$ sayısı vardır ki $p > N$ olan her $p$ asalı için $\mathrm{ACF}_p \models \sigma$.
4. Sonsuz sayıda $p$ asalı için $\mathrm{ACF}_p \models \sigma$.
:::

::: proof
$\mathrm{ACF}_0$ tamdır ve $\mathbb{C}$ onun bir modelidir, bu yüzden (1) ve (2), @prop:dfn-complete-iff-equivalent gereğince denktir.

(2)'den (3)'e. $\sigma$, $F \cup \{\alpha_n : n \geq 1\} \cup \{\neg \chi_n : n \geq 1\}$ kümesinin bir sonucudur. @cor:lsk-compactness-consequence gereğince sonlu bir alt kümenin de bir sonucudur ve bu alt küme, bir $N$ için $F \cup \{\alpha_n : n \geq 1\} \cup \{\neg \chi_n : n \leq N\}$ içinde bulunur. $p > N$ olan bir $\mathrm{ACF}_p$ modeli bu cümleleri sağlar, dolayısıyla $\sigma$'yı da sağlar. Bu, @prop:lsk-char-p ispatındaki argümandır.

(3)'ten (4)'e geçişte ispatlanacak bir şey yoktur.

(4)'ten (2)'ye. $\mathrm{ACF}_0 \not\models \sigma$ ise tamlık gereğince $\mathrm{ACF}_0 \models \neg \sigma$ olur. $\neg \sigma$ için (2)'den (3)'e adımına göre, $p > N$ için $\mathrm{ACF}_p \models \neg \sigma$ olacak biçimde bir $N$ vardır. Her $\mathrm{ACF}_p$'nin bir modeli vardır, bu yüzden $p > N$ için $\mathrm{ACF}_p \not\models \sigma$ olur. Bu, (4) ile çelişir.
:::

::: lean lem:dfn-lefschetz
:::

::: proof (@prop:dfn-ax-grothendieck ispatı)
$f$, derecesi en çok $d$ olan bire bir bir polinom dönüşümü olsun. @lem:dfn-ax-closure gereğince her $p$ asalı için $\mathrm{ACF}_p \models \sigma_{n,d}$. @lem:dfn-lefschetz gereğince $\mathbb{C} \models \sigma_{n,d}$. $\bar{c}$ değişkenlerine $f$'nin katsayılarını verin: koşullu önermenin hipotezi sağlanır, dolayısıyla $f$ örtendir.
:::

İspat, her noktanın bir ters görüntüsü olduğunu gösterir ama ters görüntüyü bulmak için bir yöntem vermez. Teorem, karakteristiği $0$ olan her cebirsel olarak kapalı cisimde aynı ispatla geçerlidir, çünkü @lem:dfn-lefschetz, $\mathbb{C}$ yerine $\mathrm{ACF}_0$'ın herhangi bir modeli alınarak da geçerlidir. Cebirsel olarak kapalı olmayan cisimlerde teorem geçersizdir (@chk:dfn-ax-grothendieck).

::: check chk:dfn-ax-grothendieck
1. $x \mapsto x^3$ dönüşümünün $\mathbb{Q}$'dan $\mathbb{Q}$'ya bire bir ama örten olmayan bir dönüşüm olduğunu gösterin. İspatın hangi adımı $\mathbb{Q}$ için başarısız olur?
2. $\sigma_{1,2}$ cümlesini açık olarak yazın.
3. İspatın hangi adımında kompaktlık kullanılır?
:::
