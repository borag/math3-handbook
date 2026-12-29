---
title: "Daha çok fonksiyon"
source: content/F8-model-theory/13-o-minimality/08-omin-exponential.md
source_hash: "5bc3c11b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadarki bütün örneklerde tanımlanabilir kümeleri niceleyici eleme betimler ve o-minimallik oradan okunabilir. Bu kısım gerçek sayılar hakkında dört teorem ifade eder. İspatları, bu kitabın geliştirmediği analiz ve geometri kullanır. Bu ciltteki hiçbir ispat bunlara dayanmaz.

## Bir kutu üzerinde analitik fonksiyonlar

*Kısıtlanmış analitik fonksiyon*, $[-1, 1]^p$ kutusunun dışında $0$ olan ve kutu üzerinde, kutuyu içeren açık bir küme üzerindeki gerçek analitik bir fonksiyonla aynı olan bir $f \colon \mathbb{R}^p \to \mathbb{R}$ fonksiyonudur. $\mathbb{R}_{\mathrm{an}}$, bütün $p \geq 1$'ler için bütün bu fonksiyonlarla birlikte sıralı $\mathbb{R}$ cismi olsun.

::: theorem thm:omin-gabrielov (Kısıtlanmış analitik fonksiyonlar, yalnızca ifade)
$\mathbb{R}_{\mathrm{an}}$ yapısı o-minimaldir.
:::

İspat için kaynaklar [@gabrielov1968] ve [@vandendries1986]'dır. [@bhardwajvandendries2022] kaynağının eki, tanımlanabilir kümeleri ispatsız betimler.

$[-1, 1]$ üzerindeki $\sin(\pi x)$ fonksiyonu kısıtlanmış analitik bir fonksiyondur. Ölçeklemeyle, sinüs her sınırlı aralık üzerinde $\mathbb{R}_{\mathrm{an}}$ içinde tanımlanabilirdir. $\mathbb{R}$'nin tamamı üzerinde, sıfırları nedeniyle, tanımlanabilir değildir. Kutu kapalı olmalıdır: $\sin(1/x)$ fonksiyonu $(0, 1]$ üzerinde analitiktir, ama $[0, 1]$'i içeren açık bir küme üzerinde analitik değildir ve @ex:omin-oscillation hiçbir o-minimal yapının onu içermediğini gösterir.

## Üstel fonksiyon

$\mathbb{R}_{\mathrm{exp}}$, $x \mapsto e^x$ fonksiyonuyla birlikte sıralı $\mathbb{R}$ cismi olsun.

::: theorem thm:omin-wilkie (Üstel fonksiyon, yalnızca ifade)
$\mathbb{R}_{\mathrm{exp}}$ yapısı o-minimaldir. Üstel fonksiyon ve bütün kısıtlanmış analitik fonksiyonlarla birlikte sıralı $\mathbb{R}$ cismi de o-minimaldir.
:::

Birinci ifade Wilkie'ye aittir [@wilkie1996]. Onun teoremi tanımlanabilir kümeleri de betimler: her biri, $x_1, \dots, x_n, e^{x_1}, \dots, e^{x_n}$ cinsinden bir polinomun sıfır kümesinin bir izdüşümüdür [@bhardwajvandendries2022, Ek]. İkinci ifade için [@vandendriesmacintyremarker1994] kaynağına bakın.

@cor:omin-elementary ve Kısım 13.4-13.7'nin sonuçlarıyla teoremin birçok sonucu vardır. Bunlardan biri şudur. Sabit $k$ için, $c_i$'ler ve $a_i$ üsleri gerçek sayı olmak üzere bütün
$$ x \mapsto c_1 x^{a_1} + \dots + c_k x^{a_k} \qquad (x > 0) $$
fonksiyonlarına bakın. $x^a = e^{a \log x}$ olduğundan bunlar $\mathbb{R}_{\mathrm{exp}}$ içinde ortak bir tanımlanabilir aile oluşturur. @cor:omin-uniform gereğince öyle bir $N(k)$ sayısı vardır ki ailenin her fonksiyonunun en çok $N(k)$ sıfırı vardır ya da fonksiyon bir aralık üzerinde $0$'dır. Sınır üslere bağlı değildir.

