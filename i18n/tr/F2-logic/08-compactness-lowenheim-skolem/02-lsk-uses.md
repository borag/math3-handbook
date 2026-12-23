---
title: Kompaktlığın kullanımları
source: content/F2-logic/08-compactness-lowenheim-skolem/02-lsk-uses.md
source_hash: "aa8d100f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Burada @sec:lsk-compactness kısmındaki örüntü dört kez uygulanır. İlk iki sonuç evrenin büyüklüğü hakkındadır. Üçüncü sonuç, cümleleri karakteristiği $0$ olan cisimlerden karakteristiği büyük bir asal olan cisimlere taşır. Dördüncü sonuç, aritmetiğin doğru cümlelerinin doğal sayılar olmayan bir modelini kurar.

## Sonlu ve sonsuz modeller

::: proposition prop:lsk-large-finite-models (Büyük sonlu modeller bir sonsuz model verir)
$T$, her $n$ için en az $n$ elemanlı sonlu bir modeli bulunan bir cümle kümesi olsun. O zaman $T$'nin bir sonsuz modeli vardır.
:::

::: proof
$T' = T \cup \{\lambda_n : n \geq 1\}$ olsun; buradaki $\lambda_n$ cümleleri @prop:fol-at-least-n önermesindeki cümlelerdir. $T'$'nin sonlu bir $T_0$ alt kümesi, $\lambda_n$ cümlesini yalnızca belli bir $m$ sınırına kadarki $n$ için içerir. Hipotez gereğince $T$'nin en az $m$ elemanlı sonlu bir modeli vardır ve @prop:fol-at-least-n gereğince bu model her $n \leq m$ için $\lambda_n$ cümlesini sağlar. Yani bu model $T_0$'ın bir modelidir. @thm:lsk-compactness gereğince $T'$'nin bir $\mathfrak{A}$ modeli vardır. Bu model $T$'nin bir modelidir ve her $\lambda_n$ cümlesini sağlar, bu yüzden @prop:fol-at-least-n önermesinin 3. maddesi gereğince evreni sonsuzdur. @fig:lsk-finite-models içindeki resim @ex:lsk-infinite örneğinin durumunu gösterir.
:::

::: lean prop:lsk-large-finite-models
:::

::: figure fig:lsk-finite-models {fig=f2-lsk-finite-models width=0.95}
@ex:lsk-infinite örneğindeki teorinin modelleri. Sonlu modellerinin $2$, $4$, $6$, $\dots$ elemanı vardır ve elemanlar çiftler hâlindedir. $T \cup \{\lambda_n : n \geq 1\}$ kümesinin sonlu bir alt kümesi sonlu sayıda $\lambda_n$ cümlesi içerir ve sonlu modellerden biri bunları sağlar. Sağda, @prop:lsk-large-finite-models önermesinin verdiği, sonsuz sayıda çifti olan sonsuz model vardır.
:::

@fig:lsk-finite-models içindeki resim, ispatı @ex:lsk-infinite örneğindeki teori için gösterir. Bunun bir sonucu olarak “sonlu” özelliği birinci mertebeden mantıkta ne bir cümleyle ne de çok sayıda cümleyle söylenebilir.

::: proposition prop:lsk-finite-not-axiomatizable (Sonluluk birinci mertebeden değildir)
$\mathcal{L}$ bir dil olsun. Modelleri tam olarak evreni sonlu olan $\mathcal{L}$-yapıları olan, $\mathcal{L}$ cümlelerinden oluşan bir $T$ kümesi yoktur. Modelleri tam olarak evreni sonsuz olan yapılar olan bir cümle de yoktur.
:::

::: proof
$T$'nin modellerinin sonlu yapılar olduğunu varsayalım. Her $n$ için, $n$ elemanlı ve $\mathcal{L}$ sembollerinin herhangi bir yorumunu taşıyan bir yapı $T$'nin bir modelidir. @prop:lsk-large-finite-models gereğince $T$'nin bir sonsuz modeli vardır ve bu hipotezle çelişir. Şimdi bir $\sigma$ cümlesinin modellerinin sonsuz yapılar olduğunu varsayalım. O zaman $\{\neg \sigma\}$ kümesinin modelleri sonlu yapılardır ve ispatın ilk parçası bunu dışlar.
:::

::: lean prop:lsk-finite-not-axiomatizable
:::

Yani $\{\lambda_n : n \geq 1\}$ kümesi “sonsuz” der, ama onun hiçbir sonlu parçası bunu demez. Sonlu modeli bulunmayan bir teori her sonlu büyüklük hakkında yine de bir şey söyleyebilir. @prop:lsk-large-finite-models önermesinin içeriği budur: bir teorinin sonlu modelleri ya belli bir büyüklükte durur ya da teorinin bir sonsuz modeli de vardır.

## Karakteristiği 0 ve karakteristiği p olan cisimler

