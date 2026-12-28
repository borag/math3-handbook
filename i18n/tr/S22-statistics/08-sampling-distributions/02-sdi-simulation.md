---
title: "Örneklemler değişir"
source: content/S22-statistics/08-sampling-distributions/02-sdi-simulation.md
source_hash: "e58ce04c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Örneklem oranı bir örneklemden ötekine ne kadar değişir? Bunu deneyle öğrenebiliriz. Aynı okula tekrar tekrar soru soramayız ama madenî paralar, zarlar ya da bir bilgisayarla bu işi şansa yaptırabiliriz. Bu kısımda birçok örneklemin simülasyonunu yapacak ve sonuçlarının hepsine birlikte bakacağız.

## Madenî paralarla bir deney

Hilesiz bir madenî para $\frac12$ olasılıkla tura gösterir. Yani bir madenî para atışı, üyelerinin yarısı “tura” özelliğine sahip bir evrenden rastgele bir çekilişe denktir. Bir madenî parayı 10 kez atın ve tura oranını not edin. Bu, $n = 10$ ve $p = 0.5$ olan tek bir örneklem için $\hat{p}$ değeridir.

::: example ex:sdi-coins (Bir sınıf madenî para atıyor)
30 öğrencinin her biri bir madenî parayı 10 kez atar ve $\hat{p}$ değerini bildirir. Sonuçlar 0.4, 0.5, 0.7 ve 0.5 gibi sayılardır. Çok az öğrenci tam olarak 0.5 bulur. Binom dağılımına göre 10 atışta 5 tura gelme olasılığı $\binom{10}{5} \cdot \frac{1}{2^{10}} = \frac{252}{1024} \approx 0.246$ olur. Bu yüzden 30 kişilik bir sınıfta $\hat{p} = 0.5$ bulan yaklaşık 7 öğrenci bekleriz. 3 ile 7 arasında tura gelme olasılığı $\frac{120 + 210 + 252 + 210 + 120}{1024} = \frac{912}{1024} \approx 0.891$ olur, bu yüzden sonuçların çoğu 0.3 ile 0.7 arasında kalır.
:::

Bir zarda $\frac16$ olasılıklı çekiliş “altı gelmesi” olayıdır, $\frac12$ olasılıklı çekiliş ise “çift sayı gelmesi” olayıdır. İki zar $\frac{k}{36}$ biçiminde olasılıklar verir.

## Bir hesap tablosuyla simülasyon

Başka $p$ değerleri ve büyük örneklemler için hesap tablosu daha hızlıdır. Buradaki formüller Türkçe Excel içindir; ondalık ayırıcı virgül, bağımsız değişkenlerin ayırıcısı noktalı virgüldür. İngilizce programlarda `EĞER`, `S_SAYI_ÜRET`, `ORTALAMA`, `KAREKÖK` ve `MUTLAK` yerine `IF`, `RAND`, `AVERAGE`, `SQRT` ve `ABS` yazılır, örneğin `=IF(RAND()<0.4,1,0)`. `S_SAYI_ÜRET()` işlevi 0 ile 1 arasında rastgele bir sayı verir ve her sayı ötekiler kadar olasıdır. Bu yüzden `S_SAYI_ÜRET()<0,4` ifadesi 0.4 olasılıkla doğrudur. Açılış örneğindeki okulun simülasyonunu yapmak için:

1. A1 ile Y1 arasındaki hücrelere `=EĞER(S_SAYI_ÜRET()<0,4;1;0)` yazın. Her hücre örneklemin bir öğrencisidir: yürüyerek gelenler için 1, ötekiler için 0.
2. Z1 hücresine `=ORTALAMA(A1:Y1)` yazın. Bu, 25 öğrencilik bir örneklem için $\hat{p}$ değeridir.
3. İlk satırı 1000. satıra kadar aşağı kopyalayın. Artık 1000 örnekleminiz var.
4. Z sütununun histogramını çizin, ortalamasını ve standart sapmasını hesaplayın.

Tablo yeniden hesapladığında bütün rastgele sayılar değişir ve histogram biraz değişir. Merkezi, yayılımı ve biçimi hemen hemen aynı kalır.

