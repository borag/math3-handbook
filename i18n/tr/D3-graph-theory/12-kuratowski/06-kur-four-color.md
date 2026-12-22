---
title: Dört renk teoremi
source: content/D3-graph-theory/12-kuratowski/06-kur-four-color.md
source_hash: "2b198e21"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, düzlemsel çizgelerin 5-boyanabilir olduğunu ispatladı (@thm:five-color) ve dört rengin yeterli olduğunu ifade etti (@thm:four-color). Bu kısım, dört renk teoreminin ispatının nasıl kurulduğunu açıklar: her üçgenlemenin içermesi gereken bir konfigürasyon listesi ve en küçük bir karşı örneğin bunların hiçbirini içermediğinin ispatı. İlk parça, yük boşaltma denen bir sayma yöntemini kullanır. İkinci parça Kempe zincirlerini (@def:col-kempe-chain) ve bir bilgisayarı kullanır.

## En küçük bir karşı örnek

Dört renk teoreminin yanlış olduğunu varsayın ve $G$, 4-boyanamayan, olabildiğince az köşeli bir düzlemsel çizge olsun. $G$ maksimal düzlemsel olana kadar ona ayrıtlar ekleyin. Büyük çizgenin bir 4-boyaması $G$'yi de boyar, bu yüzden büyük çizge yine en küçük bir karşı örnektir. Dolayısıyla $G$'yi, $n \ge 5$ köşeli bir düzlem üçgenlemesi olarak alabiliriz. @prop:kur-triangulation-edges gereğince $G$ 3-bağlantılıdır ve en küçük derecesi $\delta$, @cor:col-degree-five gereğince $3 \le \delta \le 5$ koşulunu sağlar.

Derecesi 3 olan bir $v$ köşesi bulunamaz: $G - v$'yi $G$'nin seçimi gereğince boyayın, dört renkten biri $v$'de boştur. Derecesi 4 olan bir köşe de bulunamaz. İspat, @thm:five-color içindeki Kempe zinciri argümanıdır, yalnızca beş komşunun yerine dört komşu vardır. $v$ çevresindeki sıralarıyla $v_1, v_2, v_3, v_4$ komşuları dört renk kullanıyorsa, $v_1$'den ya da $v_2$'den başlayan zincirdeki iki rengin yerini değiştirin. Demek ki $\delta = 5$. A. B. Kempe 1879'da derece 5'te durdu [@kempe1879] ve P. J. Heawood 1890'da onun argümanındaki boşluğu buldu [@heawood1890].

Ayırıcı üçgenler de olamaz. Argüman, bir indirgemenin ilk örneğidir.

::: proposition prop:kur-separating-triangle (Ayırıcı üçgen yoktur) {lean="none: needs the faces of plane triangulations"}
En küçük bir karşı örnek olan $G$'de her üçgen bir yüzü sınırlar.
:::

::: proof
$xyz$, bir yüzü sınırlamayan bir üçgen olsun. O zaman üçgenin her iki tarafında köşeler vardır, çünkü köşesi olmayan bir tarafın ayrıtı da yoktur ve dolayısıyla o taraf bir yüzdür. $G_1$, üçgen ve onun içindeki her şey olsun; $G_2$ de üçgen ve onun dışındaki her şey olsun. İkisinin de köşe sayısı $G$'den azdır, bu yüzden ikisinin de 4-boyamaları vardır. Üçgen her birinde üç farklı renk alır. $G_2$'nin renklerini, $x$, $y$ ve $z$ köşeleri $G_1$'deki renkleri alacak biçimde yeniden adlandırın. İki boyama birlikte $G$'yi boyar. Bu bir çelişkidir.
:::

G. D. Birkhoff bunu 1913'te uzunluğu 4 olan ayırıcı döngülere ve yalnızca bir köşeyi çevreleyenler dışında, uzunluğu 5 olan ayırıcı döngülere genişletti [@birkhoff1913].

## Konfigürasyonlar

::: definition def:kur-configuration (İndirgenebilir konfigürasyonlar ve kaçınılmaz kümeler) {lean="none: needs the faces of plane triangulations"}
Bir $T$ düzlem üçgenlemesindeki bir **konfigürasyon** (configuration), $T$'nin bir $R$ döngüsünden, yani halkadan, $R$'nin içindeki köşelerden ve ayrıtlardan ve bu iç köşelerin $T$'deki derecelerinden oluşur. Dört renk teoreminin hiçbir en küçük karşı örneği bir konfigürasyonu içermiyorsa, bu konfigürasyona **indirgenebilir konfigürasyon** (reducible configuration) denir. En küçük derecesi 5 olan her düzlem üçgenlemesi bir konfigürasyon kümesinin konfigürasyonlarından birini içeriyorsa, bu kümeye **kaçınılmaz küme** (unavoidable set) denir.
:::

Dört komşusu halka olan, derecesi 4 olan bir köşe, gördüğümüz gibi, indirgenebilir bir konfigürasyondur. İndirgenebilir konfigürasyonlardan oluşan kaçınılmaz bir küme dört renk teoremini ispatlar: en küçük bir karşı örnek konfigürasyonlardan birini içerirdi ve içeremez. Demek ki ispatın iki yarısı vardır. Biri kaçınılmaz bir küme bulur, öbürü bu kümenin her konfigürasyonunun indirgenebilir olduğunu kontrol eder.

İndirgenebilirliği kontrol etmek için, renklerin yeniden adlandırılması farkıyla, $R$ halkasının 4-boyamaları alınır. $R$'nin dışının zorlayabileceği her boyama, belki $R$'nin dışında yapılan Kempe zinciri değişimlerinden sonra, içeriye genişletilebilmelidir. Uzunluğu $k$ olan bir halkanın $3^k + 3(-1)^k$ boyaması vardır, bu yüzden bu yarıyı bir bilgisayar yapar.

