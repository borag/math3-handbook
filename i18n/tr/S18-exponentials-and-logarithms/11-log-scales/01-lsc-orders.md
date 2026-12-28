---
title: Büyüklük mertebeleri
source: content/S18-exponentials-and-logarithms/11-log-scales/01-lsc-orders.md
source_hash: "4f3bcb4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bakteri yaklaşık 2 mikrometre uzunluğundadır, yani $2 \cdot 10^{-6}$ m. Dünya'nın çapı yaklaşık $1.27 \cdot 10^7$ m'dir. Bu iki uzunluğu ve aralarındaki bazı uzunlukları sıradan bir sayı doğrusu üzerinde göstermeye çalışın. @fig:lsc-linear (a) sonucu gösteriyor: bakteri, karınca, insan, Eyfel Kulesi ve Everest Dağı hep 0 işaretinin üzerinde duruyor. Bu doğruda Everest, Dünya'ya olan yolun binde birinden azını almıştır.

::: figure fig:lsc-linear {fig=s18-lsc-linear width=1}
Metre cinsinden altı uzunluk, iki ölçekte. (a) 0'dan 13 milyon metreye kadar doğrusal bir ölçekte bunlardan beşi 0 üzerine düşer. (b) Logaritmik bir ölçekte her $x$ uzunluğu $\log x$ yerinde durur ve altı uzunluk birbirinden ayrılır.
:::

@fig:lsc-linear (b) içindeki resimde ise her $x$ uzunluğu $\log x$ yerinde durur. Bakteri $\log(2 \cdot 10^{-6}) \approx -5.7$ yerindedir, insan $\log 1.7 \approx 0.23$ yerinde, Dünya ise $\log(1.27 \cdot 10^7) \approx 7.1$ yerindedir. Artık altı uzunluğun hepsi görünüyor ve doğru bize aralarında kaç tane 10 çarpanı olduğunu söylüyor.

## Logaritmik ölçek

::: definition def:lsc-scale (Logaritmik ölçek)
$k > 0$ olan bir uzunluk seçin. 1 sayısının işareti 0 konumunda olmak üzere, her $x > 0$ sayısının işaretini $k \log x$ konumuna koyan ölçeğe **logaritmik ölçek** denir. 1'den büyük sayılar sağa, 0 ile 1 arasındaki sayılar sola gider.
:::

Bölüm 7 bu ölçeği @fig:logd-common içindeki resimde çizdi, Bölüm 8 ise hesap cetveli için kullandı. $1, 10, 100, 1000$ işaretleri $0, k, 2k, 3k$ uzaklıklarında durur. $0.1$ işareti $-k$ yerindedir. 0 için ya da negatif sayılar için işaret yoktur, çünkü $\log x$ yalnızca $x > 0$ için vardır.

::: proposition prop:lsc-ratios (Eşit oranlar, eşit uzaklıklar)
$k$ uzunluklu bir logaritmik ölçekte, $0 < x \le y$ için $x$ işareti ile $y$ işareti arasındaki uzaklık $k \log \frac{y}{x}$'tir. Bu yüzden oranı aynı olan iki sayı çifti aynı uzaklıktadır ve bir sayıyı 10 ile çarpmak onun işaretini $k$ kadar kaydırır.
:::

::: proof
$y$ işareti $k \log y$ yerindedir, $x$ işareti $k \log x$ yerindedir. Uzaklık, bölüm kuralına (@thm:logl-quotient) göre $k \log y - k \log x = k \log \frac{y}{x}$ olur. Bu yalnızca $\frac{y}{x}$ oranına bağlıdır. $y = 10x$ için $k \log 10 = k$ olur.
:::

Sıradan bir doğruda eşit adımlar aynı sayıyı ekler. Logaritmik bir ölçekte eşit adımlar aynı sayıyla çarpar. Bu bölümün ana fikri budur.

## Büyüklük mertebesi

İki sayı birbirinden çok uzaksa çoğu zaman yalnızca her birine en yakın 10 kuvvetini önemseriz.

::: definition def:lsc-order (Büyüklük mertebesi)
$x > 0$ sayısının **büyüklük mertebesi**, $\log x$'e en yakın $n$ tam sayısıdır. $\log x$ iki tam sayının tam ortasındaysa büyük olanı alırız. İki sayının büyüklük mertebeleri arasındaki fark $m$ ise bu sayılar $m$ büyüklük mertebesi farklıdır.
:::

Yani $10^n$, logaritmik ölçekte $x$'e en yakın 10 kuvvetidir. Örneğin $\log 450 \approx 2.65$ olduğundan 450'nin büyüklük mertebesi 3'tür ve en yakın 10 kuvveti 1000'dir. Bir insanla Dünya $7 - 0 = 7$ büyüklük mertebesi farklıdır, çünkü $\log 1.7 \approx 0.23$ yuvarlanınca 0, $\log(1.27 \cdot 10^7) \approx 7.10$ yuvarlanınca 7 olur.

Mertebe 2 ile mertebe 3 arasındaki sınır nerededir? $\log x = 2.5$ olduğu yerdedir, yani $x = 10^{2.5} = 100\sqrt{10} \approx 316$ noktasında. Genel olarak:

::: proposition prop:lsc-cut ($\sqrt{10}$ kesimleri)
$x > 0$ sayısının büyüklük mertebesi ancak ve ancak şu koşul sağlanırsa $n$ olur:
$$ 10^{n - 1/2} \le x < 10^{n + 1/2}, \qquad \text{yani} \qquad \frac{10^n}{\sqrt{10}} \le x < 10^n \sqrt{10}. $$
:::

