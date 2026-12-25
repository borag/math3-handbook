---
title: Üç denklem türü
source: content/S11-expressions-and-equations/12-how-many-solutions/01-three-kinds.md
source_hash: "1367a441"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Kartlardaki üç denklemi alın: $2x + 3 = 5$, $2x + 3 = 2x + 5$ ve $2(x + 3) = 2x + 6$. @fig:how-tables içindeki gibi her taraf için bir [[table-of-values|değer tablosu]] yapın. İki satırın aynı değeri verdiği bir sütun bir çözüm verir.

::: figure fig:how-tables {fig=s11-how-tables width=0.8}
Her denklemin iki tarafı için $x = -1$ ile $3$ arasında değer tabloları. Çerçeveli sütunlar, iki tarafın aynı değeri verdiği sütunlardır. (a) Değerler yalnızca bir sütunda aynıdır. (b) Hiçbir sütunda aynı değildir. (c) Her sütunda aynıdır.
:::

\(a) tablosunda iki satır yalnızca $x = 1$ için aynı değeri verir. (b) tablosunda alt satır her zaman üst satırdan $2$ fazladır. (c) tablosunda iki satır aynı satırdır. Bir tablo yalnızca birkaç sayıyı dener, bu yüzden cevabı sezdirir ama ispatlamaz. Bu kısımda her durumu her sayı için ispatlıyoruz.

## Tek çözüm ve çözüm olmaması

$2x + 3 = 5$ denklemi, alışılmış türdeki [[linear-equation|birinci dereceden denklem]]lerden biridir. İki taraftan da $3$ çıkarın ve iki tarafı da $2$'ye bölün:

