---
title: "Alt cisim alt kodları ve iz"
source: content/D5-coding-theory/07-reed-solomon-bch/05-rsb-subfield.md
source_hash: "5135a6bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Reed-Solomon kodu çok sayıda harf gerektirir. İkili bir kanal için yalnızca harfleri 0 ve 1 olan kod kelimelerini tutabiliriz.

## Küçük cisim üzerindeki kelimeler

::: definition def:rsb-subfield-subcode (Alt cisim alt kodu)
$C$, $\mathbb{F}_{q^m}$ üzerinde uzunluğu $n$ olan doğrusal bir kod olsun. $\mathbb{F}_q$ üzerindeki **alt cisim alt kodu** (subfield subcode) şudur:
$$ C|_{\mathbb{F}_q} = C \cap \mathbb{F}_q^n . $$
:::

::: lean def:rsb-subfield-subcode
:::

Bu, $\mathbb{F}_q$ üzerinde doğrusal bir koddur. $\{0\}$ değilse en küçük uzaklığı en az $C$'ninki kadardır. Ne kadar büyüktür?

::: proposition prop:rsb-subfield-dimension (Bir alt cisim alt kodunun boyutu) {lean="none: needs a check matrix that is expanded over the subfield and a rank bound over two fields; the proof is long"}
$C$, $\mathbb{F}_{q^m}$ üzerinde bir $[n, k]$ kodu olsun. O zaman
$$ n - m(n - k) \le \dim_{\mathbb{F}_q} C|_{\mathbb{F}_q} \le k . $$ {#eq:rsb-subfield-dimension}
:::

::: proof
$H$, $C$'nin $n - k$ satırlı bir parite denetim matrisi, $\beta_1, \dots, \beta_m$ de $\mathbb{F}_{q^m}$'nin $\mathbb{F}_q$ üzerinde bir tabanı olsun. $H$'nin bir satırını $h^{(s)} \in \mathbb{F}_q^n$ olmak üzere $\sum_s \beta_s h^{(s)}$ olarak yazın. $x \in \mathbb{F}_q^n$ için satırın $x$ ile çarpımı $\sum_s (h^{(s)} \cdot x) \beta_s$'dir. Bu, ancak ve ancak $m$ tane $h^{(s)} \cdot x = 0$ denkleminin hepsi sağlanıyorsa 0'dır. Demek ki $C|_{\mathbb{F}_q}$, $\mathbb{F}_q$ üzerinde $m(n - k)$ doğrusal denklemle verilir ve boyutu en az $n - m(n - k)$'dir.

Üst sınır için $\mathbb{F}_q^n$'de, $\mathbb{F}_q$ üzerinde bağımsız olan kelimeler alın. Tam büyüklükteki kare alt matrislerden en az birinin determinantı sıfırdan farklıdır ve bu, daha büyük cisimde değişmez. Demek ki kelimeler $C$'de bağımsızdır ve en çok $k$ tanedir.
:::

::: proposition prop:rsb-bch-subfield (Reed-Solomon kodlarının içindeki BCH kodları) {lean="none: rests on thm:rsb-cyclic-rs"}
$n = q^m - 1 \ge 2$ olsun, $\alpha$, $\mathbb{F}_{q^m}^\times$ grubunu üretsin ve $2 \le \delta \le n$ olsun. $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve tasarlanan uzaklığı $\delta$ olan BCH kodu, noktaları $1, \alpha, \dots, \alpha^{n-1}$ olan $\operatorname{RS}_{q^m}[n, n - \delta + 1]$'in alt cisim alt kodudur.
:::

::: proof
$c \in \mathbb{F}_q^n$ olsun. @thm:rsb-cyclic-rs ve @thm:cycc-zeros gereğince $c$, ancak ve ancak $j = 1, \dots, \delta - 1$ için $c(\alpha^j) = 0$ ise Reed-Solomon kodundadır. @prop:ffc-conjugate-spectrum gereğince $\mathbb{F}_q$ üzerindeki bir kelimenin dönüşümü için $C_{qj} = C_j^q$'dur. Demek ki o zaman $K_1, \dots, K_{\delta - 1}$ yan kümelerindeki her $j$ için $c(\alpha^j) = 0$'dır. Bu, $c$'nin BCH kodunda olduğunu söyler. Karşıtı açıktır, çünkü bu yan kümeler $1, \dots, \delta - 1$'i içerir.
:::

@fig:rsb-subfield iki boyutu uzunluk 15 için karşılaştırır.

::: figure fig:rsb-subfield {fig=d5-rsb-subfield width=1}
$\operatorname{RS}_{16}[15, k]$'nin içindeki ikili kelimeler. Her $k$ için açık renkli sütun $\mathbb{F}_{16}$ üzerindeki $k$ boyutu, koyu sütun ikili alt kodun $\mathbb{F}_2$ üzerindeki boyutudur.
:::

$k = 11$ için $\delta = 5$'tir ve ikili alt kod $[15, 7, 5]$ kodudur. $n - m(n - k) = 15 - 16$ sınırı orada hiçbir şey söylemez. Eşlenik sıfırlar BCH kodlarını genel sınırın gösterdiğinden daha büyük yapar.

## Dual kodun izi

$\mathbb{F}_{q^m}$ üzerindeki bir $y = (y_1, \dots, y_n)$ kelimesi için, $\mathbb{F}_{q^m}$'den $\mathbb{F}_q$'ya @eq:ffc-trace içindeki izle, $\operatorname{Tr}(y) = (\operatorname{Tr}(y_1), \dots, \operatorname{Tr}(y_n))$ olsun. $\mathbb{F}_{q^m}$ üzerindeki doğrusal bir $D$ kodu için $\operatorname{Tr}(D) = \{\operatorname{Tr}(y) : y \in D\}$ kümesi $\mathbb{F}_q$ üzerinde doğrusal bir koddur.

::: theorem thm:rsb-delsarte (Delsarte teoremi) {lean="none: needs the trace form between the two fields and a dual space argument over both fields; the proof is long"}
$C$, $\mathbb{F}_{q^m}$ üzerinde uzunluğu $n$ olan doğrusal bir kod olsun. O zaman
$$ \bigl( C|_{\mathbb{F}_q} \bigr)^{\perp} = \operatorname{Tr}(C^{\perp}) . $$ {#eq:rsb-delsarte}
Soldaki dual $\mathbb{F}_q^n$'de, sağdaki dual $\mathbb{F}_{q^m}^n$'de alınır.
:::

::: proof
$\operatorname{Tr}(C^{\perp})$'in $\mathbb{F}_q^n$'deki dualinin $C|_{\mathbb{F}_q}$ olduğunu gösteriyoruz. İddia, dual almakla elde edilir (@prop:lcod-double-dual).

$x \in \mathbb{F}_q^n$ ve $y \in \mathbb{F}_{q^m}^n$ için, iz $\mathbb{F}_q$-doğrusal olduğundan
$$ x \cdot \operatorname{Tr}(y) = \sum_i x_i \operatorname{Tr}(y_i) = \operatorname{Tr}(x \cdot y) . $$ {#eq:rsb-trace-dot}
$x \in C|_{\mathbb{F}_q}$ ve $y \in C^{\perp}$ ise sağ taraf $\operatorname{Tr}(0) = 0$'dır. Demek ki $x$, $\operatorname{Tr}(C^{\perp})$'e ortogonaldir.

Tersine, $x \in \mathbb{F}_q^n$, $\operatorname{Tr}(C^{\perp})$'e ortogonal olsun ve $y \in C^{\perp}$ olsun. Her $\lambda \in \mathbb{F}_{q^m}$ için $\lambda y$ kelimesi de $C^{\perp}$'dedir. Demek ki her $\lambda$ için $\operatorname{Tr}(\lambda (x \cdot y)) = 0$'dır. @thm:ffc-trace-functionals gereğince $\lambda \mapsto \operatorname{Tr}(a \lambda) = 0$ fonksiyonelini yalnızca $a = 0$ verir. Demek ki $x \cdot y = 0$'dır. Bu her $y \in C^{\perp}$ için geçerlidir, dolayısıyla $x \in (C^{\perp})^{\perp} = C$'dir.
:::

::: example ex:rsb-trace-dual (İki hata düzelten kodun duali)
$C = \operatorname{RS}_{32}[31, 27]$, noktaları $\alpha^0, \dots, \alpha^{30}$ olan kod olsun. @thm:rsb-cyclic-rs gereğince denetim matrisinin satırları $j = 1, 2, 3, 4$ için $(\alpha^{ij})_i$'dir. Demek ki $[31, 21, 5]$ kodunun duali, harfleri şunlar olan kelimelerden oluşur:
$$ \operatorname{Tr}(a_1 X + a_2 X^2 + a_3 X^3 + a_4 X^4) \qquad (X = \alpha^i) . $$
$\operatorname{Tr}(z^2) = \operatorname{Tr}(z)$'dir ve her eleman bir karedir. Demek ki $a_2 X^2$ ve $a_4 X^4$'ü birinci terimin içine taşıyabiliriz. Kelimeler $a, b \in \mathbb{F}_{32}$ olan $\operatorname{Tr}(aX + bX^3)$'lerdir. $31 - 21 = 10$ boyutunun gerektirdiği gibi bunlardan $2^{10}$ tane vardır.
:::

## Alternant kodlar ve Goppa kodları

Bir GRS kodunun bir alt cisim alt koduna alternant kod denir. Noktaları ve çarpanları serbesttir, dolayısıyla bunlar BCH kodlarından çok daha fazladır. Goppa kodları bu ailenin bir parçasıdır; bu parçada çarpanları, $\mathbb{F}_{q^m}$ üzerinde, $\alpha_i$ noktaları arasında kökü olmayan bir $G$ polinomu verir. Bir $c \in \mathbb{F}_q^n$ kelimesi, $c_i/(x - \alpha_i)$'lerin toplamı $G$ modülünde 0 olduğunda Goppa kodundadır. [@macwilliams1977] kitabının 12. bölümü onları inceler. Bölüm 8'in polinom yöntemleri onlar için de kullanılır.

::: check chk:rsb-subfield
1. $C$, $\mathbb{F}_{q^m}$ üzerinde uzunluğu $n$ olan tekrar kodu olsun. $C|_{\mathbb{F}_q}$ ve $\operatorname{Tr}(C)$'yi bulun.
2. @prop:rsb-subfield-dimension, $\operatorname{RS}_{16}[15, 13]$'ün ikili alt kodu için hangi sınırı verir ve gerçek boyut nedir?
3. @thm:rsb-delsarte ispatı, $C^{\perp}$'in $\mathbb{F}_{q^m}$'nin bütün elemanlarıyla çarpma altında kapalı olduğunu nerede kullanır?
:::
