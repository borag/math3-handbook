---
title: "r'nin görmediği şeyler"
source: content/S22-statistics/06-correlation/04-crr-limits.md
source_hash: "2e898559"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Korelasyon katsayısı, bir nokta bulutunun tamamı için tek bir sayıdır. Tek bir sayı her bulutu anlatamaz. Bu kısımda $r$'nin tek başına yanıltıcı olduğu dört tür veriye bakıyoruz: eğriler, $r$ değeri aynı olan farklı biçimli bulutlar, uzak noktalar ve grupların ortalamaları.

## Yalnızca doğrular

Korelasyon, bir doğruya yakınlığı ölçer. Bir eğriyi izleyen güçlü bir ilişkinin $r$ değeri küçük olabilir, hatta $r = 0$ olabilir.

::: example ex:crr-parabola (Bir parabol üzerindeki noktalar)
@fig:crr-parabola içindeki gibi, $x = -2, -1, 0, 1, 2$ için $(x, x^2)$ biçimindeki beş noktayı alın. Her $y$ değeri kendi $x$ değeriyle belirlenir. Ama $\bar{x} = 0$ ve $\bar{y} = \frac{4 + 1 + 0 + 1 + 4}{5} = 2$ olur ve sapmaların çarpımlarının toplamı şudur:
$$ \sum_{i=1}^{5} (x_i - 0)(y_i - 2) = (-2)(2) + (-1)(-1) + 0 \cdot (-2) + 1 \cdot (-1) + 2 \cdot 2 = 0 . $$
@prop:crr-formula gereğince $r = 0$ olur. Soldaki noktalar düşer, sağdaki noktalar yükselir. Çarpımları birbirini götürür.
:::

::: figure fig:crr-parabola {fig=s22-crr-parabola width=0.45}
$y = x^2$ parabolü üzerindeki beş nokta. $y$ değeri $x$ ile belirlenir ama $r = 0$ olur.
:::

Demek ki $r = 0$, “doğrusal ilişki yok” demektir. “İlişki yok” demek değildir. $r$'yi hesaplamadan önce grafiğe bakar ve bulutun bir doğruyu izlediğini kontrol ederiz.

## Aynı r, farklı bulutlar

1973'te istatistikçi Frank Anscombe, grafiğin neden önce gelmesi gerektiğini göstermek için dört küçük veri kümesi hazırladı [@anscombe1973]. Her kümede 11 çift var. Dördünde de üç basamağa kadar $\bar{x} = 9$, $\bar{y} = 7.50$, $\sigma_x = 3.16$, $\sigma_y = 1.94$ ve $r = 0.816$ olur. Bölüm 7'deki $y = 3 + 0.5x$ eğilim doğrusu bile aynıdır. @fig:crr-anscombe dört grafiği gösteriyor.

::: figure fig:crr-anscombe {fig=s22-crr-anscombe width=1}
Anscombe'un dört veri kümesi [@anscombe1973]. Her birinde $r = 0.816$ ve aynı $y = 3 + 0.5x$ doğrusu var. Yalnızca I. küme bir doğru çevresindeki bulut gibi görünür.
:::

I. küme bir doğru çevresinde toplanan bir buluttur ve $r$ onu iyi anlatır. II. küme düzgün bir eğri üzerindedir; doğrusal biçim ona uymaz. III. kümede on nokta bir doğru üzerindedir ve korelasyonları 1'e yakındır; bir nokta ise bu doğrunun çok üstündedir. IV. kümede on noktanın $x$ değeri aynıdır, bu yüzden $x$ ile $y$ arasındaki bağ hakkında hiçbir şey söylemezler. $r = 0.816$ değeri tek bir uzak noktadan gelir. Dört $r$ değeri birbiriyle uyuşur ama verinin ne söylediğini yalnızca grafikler gösterir.

## Tek bir uzak nokta

S13'te [[outlier|aykırı değer]], bir listedeki diğer değerlerden uzak duran bir değerdi. Bir saçılım grafiğinde, iki değerinin her biri sıradan olduğu hâlde bir nokta buluttan uzak olabilir.

::: example ex:crr-hot-day (Satışların az olduğu bir gün)
İçecek verisine 13. bir gün ekleyin: sıcaklığın 34 derece olduğu ve dükkânın yalnızca 60 içecek sattığı bir gün. Belki yol kapalıydı. 34 derecelik sıcaklık diğer günlerin aralığı içindedir. 60 sayısı ise aralığın epey altındadır. Ama nokta bulutun çok altında kalır. Korelasyon, @fig:crr-outlier içindeki gibi 0.966'dan 0.469'a düşer.
:::

::: figure fig:crr-outlier {fig=s22-crr-outlier width=1}
(a) @fig:crr-opening içindeki 12 gün. (b) Aynı günler ve 34 derecelik, 60 içecekli 13. gün. Tek bir nokta $r$ değerini 0.97'den 0.47'ye düşürür.
:::

::: definition def:crr-influential (Etkili nokta)
Bir saçılım grafiğindeki bir nokta, çıkarılması korelasyonu ya da eğilim doğrusunu çok değiştiriyorsa **etkili nokta**dır.
:::