## Yük boşaltma

Diğer yarı bir sayıma dayanır. Bir düzlem üçgenlemesinin her $v$ köşesine [yük]{.idx} olarak $\deg(v) - 6$ değerini verin.

::: proposition prop:kur-charge-sum (Toplam yük) {lean="none: needs Euler's formula for plane triangulations"}
$n$ köşeli bir düzlem üçgenlemesinde,
$$ \sum_{v} \bigl(\deg(v) - 6\bigr) = -12 . $$ {#eq:kur-charge}
:::

::: proof
@prop:kur-triangulation-edges gereğince dereceler toplamı $2m = 2(3n - 6)$'dır, bu yüzden toplam $6n - 12 - 6n = -12$ olur.
:::

Yükü, toplam $-12$ kalacak biçimde, köşeler arasında sabit yerel kurallarla taşımaya **yük boşaltma** (discharging) denir. Kurallar, verilen bir kümenin bir konfigürasyonu bulunmadıkça her köşeyi en az 0 yükle bırakıyorsa, bu küme kaçınılmazdır. İşte P. Wernicke'ye ait en basit örnek [@wernicke1904].

::: theorem thm:kur-wernicke (Wernicke teoremi) {lean="none: needs Euler's formula and a discharging argument on plane triangulations"}
En küçük derecesi 5 olan bir düzlem üçgenlemesinde, derecesi 5 olan bir köşeyi derecesi 5 ya da 6 olan bir köşeye bağlayan bir ayrıt vardır.
:::

::: proof
Böyle bir ayrıt olmadığını varsayın. Tek bir kural kullanın: derecesi en az 7 olan her köşe, derecesi 5 olan her komşusuna $1/5$ gönderir. @fig:kur-discharging içindeki resim kuralı gösteriyor. Derecesi 5 olan bir köşenin yükü $-1$'dir ve beş komşusunun hepsinin derecesi en az 7'dir, bu yüzden $5 \cdot 1/5$ alır ve yükü 0 olarak biter. Derecesi 6 olan bir köşe 0 yükünü korur.

$v$'nin derecesi $d \ge 7$ olsun. Komşuları, @prop:kur-triangulation-edges ispatındaki gibi, $v$'nin bağ döngüsü üzerinde yer alır; bu, uzunluğu $d$ olan bir döngüdür. Derecesi 5 olan iki komşu bu döngüde hiçbir zaman ardışık değildir, çünkü bir ayrıtla bağlanmış olurlardı. Bu yüzden $v$'nin derecesi 5 olan en çok $d/2$ komşusu vardır ve son yükü en az şu değerdir:
$$ d - 6 - \frac{d}{10} = \frac{9d}{10} - 6 \ge \frac{63}{10} - 6 > 0 . $$
Bütün son yükler en az 0'dır ama toplamları $-12$'dir. Bu bir çelişkidir.
:::

::: figure fig:kur-discharging {fig=d3-kur-discharging width=0.8}
Wernicke kuralı. (a) Yükü $-1$ olan, derecesi 5 olan bir köşe, derecesi en az 7 olan beş komşusunun her birinden $1/5$ alır. (b) Yükü 1 olan, derecesi 7 olan bir köşe, bağ döngüsü üzerinde ardışık olmayan, derecesi 5 olan üç komşusunun her birine $1/5$ gönderir ve $2/5$ tutar.
:::

Demek ki derecesi 4 olan köşe, derecesi 5 olan iki köşe arasındaki bir ayrıt ve derecesi 5 ile 6 olan köşeler arasındaki bir ayrıt kaçınılmaz bir küme oluşturur. Gerçek ispatlar daha büyük konfigürasyonlara ve çok daha fazla kurala ihtiyaç duyar.

## İspatlar

K. Appel ve W. Haken ispatı 1976'da tamamladı [@appel1977]. Birkaç yüz yük boşaltma kuralı ve 1936 konfigürasyondan oluşan kaçınılmaz bir küme kullandılar ve her birinin indirgenebilirliğini bir bilgisayar kontrol etti. N. Robertson, D. Sanders, P. Seymour ve R. Thomas aynı çerçevede daha kısa bir ispat verdi [@robertson1997].

::: theorem thm:kur-rsst (İndirgenebilir konfigürasyonlardan oluşan kaçınılmaz bir küme) {lean="none: a part of the proof of the four color theorem; its computer check is far too large for this library"}
Her birinin halkası en çok 14 köşeli olan, 633 indirgenebilir konfigürasyondan oluşan kaçınılmaz bir küme vardır. Bu küme 32 yük boşaltma kuralıyla bulunur.
:::

Bu ispatın her iki yarısı, yazarların yayımladığı bilgisayar programlarıyla kontrol edilir. Sonraki kısımlar, cevabın kısa bir ispatı olduğu diğer yüzeylerdeki boyamalara ve ardından dört renk teoreminin biçimsel ispatına döner.

Tait teoremine (@thm:ecol-tait) göre dört renk teoremi, köprüsü olmayan her kübik düzlem çizgesinin bir Tait boyaması olduğunu da söyler. Yüzleri üçgen olduğu için, en küçük bir karşı örneğin duali böyle bir kübik çizgedir.

::: check chk:kur-four-color
1. En küçük bir karşı örneğin neden derecesi 3 olan bir köşesi olamaz?
2. Wernicke kuralında, derecesi 5 olan dört komşusu bulunan, derecesi 8 olan bir köşenin son yükünü bulun.
3. Yirmiyüzlünün en küçük derecesi 5'tir. @thm:kur-wernicke teoremindeki ayrıtlardan hangisi onda vardır?
:::
