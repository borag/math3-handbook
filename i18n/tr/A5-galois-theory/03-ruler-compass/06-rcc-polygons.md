---
title: Düzgün çokgenler
source: content/A5-galois-theory/03-ruler-compass/06-rcc-polygons.md
source_hash: "1605df0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim çembere içten çizilen ve bir köşesi 1 noktasında olan düzgün $n$-genin köşeleri $1, \zeta, \zeta^2, \dots, \zeta^{n-1}$ sayılarıdır. Burada $\zeta = \zeta_n = e^{2\pi i/n}$ olur. $\zeta$ çizildikten sonra kuvvetleri @prop:rcc-field gereğince çizilebilir, dolayısıyla her köşe de çizilebilir. Bu yüzden düzgün $n$-gen, ancak ve ancak $\zeta_n$ çizilebilir bir sayı ise, ya da buna denk olarak $\cos(2\pi/n)$ çizilebilir ise çizilebilir (@sec:rcc-trisect). Yunanlılar $n = 3, 4, 5, 6, 8, 10, 15$ için $n$-genleri ve bunlardan kenar sayısı art arda iki katına çıkarılarak elde edilen bütün çokgenleri çizdi. Bu kısım, yedigenin listede neden bulunmadığını gösterir.

## Beşgen

::: proposition prop:rcc-pentagon (72 derecenin kosinüsü)
$$ \cos 72^\circ = \frac{\sqrt 5 - 1}{4} . $$
Dolayısıyla düzgün beşgen çizilebilir.
:::

::: proof
$\zeta = e^{2\pi i/5}$ olsun. $\zeta^5 = 1$ ve $\zeta \neq 1$ olduğundan $\zeta^5 - 1$ ifadesini $\zeta - 1$ ifadesine bölmek $1 + \zeta + \zeta^2 + \zeta^3 + \zeta^4 = 0$ verir. $\eta = \zeta + \zeta^4 = 2\cos 72^\circ$ ve $\eta' = \zeta^2 + \zeta^3 = 2\cos 144^\circ$ olsun. O zaman $\eta + \eta' = -1$ olur ve
$$ \eta\eta' = \zeta^3 + \zeta^4 + \zeta^6 + \zeta^7 = \zeta^3 + \zeta^4 + \zeta + \zeta^2 = -1 . $$
Böylece $\eta$ ve $\eta'$, $x^2 + x - 1$ polinomunun kökleridir. Bu kökler $\frac{-1 \pm \sqrt 5}{2}$ sayılarıdır. $\cos 72^\circ > 0$ olduğundan $\eta = \frac{\sqrt 5 - 1}{2}$ ve $\cos 72^\circ = \eta/2$ bulunur.
:::

::: lean prop:rcc-pentagon
:::

İspat, $\zeta^k$ köklerini ikişerli gruplayıp toplamlar için bir ikinci dereceden denklem buldu. Gauss bu gruplamayı bir yönteme dönüştürdü ve Bölüm 7 bu yöntemi 17-gen için kullanır. @fig:rcc-pentagon içindeki resim formülü bir çizime dönüştürür.

::: figure fig:rcc-pentagon {fig=a5-rcc-pentagon width=0.75}
Formülden beşgen. (1) 0 ile $-1$ noktalarının orta noktası $M = -\frac12$. (2) Merkezi $M$ olan ve $i$ noktasından geçen çemberin yarıçapı $\frac{\sqrt 5}{2}$'dir ve bu çember pozitif gerçek eksenle $\eta = \frac{\sqrt 5 - 1}{2}$ noktasında kesişir. (3) Gerçek eksene $\eta/2 = \cos 72^\circ$ noktasında çizilen dikme, birim çemberle $\zeta$ ve $\zeta^4$ noktalarında kesişir. (4) Uzunluğu $\lvert\zeta - 1\rvert$ olan yaylar öbür köşeleri verir.
:::

