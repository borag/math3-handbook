---
title: N3 ne yaptı ve geriye ne kaldı
source: content/N6-measure/01-riemann-not-enough/02-riem-n3.md
source_hash: "179d24e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3, @sec:riem-limits içindeki örneklerle zaten karşılaştı ve bir aralık üzerindeki integrali onardı. Bu kısım, N3'ün ne yaptığını ve neyi vermediğini hatırlatır.

## Rasyonel sayıları örtmek

Bir hesapla başlayalım. @fig:riem-rational-spikes içindeki her sivri uca, merkezi $r_n$ ve uzunluğu $\varepsilon 2^{-n-1}$ olan bir açık aralık koyun. $\varepsilon = \frac1{10}$ için ilk beş aralığın uzunlukları şunlardır:
$$ 0.025, \quad 0.0125, \quad 0.00625, \quad 0.003125, \quad 0.0015625 , $$
Kaç aralık alırsak alalım toplam en çok $\frac{\varepsilon}{2} = 0.05$ kalır. $\varepsilon$ keyfî olduğu için $[0, 1]$ aralığındaki rasyonel sayılar, N3 anlamında [[measure-zero|sıfır ölçülü]]dür: her $\varepsilon > 0$ için bu sayılar, $\sum_k |I_k| < \varepsilon$ olan açık $I_1, I_2, \dots$ aralıklarının birleşiminde yer alır (@def:leb-measure-zero).

Aynı örtü her liste için işe yarar.

::: proposition prop:riem-rationals-null (Sayılabilir kümeler sıfır ölçülüdür)
Her [[countable-set|sayılabilir]] $A \subseteq \mathbb{R}$ kümesi sıfır ölçülüdür. Özellikle bütün rasyonel sayıların kümesi $\mathbb{Q}$ ve $\mathbb{Q} \cap [0, 1]$ kümesi sıfır ölçülüdür.
:::

::: proof
$A$ sonluysa ya da boşsa noktalarını $a_1, \dots, a_m$ diye, değilse $a_1, a_2, \dots$ diye sıralayın (@def:countable). $\varepsilon > 0$ olsun ve $I_n$, merkezi $a_n$ olan, uzunluğu $\varepsilon 2^{-n-1}$ olan açık aralık olsun. O zaman $A \subseteq \bigcup_n I_n$ ve $\sum_n |I_n| \le \varepsilon \sum_{n \ge 1} 2^{-n-1} = \frac{\varepsilon}{2} < \varepsilon$ olur. $\mathbb{Q}$ kümesi sayılabilirdir (@thm:rationals-countable), onun alt kümesi $\mathbb{Q} \cap [0, 1]$ de öyledir.
:::

@fig:riem-rational-spikes içindeki $r_1, r_2, \dots$ listesi, $[0, 1]$ aralığındaki rasyonel sayıları paydalarına göre sıralar ve `slices` programı listeyi bu sırayla kurar.

::: algorithm alg:riem-rationals (Birim aralığın rasyonel sayıları paydaya göre)
1. girdi: en büyük payda $Q$
2. listeye $0 = \frac01$ ve $1 = \frac11$ ile başlayın
3. $q = 2, \dots, Q$ için
4. | $p = 1, \dots, q - 1$ için
5. | | $\gcd(p, q) = 1$ ise $\frac{p}{q}$ sayısını listeye ekleyin
6. listeyi döndürün
:::

```go file=examples/N6/slices/slices.go region=rationals
rs := []Frac{{0, 1}, {1, 1}}
for q := 2; q <= qmax; q++ {
    for p := 1; p < q; p++ {
        if gcd(p, q) == 1 {
            rs = append(rs, Frac{p, q})
        }
    }
}
return rs
```

Paketin testi, $Q = 8$ için tekrarsız $23$ rasyonel sayı çıktığını kontrol eder. Ayrıca ispattaki örtünün `Cover` ile hesaplanan hâlinin toplam uzunluğunun $\varepsilon / 2$ değerinin altında kaldığını ve her $r_n$ sayısının kendi aralığının içine düştüğünü kontrol eder.

