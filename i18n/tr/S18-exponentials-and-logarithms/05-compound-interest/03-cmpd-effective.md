---
title: "Teklifleri karşılaştırmak: yıllık efektif faiz oranı"
source: content/S18-exponentials-and-logarithms/05-compound-interest/03-cmpd-effective.md
source_hash: "5ad1abf7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç banka bir tasarruf hesabı için teklif veriyor. A bankası yılda $\%6$ öder ve faizi her ay ekler. B bankası yılda $\%6.1$ öder ve faizi yılda bir kez ekler. C bankası yılda $\%6.05$ öder ve faizi üç ayda bir ekler. Nominal oranlar farklıdır, dönemler de farklıdır. Bu yüzden teklifleri oranlarına bakarak karşılaştıramayız. Her teklif için, bir tam yılda ne ödediğini söyleyen tek bir sayıya ihtiyacımız var.

## Yıllık efektif faiz oranı

::: definition def:cmpd-effective (Yıllık efektif faiz oranı)
Bir teklifin **yıllık efektif faiz oranı**, faizin yılda bir kez eklendiği ve bir yıl sonunda teklifle aynı tutarı veren $i$ oranıdır. Yıllık (nominal) oran $r$ ise ve faiz yılda $n$ kez ekleniyorsa bu oran şudur:
$$ i = \left(1 + \frac{r}{n}\right)^n - 1. $$
:::

Formül, $t = 1$ alınarak @prop:cmpd-periods önermesinden çıkar: teklif $P$ tutarını $P\left(1 + \frac{r}{n}\right)^n$ yapar, yılda bir kez uygulanan $i$ oranı ise $P$ tutarını $P(1 + i)$ yapar. Tanımdaki $i$ değeri için iki tutar eşittir. $n = 1$ için efektif oran nominal orana eşittir. $r > 0$ ve $n \ge 2$ için @prop:cmpd-split önermesine göre efektif oran daha büyüktür.

Efektif oran yalnızca bir yıl için değil, her tam yıl sayısı için kullanılabilir.

::: proposition prop:cmpd-effective-years (Bütün yıllar için tek oran)
Yıllık oran $r$ olsun ve faiz yılda $n$ kez eklensin; $i$ bu teklifin yıllık efektif faiz oranı olsun. $t$ tam yıl sonunda teklif $P$ tutarını $P(1 + i)^t$ yapar.
:::

::: proof
@prop:cmpd-periods önermesine ve kuvvetin kuvveti kuralına göre, $t$ yıl sonundaki tutar şudur:
$$ P\left(1 + \frac{r}{n}\right)^{nt} = P\left(\left(1 + \frac{r}{n}\right)^{n}\right)^{t} = P(1 + i)^t. $$
:::

Demek ki efektif oranları aynı olan iki teklif, her tam yıl sonunda aynı tutarı verir. Teklifleri karşılaştırmak için efektif oranlarını karşılaştırırız.

::: example ex:cmpd-three-banks (Üç banka)
Kısmın başındaki üç teklifin efektif oranlarını bulun ve en iyisini seçin.

A bankası: $i = 1.005^{12} - 1 \approx 0.06168$, yani $\%6.168$. B bankası: $i = 0.061$, yani $\%6.1$. C bankası: $i = \left(1 + \frac{0.0605}{4}\right)^4 - 1 \approx 0.06189$, yani $\%6.189$. En iyisi C bankasıdır, sonra A bankası, sonra B bankası gelir. En kötü teklif, nominal oranı en yüksek olan B bankasınınkidir. @fig:cmpd-offers üç oranı gösteriyor.
:::

::: figure fig:cmpd-offers {fig=s18-cmpd-offers width=0.9}
@ex:cmpd-three-banks örneğindeki üç teklif. Her sütun çifti nominal oranı (açık renk) ve yıllık efektif faiz oranını (koyu renk) yüzde olarak gösterir. Küçük farkları göstermek için düşey eksen $\%5.9$'dan başlar.
:::

Farklar küçük görünür: 1000 lira için bir yılda C bankası B bankasından yaklaşık 0.89 lira fazla öder. Daha büyük tutarlarda ve çok yıl boyunca fark büyür. 50 000 lira için 20 yıl sonunda tutarlar C bankasında $50\,000 \cdot \left(1 + \frac{0.0605}{4}\right)^{80} \approx 166\,162$, B bankasında $50\,000 \cdot 1.061^{20} \approx 163\,410$ lira olur.

## Krediler ve kredi kartları

Borç aldığınızda aynı oran sizin aleyhinize işler. Bir kredi kartı, ödemediğiniz borca ayda $\%2$ faiz uygular. Nominal oranı yılda yüzde $12 \cdot 2 = 24$'tür. Efektif oranı şudur:
$$ i = 1.02^{12} - 1 \approx 0.2682, $$
yani yaklaşık $\%26.8$'dir. Ödemediğiniz 1000 liralık bir borç bir yılda yaklaşık 1268 lira olur. @fig:cmpd-card borcu ay ay gösteriyor.

::: figure fig:cmpd-card {fig=s18-cmpd-card width=0.85}
Ayda $\%2$ faizli bir kredi kartında 24 ay boyunca 1000 liralık bir borç. Noktalar $m$ ay sonra $1000 \cdot 1.02^m$ değerleridir. Kesikli doğru, yıllık $\%24$ basit faizle borcu gösterir. 24 ay sonra borç yaklaşık 1608 lira olur, basit faizle ise 1480 lira olur.
:::

::: pitfall pit:cmpd-months-add (Aylık oranlar toplanmaz)
“Ayda $\%1$, yılda $\%12$ eder.” Aylık çarpanlar çarpılır, bu yüzden ayda $\%1$, yılda $1.01^{12} - 1 \approx \%12.68$ eder. Ters yönde, yılda $\%12$ efektif oran ayda $\%1$ değildir. Ayda $1.12^{1/12} - 1 \approx \%0.949$ eder, yani biraz daha azdır.
:::

## Yıllık orandan aylık orana

Bir banka bazen yılın yalnızca bir parçası için, açıkladığı $i$ efektif oranıyla faiz ödemek zorundadır. Her ay için $(1 + j)^{12} = 1 + i$ olacak şekilde bir $j$ oranı kullanır. Böylece on iki ay bir yıl eder. $\frac{1}{12}$ [[rational-exponent|rasyonel üssü]] ile bu oran şudur:
$$ j = (1 + i)^{1/12} - 1. $$
$i = \%5$ için $j = 1.05^{1/12} - 1 \approx \%0.4074$ olur. O zaman $t$ yıl için çarpan, $t$ kesirli olsa bile, örneğin $\frac{7}{12}$ iken, $(1 + i)^t$ olur: yedi ay $(1 + j)^7 = (1 + i)^{7/12}$ verir. Aynı biçimde $t$ bir [[real-exponent|gerçek sayı üs]] olduğunda her $t \ge 0$ zamanı için $P(1 + i)^t$ modeli elde edilir.

::: check chk:cmpd-effective
1. Yıllık faiz oranı $\%8$ olan ve faizi üç ayda bir ekleyen bir hesabın yıllık efektif faiz oranını bulun.
2. Hangi teklif daha iyidir: faizin aylık eklendiği yıllık $\%4.9$ mu, faizin yılda bir kez eklendiği yıllık $\%5$ mi?
3. Bir kredinin maliyeti ayda $\%1.5$'tir. Yıllık efektif faiz oranını bulun.
4. Bir hesabın efektif oranı yılda $\%6$'dır. 2000 lira için 9 ay sonraki tutarı bulun.
:::