## Yedigen

::: proposition prop:rcc-heptagon (Yedigen çizilemez)
$2\cos(2\pi/7)$ sayısı, $\mathbb{Q}$ üzerinde indirgenemez olan $x^3 + x^2 - 2x - 1$ polinomunun bir köküdür. Dolayısıyla $\cos(2\pi/7)$ sayısının derecesi 3'tür ve düzgün yedigen çizilemez.
:::

::: proof
$\zeta = e^{2\pi i/7}$ olsun, yani $1 + \zeta + \dots + \zeta^6 = 0$. $\eta_1 = \zeta + \zeta^6$, $\eta_2 = \zeta^2 + \zeta^5$ ve $\eta_3 = \zeta^3 + \zeta^4$ olsun. O zaman $\eta_k = 2\cos(2\pi k/7)$ ve $\eta_1 + \eta_2 + \eta_3 = -1$ olur. Çarpımları açıp üsleri 7 modülünde indirgeyince şunları buluruz:
$$ \eta_1\eta_2 = \eta_1 + \eta_3, \qquad \eta_2\eta_3 = \eta_1 + \eta_2, \qquad \eta_1\eta_3 = \eta_2 + \eta_3 . $$
Örneğin $\eta_1\eta_2 = \zeta^3 + \zeta^6 + \zeta^8 + \zeta^{11} = \zeta^3 + \zeta^6 + \zeta + \zeta^4$. Üç çarpımın toplamı $2(\eta_1 + \eta_2 + \eta_3) = -2$ eder. Son olarak $\eta_1\eta_2\eta_3 = (\eta_1 + \eta_3)\eta_3 = \eta_2 + \eta_3 + \eta_3^2$ ve $\eta_3^2 = \zeta^6 + 2 + \zeta^8 = \eta_1 + 2$ olur. Böylece çarpım $\eta_1 + \eta_2 + \eta_3 + 2 = 1$ eder. Vieta formülleri (@eq:splf-vieta) gereğince $\eta_k$ sayıları şu polinomun kökleridir:
$$ x^3 + x^2 - 2x - 1 . $$
Rasyonel bir kök $\pm 1$ olurdu ve bunlar $-1$ ile $1$ değerini verir. Dolayısıyla bu üçüncü dereceden polinom @thm:irrt-degree-three gereğince indirgenemezdir ve $\eta_1$ sayısının derecesi 3'tür. @thm:rcc-wantzel gereğince $\cos(2\pi/7) = \eta_1/2$ çizilebilir değildir.
:::

::: lean prop:rcc-heptagon
:::

@fig:rcc-heptagon içindeki resim, üç $\eta_k/2$ sayısını düşey kirişlerin ayakları olarak gösterir.

::: figure fig:rcc-heptagon {fig=a5-rcc-heptagon width=0.6}
Birim çember üzerindeki düzgün yedigenin yedi köşesi $\zeta^k$. $\zeta^k$ noktasından $\zeta^{7-k}$ noktasına çizilen kiriş düşeydir ve gerçek eksenle $\cos(2\pi k/7) = \eta_k/2$ noktasında kesişir. $\eta_1, \eta_2, \eta_3$ sayıları, indirgenemez $x^3 + x^2 - 2x - 1$ polinomunun kökleridir.
:::

## Fermat asalları ve Gauss teoremi

Düzgün $n$-gen hangi $n$ için çizilebilir? $\zeta_n$ sayısının derecesi bunu belirler ve asal kuvvetler için bu derece bilinir.

::: lemma lem:rcc-prime-power (Mertebesi asal kuvvet olan bir birim kökün derecesi)
$p$ bir asal, $a \geq 1$ ve $\zeta = e^{2\pi i/p^a}$ olsun. O zaman $\zeta$ sayısının $\mathbb{Q}$ üzerindeki derecesi $p^{a-1}(p - 1)$'dir.
:::