Sıralamasıyla birlikte gerçek sayılar cismi için her tanımlanabilir fonksiyon en çok bir kuvvet gibi büyür (@prop:rcfm-growth). $\mathbb{R}_{\mathrm{exp}}$ içinde bu yanlıştır. Bu ikisinin arasında hiçbir şey yoktur.

::: theorem thm:omin-miller (Büyüme, yalnızca ifade)
$\mathfrak{M}$, gerçek sayıların sıralı $\mathbb{R}$ cisminin o-minimal bir zenginleştirmesi olsun. O zaman aşağıdakilerden biri geçerlidir.

1. Tanımlanabilir her $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu için, bütün büyük $x$'lerde $\lvert f(x) \rvert \leq x^N$ olan bir $N$ vardır.
2. Üstel fonksiyon $\mathfrak{M}$ içinde tanımlanabilirdir.
:::

Bu, Miller'in teoremidir [@miller1994]. Varsayım $\mathbb{R}$ cismi hakkındadır, herhangi bir gerçek kapalı cisim hakkında değil. @exr:omin-real-power, $x^{\sqrt{2}}$ fonksiyonuna bu açıdan bakar.

## Rasyonel noktalar

Son teorem tanımlanabilir kümeleri sayı teorisine bağlar. En sade biçimdeki bir $\frac{a}{b}$ rasyonel sayısının *yüksekliği* $\max(\lvert a \rvert, \lvert b \rvert)$'dir ve $\mathbb{Q}^n$'nin bir noktasının yüksekliği, koordinatlarının yüksekliklerinin en büyüğüdür. $X \subseteq \mathbb{R}^n$ ve $T \geq 1$ için $N(X, T)$, $X \cap \mathbb{Q}^n$'nin yüksekliği en çok $T$ olan noktalarının sayısı olsun. $y = x^2$ gibi bir eğrinin birçok rasyonel noktası vardır; yaklaşık olarak bir sabit çarpı $T$ tane. Teorem, böyle cebirsel parçalar dışında tanımlanabilir bir kümenin az sayıda rasyonel noktası olduğunu söyler. $X$'in $X^{\mathrm{alg}}$ *cebirsel kısmı*, $X$'in bütün sonsuz, bağlantılı, yarı cebirsel alt kümelerinin birleşimi olsun.

::: theorem thm:omin-pila-wilkie (Rasyonel noktalar, yalnızca ifade)
$n \geq 1$ olmak üzere $X \subseteq \mathbb{R}^n$, sıralı $\mathbb{R}$ cisminin o-minimal bir zenginleştirmesinde tanımlanabilir olsun. Her $\varepsilon > 0$ için, bütün $T \geq 1$'lerde $N(X \setminus X^{\mathrm{alg}}, T) \leq c \, T^{\varepsilon}$ olan bir $c$ sabiti vardır.
:::

Bu, Pila ve Wilkie'nin teoremidir [@pilawilkie2006]. O-minimal yapılar üzerine bir eki de olan bir ispat [@bhardwajvandendries2022] içindedir.

::: example ex:omin-power-surface (Bir cebirsel kısım)
$X = \{(a, b, c) \in \mathbb{R}^3 : a, b \in (1, 2), \; c = a^b\}$ olsun; bu, $\mathbb{R}_{\mathrm{exp}}$ içinde tanımlanabilir bir kümedir. Her $q \in (1, 2)$ rasyonel sayısı için $(a, q, a^q)$ noktalarının eğrisi yarı cebirseldir ve $X^{\mathrm{alg}}$ içindedir. [@bhardwajvandendries2022, Giriş] gereğince $X^{\mathrm{alg}}$'nin tamamı bu eğrilerdir. Demek ki burada $X \setminus X^{\mathrm{alg}}$'nin hiç rasyonel noktası yoktur, çünkü onun üzerinde $b$ irrasyoneldir.
:::

