---
title: Kantil-kantil grafikleri
source: content/P2-statistics/01-descriptive-statistics/07-desc-qq.md
source_hash: "98f42b6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitaptaki yöntemlerin çoğu verinin normal bir dağılımdan geldiğini varsayar. S22 bunu normal yüzdelik grafiğiyle kontrol etti. Bu kısım o grafiğin neden işe yaradığını açıklıyor ve aynı fikri veriyi herhangi bir dağılımla, iki örneklemi de birbiriyle karşılaştırmak için kullanıyor.

## Fikir

Veri, sürekli bir $F$'den alınmış bir b.a.d. örneklem olsun. Kısım 3 gereğince $F(X_{(k)})$'nın dağılımı, ortalaması $\frac{k}{n + 1}$ ve standart sapması en çok $\frac{1}{2\sqrt{n + 2}}$ olan $\operatorname{Beta}(k, n + 1 - k)$ dağılımıdır. Yani $F(x_{(k)})$, $\frac{k}{n+1}$'e yakındır ve $x_{(k)}$, $F^{-1}(\frac{k}{n+1})$ kantiline yakındır. Sıralanmış veriyi bu kantillere karşı çizersek noktalar $y = x$ doğrusunun yakınında yer alır.

$F$'yi nadiren biliriz, ama biçimini çoğu zaman biliriz. Bir konum-ölçek ailesi, $\mu + \sigma Z$ rastgele değişkenlerinin dağılımlarının kümesidir. Burada $Z$'nin dağılım fonksiyonu sabit bir $G$'dir, $\mu$ gerçek sayıdır ve $\sigma > 0$'dır. Normal dağılımlar $G = \Phi$ ile bir aile oluşturur. $F(x) = G(\frac{x - \mu}{\sigma})$ ise $F^{-1}(p) = \mu + \sigma G^{-1}(p)$ olur. Bu yüzden $(G^{-1}(p_k), x_{(k)})$ noktaları, $\mu$ ve $\sigma$ ne olursa olsun, $y = \mu + \sigma x$ doğrusunun yakınında yer alır. Grafik, önce parametreleri kestirmeden biçimi test eder.

Çizim konumları $p_k$, $\frac{k}{n+1}$'e yakın sayılardır. Programlar $\frac{k}{n+1}$, $\frac{k - 1/2}{n}$ ve başka değerler kullanır. $n \ge 20$ için bu seçim sonucu az değiştirir. Biz $p_k = \frac{k - 1/2}{n}$ alıyoruz.

Verinin $G$ dağılımına karşı **kantil-kantil grafiği** (quantile-quantile plot), $k = 1, \ldots, n$ için $(G^{-1}(p_k), x_{(k)})$ noktalarının kümesidir. $G = \Phi$ olduğunda bu, S22'deki normal yüzdelik grafiğidir.

Karşılaştırılacak doğru, yargılamak istediğimiz değerlere bağlı olmamalıdır. İyi bir seçim çeyreklerden geçen doğrudur: $(G^{-1}(\frac14), Q_1)$ ve $(G^{-1}(\frac34), Q_3)$ noktalarını birleştirir. Normal dağılım için eğimi $\frac{Q_3 - Q_1}{1.349}$'dur ve bu, $\sigma$'nın dirençli bir kestirimidir.

## Biçimleri okumak

@fig:desc-qq içindeki resim üç normal kantil-kantil grafiğini gösteriyor. Nokta bulutunun biçimi, $F$'nin normal aileden nasıl ayrıldığını söyler.

::: figure fig:desc-qq {fig=p2-desc-qq width=1}
Çeyreklerden geçen doğruyla normal kantil-kantil grafikleri. (a) 50 simüle normal değer: noktalar doğruyu izler, uçlar doğrudan biraz uzaklaşır. (b) Hızı 1 olan 50 simüle bekleme süresi: noktalar yukarı doğru kıvrılır, dağılım sağa çarpıktır. (c) Uyku verileri: dokuz nokta doğrunun yakınında, 4.6 ise doğrunun çok üstünde.
:::