Uzak noktalar $r$ değerini yükseltebilir de. 13. gün 45 derece ve 260 içecekli bir gün olsaydı çok sağda dururdu ama diğer günlerin doğrusu üzerinde olurdu. O zaman $r$ değeri 0.966'dan 0.986'ya çıkar. @fig:crr-anscombe içindeki IV. kümede tek bir uzak nokta bütün korelasyonu oluşturur.

$\bar{x}$'ten uzak ve $\bar{y}$'den uzak bir nokta büyük bir z puanı çarpımı verir, bu yüzden $r$ üzerinde büyük etkisi olur. Etkili bir noktayla ne yapılacağı nedenine bağlıdır. Yanlış bir giriş düzeltilir. Doğru ama alışılmadık bir gün veride kalır ve $r$ değerini o günle birlikte ve o gün olmadan bildiririz.

::: pitfall pit:crr-remove (r'yi iyileştirmek için nokta çıkarmak)
Güçlü bir korelasyonu bozan noktaları çıkarmak cazip gelir. Bu dürüst değildir. Bir nokta çıkarılırsa raporda bunu belirtmek ve nedenini vermek gerekir. Bir ya da iki noktaya bağlı olan bir korelasyon zayıf bir kanıttır.
:::

## Grupların ortalamaları

Veriler çoğu zaman ortalama olarak gelir: her okul, her kasaba ya da her ülke için bir ortalama. Bu tür ortalamaların korelasyonu, gruplardaki kişilerin korelasyonundan çok farklı olabilir.

::: definition def:crr-ecological (Ekolojik korelasyon)
**Ekolojik korelasyon**, her kişi için bir çift yerine her okul ya da her bölge için bir çift ortalama gibi grup ortalamalarının korelasyon katsayısıdır.
:::

::: example ex:crr-schools (Okuma ve kelime hazinesi)
Hayalî bir ankette 4 okulun her birinden 8 öğrenci, haftada kaç saat okuduklarını ve bir kelime testindeki puanlarını bildiriyor. @fig:crr-ecological (a) 32 öğrenciyi gösteriyor ve $r = 0.59$ olur. Dört okul ortalaması, bir ondalık basamağa kadar, $(2.6, 43.8)$, $(5.4, 57.0)$, $(7.8, 60.0)$ ve $(9.1, 63.0)$'dur. Bunların $r$ değeri, (b) panelindeki gibi, $0.96$'dır.
:::

::: figure fig:crr-ecological {fig=s22-crr-ecological width=1}
Okuma saatleri ve kelime puanları (örnek veri). (a) Dört okuldan 32 öğrenci, $r = 0.59$. (b) Dört okul ortalaması, $r = 0.96$. Her okulun kendi işareti var.
:::

Ortalamalar her okulun içindeki yayılımı gizler. Her ortalama kendi grubunun ortasına yakındır, bu yüzden dört nokta bir doğruya 32 öğrenciden daha yakın durur. Ekolojik korelasyon çoğu zaman kişiler için hesaplanan korelasyondan daha güçlüdür. Hatta işareti bile ters olabilir.

::: example ex:crr-robinson (Yurt dışında doğmuş ve okuma yazma bilmeyen)
1950'de sosyolog William Robinson, Amerika Birleşik Devletleri'nin 1930 nüfus sayımını kullandı [@robinson1950]. Her kişi için yurt dışında doğup doğmadığını ve okuma yazma bilip bilmediğini biliyordu. Kişiler için “yurt dışında doğmuş” ile “okuma yazma bilmeyen” arasındaki korelasyon 0.118 idi: yurt dışında doğanlar biraz daha sık okuma yazma bilmiyordu. 48 eyalet için yurt dışında doğanların yüzdesi ile okuma yazma bilmeyenlerin yüzdesi arasındaki korelasyon $-0.526$ idi. Yurt dışında doğan çok sayıda insanın yaşadığı eyaletlerde okuma yazma bilmeyen daha az insan vardı.
:::

İşaret değişir, çünkü yurt dışında doğanlar iyi okulları olan eyaletlerde yaşama eğilimindeydi. Orada doğanların çok azı okuma yazma bilmiyordu. Eyalet ortalamaları eyaletler hakkında bir şey söyler, kişiler hakkında değil. Grupların korelasyonunu kişilerin korelasyonu gibi okuma hatasına ekolojik yanılgı denir.

::: remark rem:crr-ecological-use
Ekolojik korelasyonlar kendi başlarına yanlış değildir. Bir şehir planlamacısı kişileri değil, ilçeleri önemseyebilir. Hata yalnızca gruplardan kişilere sıçramaktadır.
:::

::: check chk:crr-limits
Her veri kümesi için $r$'nin iyi bir özet olup olmadığını ve nedenini söyleyin. (a) 2 ile 60 yaş arasındaki 200 kişinin yaşları ve boyları. (b) 30 yaz gününde sıcaklık ve içecek sayısı; bir günde dükkân kapalıydı ve hiçbir şey satmadı. (c) 20 ülkede ortalama gelir ve ortalama okul yılı; bir yıl daha okulun bir kişinin gelirine ne kadar eklediğini söylemek için kullanılıyor.
:::
