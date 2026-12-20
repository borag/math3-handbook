---
title: Ölçekli çizim
source: content/S9-ratio-and-rate/10-scale-drawings/03-drawing-to-scale.md
source_hash: "784988f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ölçekli bir çizim, harita gibi, nesneden daha küçük olabilir. Bir kitaptaki böcek çizimi gibi, nesneden daha büyük de olabilir. İki durumda da her uzunluk aynı sayıyla çarpılır. Bu sayının bir adı vardır.

## Ölçek çarpanı

::: definition def:scl-factor (Ölçek çarpanı) {lean="none: school name for the factor of a similarity; the propositions state the facts about lengths"}
Bir şekilden kopyasına geçişteki **ölçek çarpanı**, şeklin her uzunluğunu kopyadaki uzunluğa çeviren $k$ sayısıdır. $k$, 1'den büyükse kopya bir büyütmedir. $k$, 1'den küçükse kopya bir küçültmedir.
:::

$1 : n$ ölçeği, gerçek nesneden çizime $\tfrac{1}{n}$ ölçek çarpanıyla geçer. Mai'nin $1 : 50$ ölçekli planı, $\tfrac{1}{50} = 0.02$ ölçek çarpanlı bir küçültmedir. Bir karıncanın $5 : 1$ ölçekli çizimi, 5 ölçek çarpanlı bir büyütmedir. @fig:scl-factor, bir ızgara üzerinde bir şekli, bir büyütmeyi ve bir küçültmeyi gösteriyor.

::: figure fig:scl-factor {fig=s9-scl-factor width=1}
Bir L şekli (ortada), ölçek çarpanı 2 olan büyütmesi (solda) ve ölçek çarpanı $\tfrac{1}{2}$ olan küçültmesi (sağda). Kopyanın her uzunluğu, şeklin uzunluğunun ölçek çarpanıyla çarpımıdır. Açılar aynı kalır, bu yüzden kopyalar aynı biçimdedir.
:::

Kopyalar ilk şekille aynı biçimdedir. Köşeler dik kalır ve her uzunluk aynı çarpanla değişir. Bir uzunluğu iki katına çıkarılmış, bir diğeri değişmemiş bir kopya gerilmiş görünür ve ölçekli bir çizim olmaz.

::: proposition prop:scl-factor-back (Geri dönüş)
Bir kopya, bir şekilden $k$ ölçek çarpanıyla yapılmıştır ve $k$, 0'dan büyüktür. O zaman şekil, kopyanın $\tfrac{1}{k}$ ölçek çarpanlı bir kopyasıdır.
:::

::: proof
Şeklin her $\ell$ uzunluğu kopyada $k \times \ell$ olur. Böylece şeklin her uzunluğu, kopyanın bir uzunluğunun $\tfrac{1}{k}$ katıdır: $\tfrac{1}{k} \times (k \times \ell) = \ell$.
:::

## Çizim yapmak

Bir nesneyi ölçekli çizmek için gerçek uzunlukları ölçün, bir ölçek seçin, her uzunluğun çizimdeki karşılığını bulun ve çizin. @fig:scl-plan bir sınıfın planını gösteriyor.

::: figure fig:scl-plan {fig=s9-scl-plan width=1}
$1 : 100$ ölçekli, 9 m'ye 6 m'lik bir sınıf planı. Kapı 1 m genişliğinde, tahta 3 m uzunluğundadır. Metre cinsinden her gerçek uzunluk, aynı sayıda santimetre olur: 9 cm'ye 6 cm, 1 cm'lik bir kapı ve 3 cm'lik bir tahta.
:::

::: example ex:scl-classroom (Bir sınıfın planı)
Bir sınıf 9 m uzunluğunda ve 6 m genişliğindedir. $1 : 100$ ölçekli bir plan çizin.

Plandaki 1 cm, 100 cm yani 1 m eder. Böylece sınıf planda 9 cm'ye 6 cm olur. 1 m'lik kapı 1 cm, 3 m'lik tahta 3 cm olur. $1 : 100$ ölçeğinde, metre cinsinden bir uzunluk santimetre cinsinden aynı sayı olur.
:::

## Ölçek seçmek

İyi bir ölçek, çizimi kâğıdın izin verdiği kadar büyük yapar ve hesapları kolaylaştırır. $1 : 10$, $1 : 20$, $1 : 50$, $1 : 100$ ve $1 : 200$ ölçekleri yaygındır, çünkü bu sayılarla çarpmak ve bölmek kolaydır.

::: example ex:scl-fit (Bir sayfaya sığan bahçe)
Bir bahçe 12 m uzunluğunda ve 8 m genişliğindedir. Leo'nun plan için 20 cm'ye 15 cm'lik boşluğu olan bir sayfası var. $1 : 50$, $1 : 100$ ve $1 : 200$ ölçeklerinden hangileri sığar, hangisi en iyisidir?

$1 : 50$ ölçeğinde bahçe $1200 \div 50 = 24$ cm'ye $800 \div 50 = 16$ cm olur. Bu, 20 cm için fazla uzundur. $1 : 100$ ölçeğinde 12 cm'ye 8 cm olur. Bu sığar. $1 : 200$ ölçeğinde 6 cm'ye 4 cm olur. Bu da sığar ama küçüktür. En iyi ölçek $1 : 100$'dür. @fig:scl-fit üç boyutu gösteriyor.
:::

::: figure fig:scl-fit {fig=s9-scl-fit width=1}
12 m'ye 8 m'lik bir bahçe, 20 cm'ye 15 cm'lik bir boşlukta üç ölçekle. $1 : 50$ ölçeğinde 24 cm'ye 16 cm olur ve sığmaz. $1 : 100$ ölçeğinde 12 cm'ye 8 cm olur. $1 : 200$ ölçeğinde 6 cm'ye 4 cm olur.
:::

::: example ex:scl-model (Bir maket araba)
Bir maket araba $1 : 43$ ölçeğinde yapılmıştır. Maket 10 cm uzunluğundadır. Gerçek araba kaç metre uzunluğundadır? Gerçek araba 1.72 m genişliğindedir. Maket kaç santimetre genişliğindedir?

Gerçek araba $43 \times 10 = 430$ cm, yani 4.3 m uzunluğundadır. Maket $172 \div 43 = 4$ cm genişliğindedir.
:::

::: pitfall pit:scl-add-not-multiply (Çarpın, toplamayın)
Leo, 2 cm'ye 5 cm'lik bir dikdörtgeni büyütüyor. Her kenara 3 cm ekliyor ve 5 cm'ye 8 cm buluyor. Ama yeni dikdörtgen farklı bir biçimdedir: $2 : 5$, $5 : 8$ değildir. Büyütme her uzunluğu aynı sayıyla çarpar. Ölçek çarpanı 2.5 ise kopya 5 cm'ye 12.5 cm olur.
:::

::: check chk:scl-draw
1. Bir tarla 80 m'ye 50 m'dir. $1 : 1000$ ölçekli bir planda boyutlarını bulun.
2. 4 cm'ye 6 cm'lik bir dikdörtgen 1.5 ölçek çarpanıyla büyütülüyor. Yeni uzunlukları bulun. Kopyayı ilk dikdörtgene geri götüren ölçek çarpanı nedir?
3. 240 m uzunluğundaki bir köprü bir çizimde 15 cm içine sığmalıdır. $1 : 1000$, $1 : 2000$ ve $1 : 5000$ ölçeklerinden hangileri sığar? Hangisi en iyisidir?
:::
