---
title: Çözümler
source: content/S13-data-and-chance/08-experiments/solutions.md
source_hash: "288ab242"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:frq-relative
1. Tura: $\tfrac{28}{50} = 0.56$. Yazı: $\tfrac{22}{50} = 0.44$ ya da $1 - 0.56$.
2. $\tfrac{34}{80} = 0.425$, yani $\%42.5$.
3. 1 ve 2 yüzleri $8 + 11 = 19$ kez geldi, bu yüzden göreli sıklık $\tfrac{19}{60} \approx 0.32$'dir.
4. $0.4 + 0.35 + 0.3 = 1.05$. @prop:frq-rf gereğince bütün çıktıların göreli sıklıkları toplamı 1'dir, bu yüzden bunlardan biri yanlıştır.
:::

::: answer chk:frq-settle
1. Mai: 0.48, $\tfrac{1}{2}$'den 0.02 uzaktadır. Leo'nun 0.42'si ondan 0.08 uzaktadır. Mai'nin denemeleri daha yakındı.
2. A olursa: $\tfrac{10}{25} = 0.4$, değişim $0.4 - 0.375 = 0.025$. Olmazsa: $\tfrac{9}{25} = 0.36$, değişim 0.015. İkisi de en çok $\tfrac{1}{25} = 0.04$'tür.
3. Hayır. @prop:frq-jump gereğince 1001. deneme göreli sıklığı en çok $\tfrac{1}{1001}$ değiştirir, bu da 0.001'den azdır.
4. Hayır. Zar hilesizse her atışta 6 gelme olasılığı $\tfrac{1}{6}$'dir. Zar önceki atışları hatırlamaz.
:::

::: answer chk:frq-estimate
1. $\tfrac{132}{200} = 0.66$.
2. Yaklaşık $0.66 \times 50 = 33$ kez.
3. Hayır. @prop:frq-pool gereğince birleştirilmiş göreli sıklık 0.3 ile 0.42 arasındadır.
4. Eğri bir madenî parayla tura gelmesi. Diğer ikisinin sayabileceğimiz eş olasılıklı çıktıları vardır: $\tfrac{1}{6}$ ve $\tfrac{3}{8}$.
:::

::: answer chk:frq-simulation
1. Herhangi dört rakam, örneğin 0, 1, 2 ve 3.
2. Bir zar atın ve 1 ile 2 yüzlerini kırmızı sayın. Altı yüzden ikisi $\tfrac{2}{6} = \tfrac{1}{3}$ verir.
3. 100 ikiliden 35'ini kullanın, örneğin 00'dan 34'e kadar olan ikilileri.
4. Hiçbir blokta 7 ile 9 arasında üç rakam yoktur, bu yüzden deneysel olasılık $\tfrac{0}{20} = 0$'dır. Olay imkânsız değildir: Bölüm 9 olasılığını $0.3 \times 0.3 \times 0.3 = 0.027$ bulur. Yirmi deneme onu görmek için çok azdır.
:::

::: solution exr:frq-spin
Kırmızı $\tfrac{18}{50} = 0.36$, mavi $\tfrac{20}{50} = 0.4$ ve beyaz $\tfrac{12}{50} = 0.24$. Kontrol edin: $0.36 + 0.4 + 0.24 = 1$.
:::

::: solution exr:frq-coin30
Tura: $\tfrac{17}{30} \approx 0.57$. Yazı: $\tfrac{13}{30} \approx 0.43$.
:::

::: solution exr:frq-die-rf
1 gelmesi: $\tfrac{8}{60} \approx 0.13$. Çift sayı: $\tfrac{11 + 12 + 13}{60} = \tfrac{36}{60} = 0.6$. 6 gelmemesi: $1 - \tfrac{13}{60} = \tfrac{47}{60} \approx 0.78$.
:::

::: solution exr:frq-read
1. Farklar 10 atıştan sonra $0.7 - 0.3 = 0.4$, sonra 0.2, 0.06, 0.13 ve 0.02'dir. En uzak oldukları an 10. atıştan sonraydı.
2. Mai'nin 0.54'ü $\tfrac{1}{2}$'den 0.04 uzaktadır. Leo'nun 0.41'i ondan 0.09 uzaktadır. Leo'nun denemeleri daha uzaktaydı.
3. $200 - 98 = 102$ yazı.
:::

::: solution exr:frq-predict
50 atışta yaklaşık $0.62 \times 50 = 31$ kez, 1000 atışta yaklaşık $0.62 \times 1000 = 620$ kez.
:::