$\mathcal{L}_{\mathrm{ring}} = \{0, 1, +, -, \cdot\}$ olsun; burada $0$ ve $1$ sabit sembolleri, $-$ tekli bir fonksiyon sembolü, $+$ ve $\cdot$ ise ikili fonksiyon sembolleridir. Cisim aksiyomları bu dilin cümleleridir. $F$, aşağıdaki cümlelerin kümesi olsun; burada $+(x, y)$ yerine $x + y$ yazılır, öbürleri de böyledir:
$$ \forall x \, \forall y \, \forall z \, ((x + y) + z = x + (y + z)), \quad \forall x \, \forall y \, (x + y = y + x), \quad \forall x \, (x + 0 = x), \quad \forall x \, (x + (-x) = 0), $$
$$ \forall x \, \forall y \, \forall z \, ((x \cdot y) \cdot z = x \cdot (y \cdot z)), \quad \forall x \, \forall y \, (x \cdot y = y \cdot x), \quad \forall x \, (x \cdot 1 = x), $$
$$ \forall x \, \forall y \, \forall z \, (x \cdot (y + z) = x \cdot y + x \cdot z), \quad \neg (0 = 1), \quad \forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1)) . $$
$F$'nin bir modeli bir cisimdir ve her cisim, $0$'ı, $1$'i, toplamsal ters alma işlemi, toplamı ve çarpımıyla birlikte $F$'nin bir modelidir. $n \geq 1$ için $\chi_n$, $n$ tane $1$ terimli $1 + 1 + \cdots + 1 = 0$ cümlesi olsun. Bir $p$ asalı için $\chi_p$ cümlesini sağlayan bir cismin *karakteristiği* $p$'dir; her $n \geq 1$ için $\neg \chi_n$ cümlesini sağlayan bir cismin *karakteristiği* $0$'dır. Bir cisimde $\chi_n$ cümlesini sağlayan en küçük $n$ varsa, bu bir asaldır. $n = ab$ ve $a, b < n$ ise $a \cdot 1$ ile $b \cdot 1$ çarpımı $n \cdot 1 = 0$ olur, ama bir cisimde çarpımı $0$ olan sıfırdan farklı iki eleman yoktur. Yani her cismin karakteristiği $0$ ya da bir asaldır. $\mathbb{Q}$ cisminin karakteristiği $0$'dır ve bir $p$ asalı modülünde tam sayılar, karakteristiği $p$ olan bir $\mathbb{F}_p$ cismi oluşturur.

