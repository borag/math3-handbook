---
title: "Hilbert Nullstellensatz'ı"
source: content/A7-commutative-algebra/06-nullstellensatz/index.md
source_hash: "d25b7675"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 + y^2 + 1 = 0$ denkleminin gerçek çözümü yoktur, çünkü sol taraf her gerçek noktada en az $1$'dir. Yine de $x^2 + y^2 + 1$ polinomu $\mathbb{R}[x, y]$'nin bir has idealini üretir, dolayısıyla gerçek katsayılarla yapılan hiçbir cebir işlemi denklemi $1 = 0$'a dönüştürmez. Karmaşık sayılar üzerinde aynı denklemin bütün bir çözüm eğrisi vardır (@fig:nlst-opening). Bir polinom denklemleri sisteminin ne zaman çözümü vardır ve polinomların ideali bunu nasıl söyleyebilir?

::: figure fig:nlst-opening {fig=a7-nlst-opening width=0.85}
$x^2 + y^2 + 1 = 0$ denkleminin çözümleri. Soldaki gerçek düzlem hiç çözüm içermez. Sağda $\mathbb{C}^2$'nin bir kesiti, yani $s$ ve $t$ gerçek olmak üzere $(s, it)$ noktaları vardır. Orada denklem $t^2 - s^2 = 1$ olarak okunur; bu, $(0, i)$ ve $(0, -i)$ noktalarından geçen bir hiperboldür.
:::

Cevap, Hilbert Nullstellensatz'ı, yani sıfır yeri teoremidir. Cebirsel kapalı bir cisim üzerinde bir $f_1 = \dots = f_m = 0$ sisteminin çözümünün olmaması, ancak bir $g_1 f_1 + \dots + g_m f_m$ bileşimi $1$'e eşitse mümkündür. Her çözümde sıfır olan bir polinomun bir kuvveti idealin içindedir. İspat, cisimler hakkındaki bir olguya, Zariski lemmasına dayanır; bu lemma bir varyetenin boyutuna da götürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Zariski lemmasını ispatlamak ve bir afin cebirin kalan sınıfı cisimlerini bulmak;
- cebirsel kapalı bir $k$ cismi üzerinde $k[x_1, \dots, x_n]$'nin ve $\mathbb{R}[x, y]$'nin maksimal ideallerini listelemek;
- Nullstellensatz'ın zayıf ve güçlü biçimlerini ifade edip ispatlamak ve Rabinowitsch hilesini kullanmak;
- radikal idealler ile afin varyeteler, asal idealler ile indirgenemez varyeteler, maksimal idealler ile noktalar arasında çeviri yapmak;
- bir afin cebirin bir Noether normalleştirmesini değişken değiştirerek bulmak ve bir izdüşümün neden sonlu olmayabileceğini açıklamak;
- bir afin bölgenin boyutunu bir aşkınlık derecesi olarak hesaplamak;
- bir halkanın Jacobson halkası olup olmadığına karar vermek ve $\mathbb{Z}[x]$'in maksimal ideallerini ve onların sonlu kalan sınıfı cisimlerini betimlemek;
- doğrusal cebirle bir $1 = g_1 f_1 + \dots + g_m f_m$ sertifikası aramak ve derecesinin ne kadar büyük olabileceğini söylemek.

## Ön koşullar

A4'ten [[multivariate-polynomial-ring|çok değişkenli polinom halkaları]] (Bölüm 5) ve [[hilbert-basis-theorem|Hilbert taban teoremi]] ile birlikte [[affine-variety|afin varyeteler]] (Bölüm 11) gerekir. A5'ten [[algebraically-closed-field|cebirsel kapanış]], [[algebraically-independent|cebirsel bağımsızlık]] ve [[transcendence-degree|aşkınlık derecesi]] (Bölüm 11) gerekir. Bu kitaptan [[prime-spectrum|spektrum]] ve [[krull-dimension|Krull boyutu]] (Bölüm 1), bir elemanda yerelleştirme (Bölüm 2) ve bir cisim üzerindeki [[finite-algebra|sonlu cebirler]] (Bölüm 3) gerekir. Üstte bulunma ve aşağı inme ile birlikte [[integral-extension|tam genişlemeler]] (Bölüm 5) de gerekir.