::: solution exr:frq-digits
0.3 için herhangi üç rakam, örneğin 0, 1 ve 2. 0.5 için herhangi beş rakam, örneğin çift rakamlar. 0.25 için 100 ikiliden herhangi 25'i, örneğin 00'dan 24'e kadar olanlar (@prop:frq-digits).
:::

::: solution exr:frq-true
1. Yanlış. @prop:frq-rf gereğince bir göreli sıklık 0 ile 1 arasındadır.
2. Yanlış. Mai ilk 10 atışında 7 tura attı, göreli sıklık 0.7'dir.
3. Doğru. Göreli sıklıklar, @fig:frq-pins içindeki gibi, bir deneme dizisinden ötekine değişir.
:::

::: solution exr:frq-jump
1. Turayla: $\tfrac{5}{10} = 0.5$. Yazıyla: $\tfrac{4}{10} = 0.4$.
2. $\tfrac{5}{10} - \tfrac{4}{9} = \tfrac{45 - 40}{90} = \tfrac{1}{18} \approx 0.056$ ve $\tfrac{4}{10} - \tfrac{4}{9} = \tfrac{36 - 40}{90} = -\tfrac{2}{45} \approx -0.044$. @prop:frq-jump ile gösterilen önermenin dediği gibi, iki değişimin de mutlak değeri en çok $\tfrac{1}{10}$'dir.
:::

::: solution exr:frq-kerrich
1000 atışta $44 + 450 = 494$ tura vardır, bu yüzden göreli sıklık $\tfrac{494}{1000} = 0.494$'tür. Sonraki atışlar eksik turaları kapatmadı: Kerrich hâlâ yarının 6 tura altındadır. Ama 1000 atış içindeki 6 eksik tura, 100 atış içindeki 6'dan daha küçük bir pay oluşturur.
:::

::: solution exr:frq-owed
İkisi de değil. Zar hilesizse, önceki atışlar ne olursa olsun, her atışta 6 gelme olasılığı $\tfrac{1}{6}$'dir. Zarın hafızası yoktur, bu yüzden 6'nın sırası gelmiş değildir, şanssız da değildir.
:::

::: solution exr:frq-pool
1. A grubu: $\tfrac{12}{20} = 0.6$. B grubu: $\tfrac{33}{50} = 0.66$. Birlikte: $\tfrac{12 + 33}{20 + 50} = \tfrac{45}{70} \approx 0.643$.
2. Aritmetik ortalama $\tfrac{0.6 + 0.66}{2} = 0.63$'tür. İki grubu eşit sayar, ama B grubu 50, A grubu yalnızca 20 deneme yaptı. Birleştirilmiş sonuç her atışı bir kez sayar, bu yüzden B grubunun sonucuna daha yakındır.
:::

::: solution exr:frq-cap
Üstü yukarı: $\tfrac{52}{80} = 0.65$. Üstü aşağı: $1 - 0.65 = 0.35$. 300 atışta üstü aşağı yaklaşık $0.35 \times 300 = 105$ kez.
:::

::: solution exr:frq-fair
1. $\tfrac{1}{6} \times 600 = 100$.
2. $\tfrac{160}{600} \approx 0.27$. 600 atışta göreli sıklığın $\tfrac{1}{6} \approx 0.17$'ye yakın olması gerekir ve 160, 100'ün çok üstündedir. Zarın hileli olduğundan şüphelenmek için iyi bir neden var.
3. O kadar değil. Göreli sıklık aynıdır, ama 60 atış azdır ve göreli sıklıkları daha çok değişir. @fig:frq-die60 içindeki Leo'nun hilesiz zarı 60 atışta 13 kez 6 verdi.
:::

::: solution exr:frq-girls
İki kız, iki çift rakam demektir. Bu 64, 46 ve 80 için olur, bu yüzden deneysel olasılık $\tfrac{3}{10} = 0.3$'tür. On deneme iyi bir tahmin için azdır. Eş olasılıklı dört aile olan kız kız, kız erkek, erkek kız ve erkek erkek, $\tfrac{1}{4}$ olasılığını verir.
:::

::: solution exr:frq-bus
Her gün için bir rastgele rakam: 0 ve 1 rakamları geç kalma, 2'den 9'a kadar olanlar zamanında gelme demektir, böylece geç kalma olasılığı 0.2 olur. Bir deneme, bir hafta için beş rakamlık bir bloktur. 0 ve 1 rakamlarından en az ikisini içeren blokları sayın. Birçok deneme yapın, örneğin 100, ve sayıyı deneme sayısına bölün.
:::