@fig:sdi-simulate böyle bir simülasyonun sonucunu 25 ve 100 büyüklüğündeki örneklemlerle gösteriyor. 25 büyüklüğündeki örneklemlerde 1000 $\hat{p}$ değerinin ortalaması 0.396, standart sapması 0.095 çıktı. 100 büyüklüğündeki örneklemlerde ortalama 0.400, standart sapma 0.049 oldu. Üç şey öne çıkıyor.

1. Merkez. İki histogram da gerçek değer olan 0.4 yakınında toplanır.
2. Yayılım. $n = 100$ için histogram, $n = 25$ için olanın yaklaşık yarısı kadar geniştir. Örneklem dört kat büyüktür, yayılım ise yarı kadardır.
3. Biçim. İki histogram da çan biçimindedir ve biçim $n = 100$ için daha düzgündür.

::: figure fig:sdi-simulate {fig=s22-sdi-simulate width=1}
$p = 0.4$ olan bir evrenden simülasyonla alınan 1000 örneklemin örneklem oranlarının histogramları: (a) 25 büyüklüğünde örneklemler, (b) 100 büyüklüğünde örneklemler. Her sütun 0.04 genişliğinde bir aralığı kapsar.
:::

## Örnekleme dağılımı

::: definition def:sdi-sampling-distribution (Örnekleme dağılımı)
Bir evren, bir $n$ büyüklüğü ve rastgele örneklem almanın bir yolunu sabitleyin. Örneklemden hesaplanan bir istatistik bu durumda bir rastgele değişkendir. Bu değişkenin olasılık dağılımına istatistiğin **örnekleme dağılımı** denir.
:::

Birçok örneklemle yapılan bir simülasyonun histogramı, çok sayıda denemeden sonra bir olayın göreli sıklığının olasılığına yakın olması gibi, örnekleme dağılımına yakındır. Örneklem oranı için hiç simülasyona gerek yoktur, çünkü dağılımı tam olarak biliriz: $\hat{p} = \frac{X}{n}$ ve $X$ binom dağılımına uyar. Böylece $\hat{p}$, $\frac{k}{n}$ değerini $\binom{n}{k}p^k(1 - p)^{n - k}$ olasılığıyla alır. Simülasyon bu dağılımı görmemizi sağlar ve dağılımı hesaplaması zor istatistikler için de işe yarar.

::: example ex:sdi-small-exact (Elle bir örnekleme dağılımı)
$p = 0.4$ ve $n = 3$ olsun. Bu durumda $\hat{p}$, $0, \frac13, \frac23, 1$ değerlerini şu olasılıklarla alır:
$$ 0.6^3 = 0.216, \quad 3 \cdot 0.4 \cdot 0.6^2 = 0.432, \quad 3 \cdot 0.4^2 \cdot 0.6 = 0.288, \quad 0.4^3 = 0.064 . $$
Bunların toplamı 1'dir. $\hat{p}$ değerinin beklenen değeri $\frac{0.432 + 2 \cdot 0.288 + 3 \cdot 0.064}{3} = \frac{1.2}{3} = 0.4$ olur, bu da $p$'dir. 3 üyeli hiçbir örneklem $\hat{p} = 0.4$ veremez ama ortalamada $\hat{p}$ tam olarak doğrudur.
:::

::: pitfall
Örnekleme dağılımı, tek bir örneklemdeki verilerin dağılımı değildir. 25 öğrencilik bir örneklemin verisi, 25 tane sıfır ve birden oluşan bir listedir. Örnekleme dağılımı ise olası bütün örneklemler üzerindeki $\hat{p}$ değerleriyle ilgilidir. Her seferinde “neyin dağılımı?” diye sorun.
:::

::: check chk:sdi-simulation
1. $p = 0.4$ olan bir evrenden 25 büyüklüğündeki örneklemlerin simülasyonunda hangi sonuç daha şaşırtıcıdır: $\hat{p} = 0.44$ mü, $\hat{p} = 0.76$ mı? @fig:sdi-simulate içindeki resmi kullanın.
2. Altı için 1, diğer sonuçlar için 0 veren, bir zar atışının simülasyonunu yapan bir hesap tablosu hücresinin formülünü yazın.
3. $p = 0.5$ ve $n = 2$ olsun. $\hat{p}$ değerinin örnekleme dağılımını verin.
:::
