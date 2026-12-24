---
title: Serbest alt grupların ötesi
source: content/G17-geometric-group-theory/07-amenability/08-amen-beyond.md
source_hash: "9878eaef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rankı $2$ olan bir serbest alt grup, bir grubu amenabl olmayan bir grup yapar (@cor:amen-free-subgroup). Tek neden bu mudur? Day 1957'de bunun bilinmediğini belirtti [@day1957] ve bu soruya bugün von Neumann ve Day problemi denir. Bu kısmın sonuçları ispatsız olarak, kaynaklarıyla birlikte ifade edilmiştir.

## Doğrusal gruplar

Matris grupları için cevap evettir.

::: theorem thm:amen-tits (Tits alternatifi, ispatsız)
$K$ bir cisim, $G$ de $GL(n, K)$ grubunun bir alt grubu olsun. $G$'nin sonlu üreteçli olduğunu ya da $K$'nin karakteristiğinin $0$ olduğunu varsayalım. O zaman aşağıdakilerden tek bir tanesi geçerlidir:

1. $G$'nin sonlu indeksli, çözülebilir bir alt grubu vardır;
2. $G$, rankı $2$ olan bir serbest grup içerir.
:::

Tits bunu 1972'de ispatladı [@tits1972]. Druţu ve Kapovich, sonlu üreteçli gruplar için bir ispatı [@drutukapovich2018, Teorem 15.3] içinde verir ve karakteristik $0$ için bu koşulu Teorem 15.23'te kaldırır. @cor:amen-solvable ve @cor:amen-free-subgroup gereğince iki durum birbirini dışlar. Demek ki teoremdeki gibi bir grup ancak ve ancak durum 1 geçerli ise amenabldır. Bir koşul gereklidir. $K$, karakteristiği $p$ olan ve her elemanı sonlu bir alt cisimde bulunan sonsuz bir cisim olsun. O zaman $GL(2, K)$, @thm:amen-closure içindeki gibi sonlu grupların bir birleşimidir, dolayısıyla amenabldır. Ama sonlu indeksli, çözülebilir bir alt grubu yoktur, çünkü istenildiği kadar büyük sonlu $k$ cisimleri için $SL(2, k)$ gruplarını içerir.

## Serbest alt grubu olmayan gruplar

Bütün gruplar birlikte ele alındığında cevap hayırdır. İlk örnekler 1980 civarında geldi.

- Olshanskii, her öz alt grubu devirli olan sonsuz gruplar kurdu ve bunlardan bazılarının amenabl olmadığını gösterdi [@olshanskii1980]. Rankı $2$ olan bir serbest grubun devirli olmayan öz alt grupları vardır, dolayısıyla bu gruplar böyle bir serbest grup içermez.
- Adian, serbest Burnside grupları $B(m, n)$'yi ele aldı. Bunlar, $m$ üreteçli olan ve bütün $x$ için $x^n = 1$ koşulunu sağlayan grupların en büyükleridir. $m \geq 2$ ve tek $n \geq 665$ için amenabl değildirler [@adian1983]. Bütün elemanların mertebesi sonludur, dolayısıyla serbest alt grup yoktur.
- Monod, birkaç satırda betimlenebilen örnekler buldu [@monod2013].

::: theorem thm:amen-monod (Monod, ispatsız)
$H$, $\mathbb{R}$'nin, $p, q, r, s$ gerçek sayılar ve $ps - qr = 1$ olmak üzere sonlu sayıda $x \mapsto \frac{px + q}{rx + s}$ parçasından oluşan homeomorfizmalarının grubu olsun. O zaman $H$ amenabl değildir ve rankı $2$ olan bir serbest alt grubu yoktur.
:::

@prop:amen-local gereğince $H$'nin sonlu üreteçli bir alt grubu da amenabl değildir. @thm:amen-tits gereğince bu grupların hiçbiri, karakteristiği $0$ olan bir cisim üzerinde bir matris grubu değildir.