- Noktalar bir doğru boyunca dizilmişse: dağılım ailenin içindedir. Doğrunun dikey ekseni kestiği nokta $\mu$'yü, eğimi $\sigma$'yı kestirir.
- Yukarı doğru kıvrılan, yani dışbükey bir eğri, üst ucu doğrunun üstünde: dağılım sağa çarpıktır, bir bekleme süresi gibi. Aşağı doğru kıvrılan eğri sola çarpıktır.
- Sol ucu doğrunun altında, sağ ucu üstünde olan bir S biçimi: kuyruklar normalden ağırdır, Bölüm 2'deki $t$ dağılımlarında olduğu gibi. Ters S, düzgün dağılımda olduğu gibi normalden hafif kuyruklar demektir.
- Bir uçta doğrudan çok uzak bir ya da iki nokta: çok uzaktaki değerler; bunlar hata da olabilir, ağır bir kuyruğun işareti de.

Normal veride bile grafiğin uçları doğrudan ayrılır, çünkü uç sıra istatistiklerinin yayılımı en büyüktür. $n = 10$ olan uyku verilerinde 0.0'daki en düşük nokta ve 4.6'daki en yüksek nokta doğrunun dışında kalır. Düşük nokta olağan sapmanın içindedir. Yüksek nokta doğrunun 2.2 saat üstündedir, bu da $\sigma$'nın 0.593 olan dirençli kestiriminin neredeyse dört katıdır. On noktalı bir grafik bir dağılımın normal olduğunu ispatlayamaz; ama bir değerin ikinci kez bakmayı hak ettiğini gösterebilir.

::: example ex:desc-qq-sleep (Uyku grafiği)
$n = 10$ için $p_k = \frac{k - 1/2}{10}$ konumları $0.05, 0.15, \ldots, 0.95$'tir ve normal kantiller $\pm 0.126$, $\pm 0.385$, $\pm 0.674$, $\pm 1.036$ ve $\pm 1.645$'tir. Sıralanmış veri bunlara karşı çizilir. Okul çeyrekleri 1.0 ve 1.8 ile çeyreklerden geçen doğrunun eğimi $\frac{0.8}{1.349} = 0.593$'tür ve doğru $(0, 1.4)$ noktasından geçer. $1.645$'te doğru $1.4 + 0.593 \cdot 1.645 = 2.38$ verir, veri ise 4.6 verir.
:::

## İki örneklem

Aynı fikir iki örneklemi karşılaştırır. $x_1, \ldots, x_n$ ve $y_1, \ldots, y_n$ aynı büyüklükte olsun. $(x_{(k)}, y_{(k)})$ noktalarını çizin. İki dağılım eşitse noktalar $y = x$ yakınında yer alır. İkinci dağılım birincinin $b$ kadar kaydırılmış hâliyse noktalar $y = x + b$ yakınında yer alır. Birincinin bir $m$ merkezi çevresinde $c$ katsayısıyla uzatılmış hâliyse noktalar $y = m + c(x - m)$ yakınında yer alır. Farklı büyüklükteki örneklemlerde grafik, büyük örneklemin örneklem kantillerini küçük olanın konumlarında kullanır.

Bu grafik her örneklemin yalnızca sıra istatistiklerini kullanır, eşleşmeyi kullanmaz. Uyku verilerinde iki sütun aynı on hastadan gelir. Sıralanmış sütunların grafiği bunu yok sayar; Kısım 8 ise çiftleri kullanıyor.

::: pitfall pit:desc-qq-axes (Veri hangi eksende)
S22 veriyi burada olduğu gibi dikey eksene koyar, ama bazı kitaplar ve programlar veriyi yatay eksene, normal kantilleri dikey eksene koyar. O zaman sağa çarpıklık eğriyi yukarı değil aşağı doğru kıvırır ve doğrunun eğimi $\frac{1}{\sigma}$'yı kestirir. Biçimi okumadan önce eksenlerin etiketlerini okuyun.
:::

::: check chk:desc-qq
1. Bir verinin normal kantil-kantil grafiği $y = 3 + 2x$ doğrusu boyunca uzanıyor. Dağılımın ortalamasını ve standart sapmasını kestirin.
2. Veri, 100 normal değerin $z^2$ karelerinden oluşuyor. Normal grafikte nasıl bir biçim beklersiniz?
3. $n = 4$ için $p_k = \frac{k - 1/2}{n}$ alarak çizim konumlarını ve normal kantilleri bulun.
:::