::: proof
$y = x^{p^{a-1}}$ olsun ve şunu tanımlayalım:
$$ \Phi(x) = \frac{x^{p^a} - 1}{x^{p^{a-1}} - 1} = 1 + y + y^2 + \dots + y^{p-1} , $$
bu, $\mathbb{Z}[x]$ içinde derecesi $p^{a-1}(p - 1)$ olan bir monik polinomdur. $\zeta^{p^a} = 1$ ve $\zeta^{p^{a-1}} \neq 1$ olduğundan $\zeta$, $\Phi$ polinomunun köküdür. $\Phi$ polinomunun indirgenemez olduğunu, $\Phi(x + 1)$ polinomuna Eisenstein ölçütünü uygulayarak gösteririz. @prop:irrt-shift gereğince bu yeterlidir. Her $b$ için $p$ modülünde $(x - 1)^{p^b} \equiv x^{p^b} - 1$ olur, çünkü bir $p$. kuvvetin ortadaki binom katsayıları $p$ ile bölünür. Böylece $p$ modülünde şunu buluruz:
$$ \Phi(x) \equiv \frac{(x - 1)^{p^a}}{(x - 1)^{p^{a-1}}} = (x - 1)^{p^{a-1}(p-1)}, \qquad \Phi(x + 1) \equiv x^{p^{a-1}(p-1)} . $$
Yani $\Phi(x + 1)$ polinomunun baş katsayı dışındaki her katsayısı $p$ ile bölünür. $x = 1$ için $y = 1$ olduğundan sabit terim $\Phi(1) = p$'dir ve $p^2$ onu bölmez. @thm:irrt-eisenstein gereğince $\Phi(x + 1)$ indirgenemezdir, dolayısıyla $\Phi$ da indirgenemezdir. Böylece $\Phi$, $\zeta$ sayısının minimal polinomudur.
:::

::: lean lem:rcc-prime-power
:::

$a = 1$ için bu, A4'teki $1 + x + \dots + x^{p-1}$ polinomunun indirgenemezliğidir (@prop:irrt-cyclotomic-prime). Düzgün çokgenlerin izin verdiği asalların özel bir biçimi vardır.

::: definition def:rcc-fermat-prime (Fermat asalı)
$k \geq 0$ olmak üzere $2^{2^k} + 1$ biçimindeki asal sayıya **Fermat asalı** (Fermat prime) denir.
:::

::: lean def:rcc-fermat-prime
:::

$k = 0, 1, 2, 3, 4$ için $2^{2^k} + 1$ sayıları 3, 5, 17, 257 ve 65 537'dir ve hepsi asaldır. Fermat bu biçimdeki bütün sayıların asal olduğunu sanmıştı. Euler, $2^{32} + 1 = 641 \cdot 6\,700\,417$ olduğunu buldu. Başka hiçbir Fermat asalı bilinmiyor.

::: theorem thm:rcc-polygon-necessary (Hangi düzgün çokgenler çizilebilir: gerekli koşul) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Düzgün $n$-gen çizilebilirse
$$ n = 2^k p_1 p_2 \cdots p_r $$
olur. Burada $k \geq 0$ ve $p_1, \dots, p_r$ birbirinden farklı Fermat asallarıdır.
:::

::: proof
$\zeta_n$ çizilebilir olsun ve $p^a$, $n$ sayısını bölen bir asal kuvvet olsun. O zaman $\zeta_n^{n/p^a} = e^{2\pi i/p^a}$ çizilebilirdir, dolayısıyla @lem:rcc-prime-power ve @thm:rcc-wantzel gereğince $p^{a-1}(p - 1)$ sayısı 2'nin bir kuvvetidir. $p$ asalı tek sayı ise bu, $a = 1$ ve $p - 1 = 2^m$ olmasını gerektirir. Yani tek sayı olan her asal, $n$ sayısını en çok bir kez böler ve $2^m + 1$ biçimindedir.