::: proposition prop:lsk-char-p (Karakteristik 0'dan büyük karakteristiğe)
$\sigma$, karakteristiği $0$ olan her cisimde doğru olan bir $\mathcal{L}_{\mathrm{ring}}$ cümlesi olsun. O zaman öyle bir $N$ sayısı vardır ki $\sigma$, her $p > N$ asalı için karakteristiği $p$ olan her cisimde doğrudur.
:::

::: proof
Karakteristiği $0$ olan cisimler, $F \cup \{\neg \chi_n : n \geq 1\}$ kümesinin modelleridir. Yani $F \cup \{\neg \chi_n : n \geq 1\} \models \sigma$. @cor:lsk-compactness-consequence gereğince aynı sonuca sahip sonlu bir alt küme vardır ve bu alt küme, bir $N$ için $F \cup \{\neg \chi_n : n \leq N\}$ kümesinin içindedir. $K$, karakteristiği $p > N$ olan bir cisim olsun. $K$ içinde $\chi_n$ cümlesini sağlayan en küçük $n$ sayısı $p$ olduğundan, $K$ her $n \leq N$ için $\neg \chi_n$ cümlesini sağlar. Yani $K$, $F \cup \{\neg \chi_n : n \leq N\}$ kümesinin bir modelidir ve $K \models \sigma$ olur.
:::

::: lean prop:lsk-char-p
:::

Karşıtı doğru değildir.
$$ \exists x \, \exists y \, (x \cdot x + y \cdot y + 1 = 0) $$
cümlesi, karakteristiği bir $p$ asalı olan her cisimde doğrudur. Gerçekten de $\mathbb{F}_p$ böyle bir cismin içindedir ve $p$ tek sayı iken $\mathbb{F}_p$ içinde $(p + 1)/2$ tane $x^2$ karesi ile $(p + 1)/2$ tane $-1 - y^2$ değeri hep birbirinden farklı olamaz. $p = 2$ için $x = 1$ ve $y = 0$ alın. Ama cümle, $x^2 + y^2 + 1 > 0$ olan $\mathbb{Q}$ içinde yanlıştır. @exr:lsk-compute alıştırması bu türden daha fazla veri verir.

## Aritmetiğin standart olmayan bir modeli

$\mathcal{L}_A = \{0, S, +, \cdot, <\}$ olsun; burada $0$ bir sabit sembolü, $S$ tekli bir fonksiyon sembolü, $+$ ve $\cdot$ ikili fonksiyon sembolleri, $<$ ise ikili bir bağıntı sembolüdür. $\mathfrak{N}$, evreni $\mathbb{N}$ olan; $0$ sayısını, $n \mapsto n + 1$ dönüşümünü, toplamı, çarpımı ve olağan sıralamayı taşıyan $\mathcal{L}_A$-yapısı olsun. Her $n \in \mathbb{N}$ için $\bar{n}$ *sayı terimi*, $n$ tane $S$ sembolü bulunan $S(S(\cdots S(0) \cdots))$ kapalı terimidir ve $\mathfrak{N}$ içindeki değeri $n$'dir. Bir $\mathfrak{A}$ yapısının *teorisi*, $\mathfrak{A}$ içinde doğru olan bütün cümlelerin $\operatorname{Th}(\mathfrak{A})$ kümesidir. Yani $\operatorname{Th}(\mathfrak{N})$, aritmetiğin doğru cümlelerinin kümesidir.

::: definition def:lsk-nonstandard-model (Standart olmayan model)
$\operatorname{Th}(\mathfrak{N})$ kümesinin $\mathfrak{N}$ ile izomorf olmayan bir modeline, aritmetik için **standart olmayan model** (nonstandard model) denir.
:::

::: proposition prop:lsk-nonstandard-n (Standart olmayan modeller vardır)
$\operatorname{Th}(\mathfrak{N})$ kümesinin, $\bar{n}^{\mathfrak{M}} <^{\mathfrak{M}} c$ koşulunu her $n \in \mathbb{N}$ için sağlayan bir $c$ elemanı bulunan bir $\mathfrak{M}$ modeli vardır. Böyle her $\mathfrak{M}$ standart olmayan bir modeldir ve $\mathfrak{M}$ sayılabilir seçilebilir.
:::

::: proof
$\mathcal{L}_A$ diline yeni bir $c$ sabit sembolü ekleyin ve $T = \operatorname{Th}(\mathfrak{N}) \cup \{\bar{n} < c : n \in \mathbb{N}\}$ olsun. $T$'nin sonlu bir alt kümesi, $\bar{n} < c$ cümlesini yalnızca belli bir $m$ sayısına kadarki $n$ için içerir. $c$ sembolü $m + 1$ olarak yorumlanırsa $\mathfrak{N}$ yapısı bu alt kümenin bir modelidir. @thm:lsk-compactness gereğince $T$'nin bir modeli vardır ve dil sayılabilir olduğundan @cor:henk-countable-model gereğince sayılabilir bir modeli vardır. $c$ sembolünün yorumunu unutun ve sonuca $\mathfrak{M}$ deyin; $c$ ile de $c^{\mathfrak{M}}$ elemanını gösterin.

$h$'nin $\mathfrak{N}$ yapısından $\mathfrak{M}$ yapısına bir izomorfizma olduğunu varsayalım. $n$ üzerinde tümevarımla $h(n) = \bar{n}^{\mathfrak{M}}$ olur: $h(0) = 0^{\mathfrak{M}}$ ve $h(n + 1) = S^{\mathfrak{M}}(h(n))$. Yani $\mathfrak{M}$ yapısının her elemanı bir sayı teriminin değeridir. Ama $c$ öyle değildir: $c = \bar{n}^{\mathfrak{M}}$ olsaydı $\bar{n}^{\mathfrak{M}} <^{\mathfrak{M}} \bar{n}^{\mathfrak{M}}$ olurdu, oysa $\neg (\bar{n} < \bar{n})$ cümlesi $\mathfrak{N}$ içinde, dolayısıyla $\mathfrak{M}$ içinde doğrudur.
:::

$\mathfrak{M}$ modeli aritmetiğin her doğru cümlesini sağlar. Örneğin $\forall x \, (x = 0 \vee \exists y \, (x = S(y)))$ cümlesi $\mathfrak{N}$ içinde doğrudur, bu yüzden $c$ elemanının $\mathfrak{M}$ içinde bir öncülü vardır ve bu öncül de bütün sayı terimlerinin üstündedir. “$<$ en küçük elemanı $0$ olan bir doğrusal sıralamadır ve $S(x)$, $x$'ten sonraki elemandır” diyen cümle de doğrudur. Bölüm 10 bu tür modellerin sıralamasını inceler. Bütün doğru cümlelerin kümesi bile $\mathbb{N}$'yi tek başına belirlemez.

::: check chk:lsk-uses
1. Doğrusal sıralamaların teorisinin her sonlu büyüklükte modeli vardır. @prop:lsk-large-finite-models ne verir? Böyle bir modeli daha önce biliyor muydunuz?
2. $\sigma$, $\forall x \, (x + x = 0 \to x = 0)$ olsun. Karakteristiği $0$ olan her cisimde doğru mudur? $\mathbb{F}_p$ içinde hangi $p$ asalları için doğrudur? @prop:lsk-char-p ile karşılaştırın.
3. @prop:lsk-nonstandard-n önermesindeki $\mathfrak{M}$ modelinde $c + c$ bütün sayı terimlerinin üstünde midir? $d + d = c$ ya da $d + d = S(c)$ olan bir $d$ elemanı var mı? $\mathfrak{N}$ içinde doğru olan bir cümle kullanın.
:::