$a < b$ olan bir $[a, b]$ aralığı sıfır ölçülü değildir (@thm:leb-interval-not-null). Sayılamaz [[cantor-set|Cantor kümesi]] ise sıfır ölçülüdür (@ex:leb-cantor-null). Yani sıfır ölçülü olmak, saymayla değil büyüklükle ilgilidir.

## Lebesgue ölçütü

N3'ün örnekleri açıklayan ilk sonucu Lebesgue ölçütüdür: $[a, b]$ üzerinde sınırlı bir fonksiyon, ancak ve ancak süreksizlik noktaları sıfır ölçülü bir küme oluşturuyorsa Riemann integrallenebilirdir (@thm:leb-criterion). Dirichlet fonksiyonu $[0, 1]$ üzerinde her yerde süreksizdir; $\mathbf 1_S$ ve Volterra'nın $V'$ fonksiyonu şişman Cantor kümesi $S$ üzerinde süreksizdir. Öte yandan [[thomae-function|Thomae fonksiyonu]] tam olarak rasyonel sayılarda süreksizdir. Bu küme @prop:riem-rationals-null gereğince sıfır ölçülüdür ve fonksiyon integrallenebilirdir.

Ölçüt bir çare de önerir. Bir fonksiyonun sıfır ölçülü bir küme üzerindeki değeri önemli olmamalıysa, sıfır ölçülü $\mathbb{Q} \cap [0, 1]$ kümesi dışında $0$ olan $D$ fonksiyonunun integrali $0$ olmalıdır.

## Riesz integrali

N3 sonra bunun gerçekleştiği bir integral kurdu. Bir $\varphi$ basamak fonksiyonunun integrali $\sum_i c_i (x_i - x_{i-1})$ toplamıdır (@def:leb-step-function). Üst fonksiyon, integralleri sınırlı olan artan bir basamak fonksiyonları dizisinin hemen her yerdeki limitidir. İki üst fonksiyonun farkı olan bir fonksiyon [[lebesgue-integrable|Lebesgue integrallenebilir]]dir ve integrali, bu iki üst fonksiyonun integrallerinin farkıdır (@def:leb-integrable, @def:leb-integral). Riemann integrallenebilir bir fonksiyon için yeni integral eskisiyle aynıdır (@thm:leb-riemann-agree).

Bu integralle @sec:riem-limits içindeki üç örneğin hepsi onarılmış olur. Dirichlet fonksiyonu [[almost-everywhere|hemen her yerde]] $0$'dır, bu yüzden integrallenebilirdir ve integrali $0$'dır. $\mathbf 1_S$ göstergesi, $u = \lim (1 - \varphi_k)$ üst fonksiyonu için $1 - u$ biçimindedir, bu yüzden integrallenebilirdir ve integrali $1 - \frac12 = \frac12$'dir. N3, monoton ve baskın yakınsaklığı (@thm:leb-monotone-convergence, @thm:leb-dominated-convergence) ve $L^1$ uzayının tamlığını (@thm:leb-l1-complete) ifade etti. Bunları Bölüm 6 ve Bölüm 8 ispatlar.

## Geriye kalanlar

Riesz integrali tek bir aralık üzerindeki basamak fonksiyonlarından kuruldu ve bu, onu dört yönden sınırlar.

1. Kümelerin büyüklükleri. N3 yalnızca bir kümenin sıfır ölçülü olup olmadığına karar verir.
2. Küre ya da yazı tura atışları uzayı gibi başka uzaylar.
3. Sayma ölçüsü ya da artan bir fonksiyonun $dF$ ölçüsü gibi başka ölçüler.
4. Genel bir teori: her ölçü için limit teoremleri, Fubini teoremi ve türev alma.

Bu bölümün geri kalanı, $\mathbb{R}$ üzerinde en doğal büyüklük kavramının ne olacağını sorar ve bunun bütün kümeler üzerinde tanımlanamayacağını bulur.

::: check chk:riem-n3
1. $\{1, \frac12, \frac13, \dots\}$ kümesini, toplam uzunluğu $\frac1{100}$'den küçük açık aralıklarla örtün.
2. $[0, 1]$ aralığında sonlu ondalık açılımı olan sayıların kümesi sıfır ölçülü müdür?
3. Thomae fonksiyonu irrasyonel sayılarda $0$'dır. $[0, 1]$ üzerindeki Riemann integrali nedir ve neden?
:::