Geriye $m$ sayısının 2'nin bir kuvveti olduğunu göstermek kalıyor. $m = st$ olsun ve $t > 1$ tek sayı olsun. $t$ tek sayı olduğunda $u + 1$ sayısı $u^t + 1$ sayısını böldüğünden $2^s + 1$ sayısı $2^{st} + 1$ sayısını böler ve $1 < 2^s + 1 < 2^m + 1$ olur. O zaman $2^m + 1$ asal değildir. Demek ki $m$ sayısının 1'den büyük ve tek sayı olan hiçbir $t$ çarpanı yoktur ve $m$, 2'nin bir kuvvetidir.
:::

Gauss bunun karşıtını 1801 tarihli Disquisitiones kitabında ispatladı [@gauss1801]: böyle her $n$ için $n$-gen çizilebilirdir. Beşgen $p = 5$ durumudur ve @ex:rcc-gauss-17, $p = 17$ durumudur. Bölüm 7 karşıtını $\mathbb{Q}(\zeta_n)$ cisminin Galois grubuyla ispatlar. @exr:rcc-phi-power-two alıştırması, $n$ üzerindeki koşulun $\varphi(n)$ sayısının 2'nin bir kuvveti olması anlamına geldiğini gösterir. Burada $\varphi$, Euler phi fonksiyonudur. @fig:rcc-polygons içindeki resim, koşulu sağlayan $n \leq 100$ sayılarını işaretler.

::: figure fig:rcc-polygons {fig=a5-rcc-polygons width=0.95}
Düzgün $n$-genin çizilebilir olduğu, 3'ten 100'e kadar olan $n$ sayıları; on satırlı ve on sütunlu bir ızgarada boyalı kareler olarak gösterilmiştir. Bunlardan 24 tane vardır: 3, 4, 5, 6, 8, 10, 12, 15, 16, 17, 20, 24, 30, 32, 34, 40, 48, 51, 60, 64, 68, 80, 85 ve 96.
:::

Bu testi bir bilgisayarda çalıştırmak hızlıdır.

::: algorithm alg:rcc-polygon-test (Düzgün n-gen için Gauss testi)
1. $n$ çift olduğu sürece $n$'yi 2'ye bölün
2. geriye kalan sayıyı bölen tek sayı olan her $p$ asalı için:
3. | $p^2$ bu sayıyı bölüyorsa ya da $p - 1$ sayısı 2'nin bir kuvveti değilse “geçmez” döndürün
4. “geçer” döndürün
:::

```go file=examples/A5/construct/construct.go region=polygon
// Constructible reports whether the regular n-gon passes the test of
// Gauss: n is a power of 2 times a product of distinct Fermat primes.
func Constructible(n int) bool {
    if n < 3 {
        return false
    }
    for n%2 == 0 {
        n /= 2
    }
    for p := 3; n > 1; p += 2 {
        if n%p != 0 {
            continue
        }
        n /= p
        if n%p == 0 || !FermatPrime(p) {
            return false
        }
    }
    return true
}

```

`TestPhiAgrees` testi, bu testin $n \leq 300$ olan her $n$ için “$\varphi(n)$ sayısı 2'nin bir kuvvetidir” koşuluyla uyuştuğunu kontrol eder. Bu $n$ sayılarından 37'si testi geçer.

::: check chk:rcc-polygons
1. Düzgün 12-gen, 14-gen, 20-gen ve 51-genden hangileri çizilebilir?
2. @lem:rcc-prime-power ile $e^{2\pi i/9}$ ve $e^{2\pi i/25}$ sayılarının derecesini bulun.
3. $2^2 + 1$ sayısının $2^6 + 1$ sayısını ve $2^4 + 1$ sayısının $2^{12} + 1$ sayısını böldüğünü gösterin. 65 ve 4097 neden Fermat asalı değildir?
:::