::: proof
Tanıma göre $x$'in mertebesi ancak ve ancak $n - \frac12 \le \log x < n + \frac12$ ise $n$ olur. $\log$ ve $t \mapsto 10^t$ fonksiyonlarının ikisi de artandır (@thm:logd-inverse), bu yüzden bu koşul ancak ve ancak $10^{n - 1/2} \le 10^{\log x} = x < 10^{n + 1/2}$ ise sağlanır. Son olarak $10^{1/2} = \sqrt{10} \approx 3.16$ olur.
:::

@fig:lsc-orders mertebesi 3 olan sayıları gösteriyor. Bu sayılar yaklaşık 316'dan yaklaşık 3162'ye kadar uzanır ve sıradan bir doğruda 1000 onların ortasında değildir. Logaritmik ölçekte ise ortasındadır.

::: figure fig:lsc-orders {fig=s18-lsc-orders width=1}
Büyüklük mertebesi 3 olan sayılar, $10^{2.5} \approx 316$ ile $10^{3.5} \approx 3162$ arasındaki gölgeli bantta yer alır. 450 ve 2500 sayıları 1000'e, 4000 ise 10 000'e yuvarlanır.
:::

::: pitfall pit:lsc-order-exponent
[[scientific-notation|Bilimsel gösterimde]] $4000 = 4 \cdot 10^3$ sayısının üssü 3'tür ama büyüklük mertebesi 4'tür, çünkü $4 > \sqrt{10}$. Bazı kitaplar bilimsel gösterimin üssünü büyüklük mertebesi olarak kullanır. İlk çarpan yaklaşık 3.16'dan küçükse iki alışkanlık aynı sonucu verir. Fark önemliyse hangisini kullandığınızı söyleyin.
:::

::: example ex:lsc-heartbeats (Kalp atışı tahmini)
Bir kalp dakikada yaklaşık 70 kez atar. 80 yıllık bir ömürde yaklaşık kaç kez atar?

Çarparız: $70 \cdot 60 \cdot 24 \cdot 365 \cdot 80 \approx 2.94 \cdot 10^9$. $\log(2.94 \cdot 10^9) \approx 9.47$ olduğundan büyüklük mertebesi 9'dur. 60 yıllık bir ömür $9.34$ logaritmasını ve aynı mertebeyi verir. Ama $9.47$, $9.5$'teki sınıra yakındır: 95 yıllık bir ömür $9.54$ verir ve büyüklük mertebesi 10 olur. Üç sayının hepsi 2 milyar ile 4 milyar arasındadır, bu yüzden bir sınırın yakınında sayının kendisi, mertebesinden daha çok şey söyler.
:::

## Logaritmik ölçeğin ortası

1 ve 100 işaretlerinin ortası logaritmik ölçekte neredir? Sıradan bir doğruda orta $\frac{1 + 100}{2} = 50.5$ olur. Logaritmik ölçekte 10'dur, çünkü 10 her iki uçtan bir 10 çarpanı uzaktadır.

::: proposition prop:lsc-middle (Orta nokta geometrik ortalamadır)
$a, b > 0$ olsun. Logaritmik ölçekte $a$ ve $b$ işaretlerinin tam ortasındaki nokta $\sqrt{ab}$ işaretidir.
:::

::: proof
Orta noktanın konumu $\frac{k \log a + k \log b}{2}$'dir. Logaritmanın özelliklerine (@thm:logl-product ve @thm:logl-power) göre
$$ \frac{\log a + \log b}{2} = \frac12 \log(ab) = \log (ab)^{1/2} = \log \sqrt{ab}. $$
Yani orta nokta $\sqrt{ab}$ işaretidir.
:::

$\sqrt{ab}$ sayısı $a$ ile $b$'nin geometrik ortalamasıdır. Her uçtan aynı çarpan kadar uzaktadır: $\frac{\sqrt{ab}}{a} = \frac{b}{\sqrt{ab}}$. Örneğin şiddeti metrekare başına $10^{-6}$ vat olan bir ses ile $10^{-2}$ vat olan bir sesin ortası, $10^{-4}$ şiddetidir.

## İki logaritmik eksen

Bir grafikte iki eksen de logaritmik ölçek kullanabilir. $c > 0$ ve $x > 0$ için $y = c x^k$ olsun. Logaritmanın özellikleri $\log y = \log c + k \log x$ verir. Bu yüzden yatay eksende $\log x$, düşey eksende $\log y$ olan bir grafikte $y = c x^k$ kuvveti, eğimi $k$ olan bir doğru olur. Örneğin bir küpün hacmi $y = x^3$ eğimi 3 olan bir doğru verir. Bilim insanları bir yasanın $k$ üssünü verilerden bulmak için bu tür grafikleri kullanır.

::: check chk:lsc-orders
1. 2500, 0.004 ve $8 \cdot 10^{-5}$ sayılarının büyüklük mertebesini bulun.
2. $k = 5$ cm olan bir logaritmik ölçekte 3 ile 300 işaretleri birbirinden ne kadar uzaktadır? 7 ile 70 işaretleri?
3. Logaritmik ölçekte 4 ile 400'ün ortası nedir? 2 ile 50'nin ortası?
4. 2500'ün bilimsel gösterimdeki üssü 3'tür. Büyüklük mertebesi de 3 müdür?
:::
