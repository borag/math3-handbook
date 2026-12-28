---
title: Hileli bir paranın bin atışı
source: content/P5-information-theory/04-equipartition/01-aepr-opening.md
source_hash: "421a1925"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1$ olasılığı $0.1$, $0$ olasılığı $0.9$ olan parayı alın ve $1000$ kez atın. Hangi kelimeyi bekleriz?

En olası kelime $00 \ldots 0$'dır. Bir $0$ yerine gelen her $1$ olasılığı $9$'a böler, bu yüzden başka hiçbir kelime bu kadar olası değildir. Olasılığı $0.9^{1000} = 1.7 \cdot 10^{-46}$, yani $2^{-152.0}$'dır. Ama kimse onu görmeyi beklemez. Bir arkadaşımız tek bir $1$ bile olmayan $1000$ atış bildirirse, paranın bize söz verilen para olmadığını düşünürüz.

$k$ tane bir içeren bir kelimenin olasılığı $0.1^k \cdot 0.9^{1000 - k}$'dir. $k = 100$ için bu $2^{-469.0}$'dır. Demek ki sıfırlardan oluşan kelime, $100$ tane bir içeren herhangi bir kelimeden $9^{100} = 2^{317}$ kat daha olasıdır. Yine de birlerin sayısı $0$'dan çok daha sık $100$ olur. Bunun nedeni, $100$ tane bir içeren kelimelerin çok sayıda olmasıdır: $\binom{1000}{100}$, yani yaklaşık $2^{464.4}$ tane.

Tablo iki etkiyi de gösterir. Bütün logaritmalar $2$ tabanındadır.

| Birler | kelime sayısının $\log$'u | bir kelimenin olasılığının $\log$'u | Bütün bu kelimelerin olasılığı |
| --- | --- | --- | --- |
| $0$ | $0$ | $-152.0$ | $1.7 \cdot 10^{-46}$ |
| $50$ | $282.3$ | $-310.5$ | $3.2 \cdot 10^{-9}$ |
| $85$ | $415.1$ | $-421.4$ | $0.0122$ |
| $100$ | $464.4$ | $-469.0$ | $0.0420$ |
| $115$ | $510.2$ | $-516.5$ | $0.0119$ |
| $150$ | $605.0$ | $-627.5$ | $1.7 \cdot 10^{-7}$ |

Satırdan satıra kelimelerin sayısı büyür, her kelimenin olasılığı ise düşer. $100$ bir yakınında iki etki dengelenir. $464.4$ ve $469.0$ üsleri, ikisi de büyük olduğu hâlde, birbirinden $5$'ten daha az farklıdır.

## Kısa bir liste

Şimdi sonucu yüksek bir olasılıkla içeren bir kelime listesi istiyoruz. Bütün kelimelerin listesinde $2^{1000}$ kayıt vardır ve bunlardan birini göstermek için $1000$ bit gerekir. Yalnızca $85$ ile $115$ arasında bir içeren kelimeleri alın. Sayıları ve olasılıkları şöyledir:
$$ \sum_{k=85}^{115} \binom{1000}{k} \approx 2^{510.4} , \qquad \sum_{k=85}^{115} \binom{1000}{k} \, 0.1^k \, 0.9^{1000 - k} \approx 0.898 . $$ {#eq:aepr-band}
Demek ki $1000$ durumun $898$'inde $511$ bit yeter. Bitlerin neredeyse yarısından tasarruf ederiz. Liste, bütün kelimelerin yalnızca $2^{-489.6}$ kadarlık kısmını içerir.

Program iki toplamı da kesin tam sayılarla hesaplar, bu yüzden yuvarlama sonucu bozamaz. $1$ olasılığı `a/b` kesridir ve bütün kelimeler ortak $b^n$ paydasını alır.

```go file=examples/P5/typical/typical.go region=band
// Band returns the logarithm of the number of words of n bits with lo to hi
// ones, and their probability if a bit is 1 with the chance a/b.
func Band(n, lo, hi, a, b int64) (logSize, prob float64) {
    size, weight := new(big.Int), new(big.Int)
    for k := lo; k <= hi; k++ {
        c := new(big.Int).Binomial(n, k)
        size.Add(size, c)
        weight.Add(weight, c.Mul(c, wordWeight(n, k, a, b)))
    }
    prob, _ = new(big.Rat).SetFrac(weight, power(b, n)).Float64()
    return Log2(size), prob
}
```

$469.0$ sayısı $1000 \cdot h(0.1)$'dir; burada $h$, Bölüm 1'deki ikili entropi fonksiyonudur. Demek ki entropi burada bir üs olarak ortaya çıkar. $100$ tane bir içeren bir kelimenin olasılığı $2^{-1000 \, h(0.1)}$'dir ve gerçekten gelen kelimelerin üssü neredeyse budur. Bölümün geri kalanı bu resim hakkında üç şeyi açıklar:

1. gelen kelimenin üssünün, yalnızca madenî paralar için değil her dağılım için, neden $nH$'ye yakın olduğunu;
2. $0.99$ gibi verilen bir olasılık için kaç kelimeye ihtiyacımız olduğunu;
3. harfler birbirine bağlıysa $H$'nin yerini neyin aldığını.

::: check chk:aepr-opening
1. Bu paranın $1000$ atışında hangisi daha olasıdır: $00 \ldots 0$ kelimesi mi, yoksa $1, \ldots, 100$ yerlerinde $1$ ve başka yerlerde $0$ olan belli bir kelime mi? Birlerin hangi sayısı daha olasıdır, $0$ mı $100$ mü?
2. Hilesiz bir para için resim nasıl görünür? Orada $0.898$ olasılığı için kaç kelime gerekir?
3. $100$ bir için tablodaki üslerin toplamı $464.4 - 469.0 = -4.6$'dır. $2^{-4.6}$ ne anlama gelir?
:::