::: solution exr:frq-rain
Tek bir gün raporun yanlış olduğunu göstermez. Rapor, bu havadaki birçok günün yaklaşık $\%70$'inde yağmur yağdığını söyler. Yani bu tür günlerin yaklaşık $\%30$'unda yağmur yağmaz ve yarın onlardan biriydi. Raporları kontrol etmek için “$\%70$” denen birçok günü toplayın ve yağmurun göreli sıklığını bulun.
:::

::: solution exr:frq-which
1. Sayma: 36 ikiliden 4'ü 9 verir, yani $\tfrac{4}{36} = \tfrac{1}{9}$.
2. Veri: Mai'nin atışları eş olasılıklı çıktılar değildir.
3. Deney: bir kaşığın iki düşme biçimi arasında simetri yoktur.
4. Sayma: BEKLENEN 8 harflidir ve 3 tane E içerir, yani $\tfrac{3}{8}$.
:::

::: hint exr:frq-odd
$\tfrac{f}{n} = \tfrac{1}{2}$ olsun ve iki tarafı $2 \times n$ ile çarpın.
:::

::: solution exr:frq-odd
$n$ atışta $f$ tura olsun ve $\tfrac{f}{n} = \tfrac{1}{2}$ olsun. $2 \times n$ ile çarpın: $2 \times f = n$. Yani $n$ çifttir. $n$ tek sayı ise bu imkânsızdır, bu yüzden göreli sıklık $\tfrac{1}{2}$ olamaz. Çift bir $n = 2 \times k$ için atışlar $k$ tura ve $k$ yazı verebilir, o zaman göreli sıklık $\tfrac{k}{2 \times k} = \tfrac{1}{2}$'dir.
:::

::: hint exr:frq-gap
$h$ tura sayısı, $t$ yazı sayısı olsun. O zaman $h + t = n$ ve $h - t = d$. İki denklemi toplayın.
:::

::: solution exr:frq-gap
1. $h + t = n$ ve $h - t = d$ için toplamak $2 \times h = n + d$ verir, yani $h = \tfrac{n + d}{2}$. Göreli sıklık $\tfrac{h}{n} = \tfrac{n + d}{2 \times n} = \tfrac{1}{2} + \tfrac{d}{2 \times n}$'dir.
2. Kerrich'in $10\,000 - 5067 = 4933$ yazısı vardı, bu yüzden $d = 5067 - 4933 = 134$. Göreli sıklık $\tfrac{1}{2} + \tfrac{134}{20\,000} = 0.5 + 0.0067 = 0.5067$'dir.
3. Göreli sıklık $\tfrac{1}{2}$'den $\tfrac{d}{2 \times n}$ kadar farklıdır. $n$, $d$'den hızlı büyüdüğünde bu kesir küçülür. Kerrich'in ilk 100 atışından sonra $d = 44 - 56 = -12$ ve $\tfrac{d}{2 \times n} = -0.06$'dır. 10 000 atıştan sonra $d = 134$'ün mutlak değeri daha büyüktür, ama $\tfrac{d}{2 \times n} = 0.0067$ çok daha küçüktür.
:::

::: hint exr:frq-mean-pool
Birleştirilmiş göreli sıklığı $\tfrac{r_1 \times n_1 + r_2 \times n_2}{n_1 + n_2}$ diye yazın ve aritmetik ortalamayı çıkarın.
:::

::: solution exr:frq-mean-pool
Gruplarda olayın gerçekleştiği $r_1 \times n_1$ ve $r_2 \times n_2$ deneme vardır, bu yüzden birleştirilmiş göreli sıklık $\tfrac{r_1 \times n_1 + r_2 \times n_2}{n_1 + n_2}$'dir. Aritmetik ortalamadan farkı
$$\frac{r_1 \times n_1 + r_2 \times n_2}{n_1 + n_2} - \frac{r_1 + r_2}{2} = \frac{2 \times r_1 \times n_1 + 2 \times r_2 \times n_2 - (r_1 + r_2) \times (n_1 + n_2)}{2 \times (n_1 + n_2)}.$$
Payı açın: $r_1 \times n_1 + r_2 \times n_2 - r_1 \times n_2 - r_2 \times n_1 = (r_1 - r_2) \times (n_1 - n_2)$. Bir çarpım ancak ve ancak çarpanlarından biri 0 ise 0 olur. Yani birleştirilmiş göreli sıklık, ancak ve ancak $r_1 = r_2$ ya da $n_1 = n_2$ ise aritmetik ortalamaya eşit olur.
:::
