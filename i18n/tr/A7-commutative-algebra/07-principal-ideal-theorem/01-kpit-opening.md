---
title: "Kaç denklem"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/01-kpit-opening.md
source_hash: "84fcffbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzayda bir $f(x, y, z) = 0$ polinom denklemi bir yüzey belirler, iki denklem ise genellikle bir eğri belirler. Verilen bir eğri kaç denklem gerektirir? Bir doğru iki denklem gerektirir. Bu bölüm, cebirsel kapalı bir cisim üzerinde bir eğrinin hiçbir zaman ikiden az denklemle belirlenemeyeceğini ve bazı eğrilerin ideallerinin üreteçleri olarak ikiden fazlasına ihtiyaç duyduğunu gösterir. $\mathbb{R}$ üzerinde bu geçerli değildir: tek başına $x^2 + y^2 = 0$ denklemi uzayda bir doğru belirler. Teorem asallar hakkındadır ve $(x^2 + y^2)$ asalının yüksekliği yine de $1$'dir.

## Burulmuş kübik

$k$ bir cisim olsun. Burulmuş kübik, $\mathbb{P}^3$ projektif uzayında şu noktaların $C$ eğrisidir:
$$ (x : y : z : w) = (s^3 : s^2 t : s t^2 : t^3) . $$ {#eq:kpit-cubic}
Noktaları üç kuadratik denklemi sağlar; bunlar bir matrisin $2 \times 2$ minörleridir:
$$ \begin{pmatrix} x & y & z \\ y & z & w \end{pmatrix} , \qquad xz - y^2 = 0 , \quad xw - yz = 0 , \quad yw - z^2 = 0 . $$ {#eq:kpit-minors}
@sec:kpit-examples, bu üç kuadriğin bir $\mathfrak{P}$ asal idealini ürettiğini ispatlar. $k$ sonsuz iken $\mathfrak{P}$, $C$ üzerindeki koni üzerinde sıfır olan bütün polinomların idealidir. Bunlardan ikisi yetmez. $xz = y^2$ ile $yw = z^2$ yüzeylerinin kesişimi, $C$ ile, üzerinde $y = z = 0$ olan $L$ doğrusunun birleşimidir (@fig:kpit-opening). Gerçekten de $w = 1$ haritasında ikinci denklem $y = z^2$ verir, o zaman birincisi $z(x - z^3) = 0$ olarak okunur. $z \neq 0$ için bu, $C$'nin $(z^3 : z^2 : z : 1)$ noktasıdır, $z = 0$ için ise $L$'nin bir noktasıdır. $w = 0$ için ikinci denklem $z = 0$, birincisi $y = 0$ verir. Bu, ikisinin de üzerinde bulunan $(1 : 0 : 0 : 0)$ noktasıdır.

## İki sayı

Bir ideale iki sayı bağlıdır. Biri, üreteçlerin en az sayısıdır. Öteki yüksekliğidir, yani onu içeren asalların yüksekliklerinin en küçüğüdür. Geometrik olarak yükseklik, sıfır kümesinin koboyutudur. $\mathfrak{P}$ için, $C$ üzerindeki koni $k^4$ içinde bir yüzeydir, dolayısıyla koboyut $4 - 2 = 2$'dir. Yine de $\mathfrak{P}$ üç üretece ihtiyaç duyar.

Krull yükseklik teoremi bu iki sayıyı karşılaştırır. $n$ üreteci olan bir ideal üzerinde minimal olan bir asalın yüksekliği en çok $n$'dir. Demek ki cebirsel kapalı bir cisim üzerinde $n$ denklem, koboyutu $n$'den büyük olan boş olmayan bir kümeyi hiçbir zaman belirlemez. Burulmuş kübik, idealin kendisi için bir karşıtın geçerli olmadığını gösterir. Daha zayıf bir karşıt geçerlidir: @thm:kpit-converse gereğince $\mathfrak{P}$, iki üreteci olan bir ideal üzerinde minimaldir. Hatta cebirsel kapalı bir cisim üzerinde iki denklem, @sec:kpit-examples kısmının ispatladığı gibi, $C$'yi küme olarak belirler.

@sec:kpit-avoidance asaldan kaçınmayı ispatlar ve bir idealin yüksekliğini tanımlar. @sec:kpit-principal esas ideal teoremini ispatlar, @sec:kpit-height onu $n$ üretece genişletir. @sec:kpit-converse asallar için karşıtı ispatlar, @sec:kpit-consequences ise iki sonuç çıkarır: tek türlü çarpanlama için bir test ve $\dim A[x] = \dim A + 1$. @sec:kpit-examples burulmuş kübiği ve Nagata'nın sonsuz boyutlu halkasını ele alır, @sec:kpit-fibres ise bir halkanın boyutunu lifleriyle sınırlar.

::: check chk:kpit-opening
1. @eq:kpit-cubic noktalarının @eq:kpit-minors içindeki üç denklemi sağladığını kontrol edin.
2. $y = z = 0$ doğrusunun $xz = y^2$ ve $yw = z^2$ kuadriklerinin üzerinde bulunduğunu ve $xw = yz$ kuadriğiyle iki noktada kesiştiğini gösterin.
:::