## Doğrunun alt kümelerinin aileleri

O-minimallik, tanımlanabilir bir ailenin sonlu kümeleri nasıl kesebileceğini de sınırlar. $M$'nin alt kümelerinin bir $\mathcal{S}$ ailesi, sonlu bir $F \subseteq M$ kümesinin her alt kümesi $S \in \mathcal{S}$ olmak üzere $F \cap S$ biçimindeyse $F$'yi *parçalar*. $\mathcal{S}$'nin *VC boyutu*, $\mathcal{S}$'nin parçaladığı sonlu bir kümenin en büyük büyüklüğüdür; en büyük bir büyüklük yoksa $\infty$'dur. Bölüm 12'de bu sayı hakkında daha fazlası vardır.

::: proposition prop:omin-vc-dimension (Sonlu VC boyutu)
$\mathfrak{M}$ o-minimal, $Z \subseteq M^{m+1}$ tanımlanabilir ve $k$, her $Z_x$ noktalardan ve aralıklardan oluşan en çok $k$ kümenin birleşimi olacak biçimde olsun (@cor:omin-uniform). O zaman $x \in M^m$ olan $Z_x$ kümelerinin ailesinin VC boyutu en çok $2k$'dir. En çok $k$ aralığın bütün birleşimlerinin ailesinin VC boyutu tam olarak $2k$'dir.
:::

::: proof
$p_1 < \dots < p_{2k+1}$, $M$'nin noktaları olsun. $S$'nin, $i$ tek sayıyken $p_i$'yi içerdiğini, $i$ çift sayıyken $p_i$'yi içermediğini varsayalım. $S$ içindeki bir nokta ya da bir aralık, $i$'si tek sayı olan en çok bir $p_i$ içerir, çünkü bunların herhangi ikisi arasında $i$'si çift sayı olan bir $p_i$ vardır. $k + 1$ tane tek sayı vardır. Demek ki $S$, noktalardan ve aralıklardan oluşan $k$ kümenin birleşimi değildir ve $2k + 1$ noktalı hiçbir küme parçalanmaz.

$F$'nin $2k$ elemanı olsun ve $F' \subseteq F$ olsun. $F'$'yü, $F$ içindeki komşulardan oluşan maksimal bloklara ayırın. İki blok arasında $F \setminus F'$'nün bir elemanı bulunur, dolayısıyla en çok $k$ blok vardır. Her blok için, o bloğu içeren ve $F$'nin başka hiçbir elemanını içermeyen bir aralık vardır. Bu aralıkların birleşimi $F$'den $F'$'yü keser.
:::

Örneğin derecesi en çok $d$ olan bütün $p$ polinomları için $\{x \in \mathbb{R} : p(x) > 0\}$ kümelerinin ailesinin VC boyutu sonludur. Buna karşılık $a \in \mathbb{R}$ olan $\{x \in \mathbb{R} : \sin(ax) > 0\}$ kümeleri her büyüklükte sonlu kümeler parçalar (@exr:omin-patterns).

::: check chk:omin-exponential

1. $[0, 100]$ üzerindeki $x \mapsto \sin x$ fonksiyonu $\mathbb{R}_{\mathrm{an}}$ içinde tanımlanabilir midir? Sıralı $\mathbb{R}$ cisminde tanımlanabilir midir?
2. $X$, $\mathbb{R}$ üzerindeki $x \mapsto 2^x$'in grafiği olsun. $X$'in, birinci koordinatı tam sayı olan rasyonel noktalarını bulun ve bunların kaçının yüksekliğinin en çok $T$ olduğunu kestirin.
3. $\mathbb{R}$ içindeki bütün $(a, b)$ aralıklarının ailesinin VC boyutu nedir?
:::