$$
\begin{aligned} 2x + 3 &= 5 && \text{denklem} \\ 2x &= 2 && \text{Adım 1: iki taraftan da } 3 \text{ çıkarın} \\ x &= 1 && \text{Adım 2: iki tarafı da } 2 \text{'ye bölün} \end{aligned}
$$

Her adım [[solution-set|çözüm kümesi]]ni korur, bu yüzden çözüm kümesi $\{1\}$'dir.

Şimdi aynı işlemleri $2x + 3 = 2x + 5$ üzerinde deneyin. İki taraftan da $2x$ çıkarın. Bilinmeyen kaybolur ve geriye $3 = 5$ denklemi kalır. Bu cümle yanlıştır ve içinde harf yoktur, bu yüzden her sayı için yanlıştır. Bu işlem çözüm kümesini koruduğu için ilk denklem de her sayı için yanlıştır.

::: example ex:how-never (Çözüm olmaması, adım adım)
$3(x + 1) = 3x + 1$ denkleminin çözümü olmadığını gösterin.

$$
\begin{aligned} 3(x + 1) &= 3x + 1 && \text{denklem} \\ 3x + 3 &= 3x + 1 && \text{Adım 1: sol tarafı açın} \\ 3 &= 1 && \text{Adım 2: iki taraftan da } 3x \text{ çıkarın} \end{aligned}
$$

Adım 3: Sonucu okuyun. $3 = 1$ cümlesi her sayı için yanlıştır. Zincirdeki denklemler [[equivalent-equations|denk denklemler]]dir, bu yüzden ilk denklemin çözüm kümesi $\{\ \}$'dir.
:::

Bir grafik de aynı şeyi gösterir. Bölüm 7'deki gibi her tarafın grafiğini çizin. Bir çözüm, iki grafiğin kesiştiği bir noktanın $x$ değeridir. @fig:how-lines, kartlardaki üç denklem için grafikleri gösterir.

::: figure fig:how-lines {fig=s11-how-lines width=0.95}
İki tarafın grafikleri. (a) $y = 2x + 3$ ve $y = 5$ doğruları tek bir noktada, $(1, 5)$ noktasında kesişir. (b) $y = 2x + 3$ ve $y = 2x + 5$ doğrularının eğimleri aynıdır, bu yüzden hiç kesişmezler. (c) İki taraf aynı doğruyu verir.
:::

Bilinmeyenin katsayısı iki tarafta da aynı olduğunda, iki doğrunun eğimi aynı olur. O zaman ya hiç kesişmezler ya da aynı doğrudurlar.

## Her sayı

Şimdi $2(x + 3) = 2x + 6$ denklemini alın. Sol tarafı açtığınızda $2x + 6 = 2x + 6$ elde edersiniz. İki taraf aynı ifadedir. Böylece her $x$ sayısı için iki taraf aynı değere sahiptir ve her sayı denklemi sağlar. @fig:how-area, nedenini bir alan olarak gösterir: kenarları $2$ ve $x + 3$ olan bir dikdörtgen, $2x$ ve $6$ parçalarına ayrılır.

::: figure fig:how-area {fig=s11-how-area width=0.45}
Yüksekliği $2$, genişliği $x + 3$ olan bir dikdörtgen. Alanı $2(x + 3)$'tür ve aynı zamanda iki parçanın toplamı olan $2x + 6$'dır. Bu, her $x$ genişliği için geçerlidir.
:::

::: definition def:how-identity (Özdeşlik)
Bir denklem, her sayı onun bir çözümüyse **özdeşlik**tir. Bir denklem, iki tarafı [[equivalent-expressions|denk ifadeler]] olduğunda ve yalnızca bu durumda özdeşliktir.
:::

::: lean def:how-identity
:::

Böylece $2(x + 3) = 2x + 6$ bir özdeşliktir ve Bölüm 5'teki $x + x = 2x$ de bir özdeşliktir. Bir özdeşliğin çözüm kümesi bütün sayıların kümesidir. Bir denklemin özdeşlik olduğunu ispatlamak için bir tarafı, Bölüm 3'teki özelliklerle adım adım diğer tarafa dönüştürün. Her adım denk bir ifade verir.

::: example ex:how-identity-proof (Adım adım bir özdeşlik)
$3(x - 2) + x = 4x - 6$ denkleminin bir özdeşlik olduğunu gösterin.

$$
\begin{aligned} 3(x - 2) + x &= 3x - 6 + x && \text{Adım 1: parantezleri açın} \\ &= 4x - 6 && \text{Adım 2: benzer terimleri toplayın} \end{aligned}
$$

Adım 3: Karşılaştırın. Sol taraf, sağ taraf olan $4x - 6$ ifadesine denktir. Böylece her sayı denklemi sağlar. Emin olmak için bir sayıyla deneyin: $x = 5$ için sol taraf $3 \cdot 3 + 5 = 14$, sağ taraf $20 - 6 = 14$ olur.
:::

Bütün terimleri bir tarafa geçirirseniz bir özdeşlik $0 = 0$ hâlini alır. Örneğin, $2x + 6 = 2x + 6$ denkleminin iki tarafından da $2x + 6$ çıkarın. $0 = 0$ cümlesi her sayı için doğrudur, bu yüzden çözüm kümesi bütün sayıların kümesidir.

::: example ex:how-not-identity (Özdeşlik değil: iki sayı için doğru, her sayı için değil)
$x^2 = 3x - 2$ bir özdeşlik midir? $x = 1$ ile deneyin: $1 = 1$. $x = 2$ ile deneyin: $4 = 4$. İki deneme de aynı değeri verir ama $x = 0$ ile deneyin: sol taraf $0$, sağ taraf $-2$ olur. Tarafların farklı olduğu tek bir sayı bir karşı örnektir. Böylece denklem bir özdeşlik değildir. Çözüm kümesi $\{1, 2\}$'dir ve bu, birinci dereceden bir denklem değildir.
:::

## Üç tür yan yana

Birinci dereceden bir denklem için üç tür şunlardır:

- tek çözüm: işlemler $x = 1$ gibi bir denklemle biter;
- çözüm yok: işlemler $3 = 5$ gibi yanlış bir cümleyle biter ve çözüm kümesi $\{\ \}$'dir;
- her sayı çözüm: işlemler $0 = 0$ gibi doğru bir cümleyle biter ve denklem bir özdeşliktir.

::: pitfall pit:how-zero-equals-zero (0 = 0, x = 0 demek değildir)
İşlemler $0 = 0$ ile bitince bazı öğrenciler “$x = 0$” yazar. Ama $0 = 0$ cümlesi $x$ hakkında hiçbir şey söylemez. Her sayı için doğrudur. “Her sayı bir çözümdür” yazın. $2(x + 3) = 2x + 6$ için $x = 4$ sayısı da bir çözümdür: $14 = 14$.
:::

::: pitfall pit:how-false-sentence (Sondaki yanlış cümle bir cevaptır)
Her adım doğruysa, işlemler $3 = 5$ ile bittiğinde bir hata yapmış olmazsınız. Sonuç, denklemin çözümü olmadığını söyler. Adımlarınızı bir kez kontrol edin, sonra $\{\ \}$ çözüm kümesini yazın. $x = 0$ yazmayın: $0$ sayısı $2x + 3 = 2x + 5$ denkleminin çözümü değildir, çünkü $3 \ne 5$.
:::

::: pitfall pit:how-table-not-proof (Aynı değerleri veren bir tablo ispat değildir)
$x^2 = 3x - 2$ denklemi $x = 1$ ve $x = 2$ için aynı değeri verir ama bir özdeşlik değildir. Bir tablo, bir denklemin özdeşlik olmadığını gösterebilir: değerlerin farklı olduğu tek bir sütun yeterlidir. Özdeşlik olduğunu göstermek için, denk ifadelerden oluşan bir zincir gibi, her sayı için geçerli bir gerekçeye ihtiyacınız vardır.
:::

::: check chk:how-three-kinds
1. Her denklemin hangi türden olduğunu söyleyin: $4x - 1 = 7$, $4x - 1 = 4x + 7$, $4(x - 1) = 4x - 4$.
2. $5(x + 2) - 3x = 2x + 10$ denkleminin bir özdeşlik olduğunu ispatlayın.
3. Bir öğrenci bir denklemi çözer ve $0 = 0$ bulur, sonra $x = 0$ yazar. Yanlış olan nedir?
4. $6x + 2 = 6x + 9$ denklemindeki bir sayıyı, denklem bir özdeşlik olacak şekilde değiştirin.
:::