*Thompson grubu $F$.* Bu, $[0, 1]$ aralığının, sonlu sayıda doğrusal parçası olan, eğimleri $2$'nin kuvvetleri olan ve kırılma noktaları $m/2^k$ kesirlerinde bulunan artan homeomorfizmalarının grubudur. Sonlu üreteçlidir, elemanter amenabl değildir [@cannonfloydparry1996, Teorem 4.10] ve rankı $2$ olan bir serbest alt grubu yoktur [@brinsquier1985]. $F$'nin amenabl olup olmadığı kırk yıldan uzun bir süre çözülmemiş bir soruydu ve her iki yönde de başarısız olan iddialar vardı. OpenAI'ın Eylül 2026 tarihli bir ön baskısı $F$'nin amenabl olmadığını iddia ediyor [@openai2026thompson]. Kim ve Lodha [@kimlodha2026] ile Juschenko [@juschenko2026] argümanın daha kısa biçimlerini yazdı. Bu metinlerin hiçbiri hakem denetiminden geçmemiştir ve ispatları biz kontrol etmedik.

## Noktaları az hareket ettiren bir serbest grup

Bir alt gruptan daha azını istersek sorunun cevabı olumludur. $G$'nin bir $F_2$ alt grubu, $G$ kümesi üzerinde $x \mapsto xg^{-1}$ ile etki eder. Bu etki serbesttir ve her eleman bütün noktaları aynı sınırlı $|g|$ uzaklığı kadar hareket ettirir. Whyte, alt grup olmadığında da böyle etkilerin var olduğunu gösterdi [@whyte1999].

::: theorem thm:amen-whyte (Whyte, ispatsız)
$G$, kelime metriğiyle donatılmış sonsuz ve sonlu üreteçli bir grup olsun. $G$ ancak ve ancak şu koşul sağlanıyor ise amenabl değildir: serbest grup $F_2$'nin $G$ kümesi üzerinde öyle bir serbest etkisi vardır ki her $w \in F_2$ için $x \in G$ olmak üzere $d(x, wx)$ uzaklıkları sınırlıdır.
:::

Yönlerden biri teoremlerimizden çıkar. $F_2$'nin bu biçimde etki ettiğini varsayalım. Her yörüngede bir $x_0$ noktası seçelim. Böylece yörüngenin her noktası tek bir indirgenmiş $w$ kelimesi için $wx_0$ biçimindedir. $w'$, $w$'nin ilk harfi atılmış hâli olmak üzere $\varphi(wx_0) = w'x_0$ ve $\varphi(x_0) = x_0$ olsun. O zaman bir $s$ harfi için $w' = s^{-1}w$ olur, dolayısıyla $\varphi$ her noktayı sınırlı bir uzaklık kadar hareket ettirir. Her değeri en az üç kez alır. @thm:amen-two-to-one gereğince $G$ amenabl değildir. Diğer yön yine evlilik lemmasını kullanır. Druţu ve Kapovich teoremi çizgeler için [@drutukapovich2018, Teorem 18.10] içinde ifade eder. Özgün biçimi, sınırlı geometrili düzgün ayrık metrik uzaylar hakkındadır. Böyle bir uzay ancak ve ancak, bütün kopyalar için aynı bozulma sabitiyle, $F_2$'nin ağacının kopyalarına ayrılabiliyor ise amenabl değildir.

::: check chk:amen-beyond
1. Adian'ın gruplarından biri olan bir alt gruba sahip amenabl bir grup var mıdır?
2. $SL(2, \mathbb{Z})$ grubu amenabl değildir. $GL(n, \mathbb{R})$ içindeki bütün üst üçgensel matrislerin grubu için @thm:amen-tits teoreminin hangi durumu geçerlidir?
3. $G = \mathbb{Z}$ için, @thm:amen-whyte içindeki gibi bir etkinin var olmadığını doğrudan gösterin.
:::
