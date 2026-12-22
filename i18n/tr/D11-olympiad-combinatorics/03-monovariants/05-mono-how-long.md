---
title: Ne kadar sürdüğü
source: content/D11-olympiad-combinatorics/03-monovariants/05-mono-how-long.md
source_hash: "a078c4a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sürecin durduğunu ispatlayan monovaryant çoğu zaman bize daha fazlasını söyler: sürecin en çok kaç adım atabileceğini. $f$ tam sayı değerleri alıyorsa, $m$ ile $M$ arasında kalıyorsa ve her adımda en az 1 azalıyorsa, hiçbir koşu $M - m$ adımdan fazla sürmez. Beşgen en çok $f/(2S)$ adımda durur (@prop:mono-pentagon), işaret süreci de en çok $(A - T_0)/2$ hamlede durur (@prop:mono-signs). Bu sınırlar çoğu zaman gerçeğin çok uzağındadır ama bazı monovaryantlar adım sayısını tam olarak verir.

## Takaslarla sıralama

$1, \dots, n$ sayılarını bir sırayla $p$ olarak bir satıra dizin. Bir hamle, yanlış sırada olan, yani büyüğü solda duran iki komşuyu seçer ve ikisini takas eder. Satır sıralanınca süreç durur.

Bölüm 2'deki $p$ permütasyonunun inversiyonlarını hatırlayın: $p_i > p_j$ olan $i < j$ yer çiftleri, sayıları $\operatorname{inv}(p)$ ile gösterilir. Yanlış sırada duran iki komşuyu takas etmek, bu ikilinin oluşturduğu inversiyonu kaldırır ve başka hiçbir çiftin sırasını değiştirmez. Yani her hamle $\operatorname{inv}$ değerini tam olarak 1 azaltır. Satır, $\operatorname{inv} = 0$ olduğunda sıralıdır. Bu yüzden hangi hamleleri seçersek seçelim her koşu tam olarak $\operatorname{inv}(p)$ hamle sürer. En çok $\binom{n}{2}$'dir ve $n, n - 1, \dots, 1$ satırı için ortaya çıkar, çünkü bu satırda her çift bir inversiyondur.

Burada monovaryant tam olarak 1 azalır ve süreç tam olarak 0'da durur, yani monovaryant adım sayısıdır. Genel olarak bu kadar şanslı değilizdir ve adım sayısı için ayrı bir argüman gerekir.

## IMO 2019'un paraları

::: example ex:mono-bath (IMO 2019, Problem 5)
Harry'nin soldan sağa bir satırda $n$ parası var ve her biri tura (H) ya da yazı (T) gösteriyor. Tam olarak $k > 0$ para H gösteriyorsa soldan $k$. parayı çevirir. Bütün paralar T gösteriyorsa durur. Örneğin $n = 3$ için THT başlangıcı THT, HHT, HTT, TTT dizisini verir, yani üç adım sürer. $C$ başlangıcından itibaren adım sayısına $L(C)$ deyin. Her $C$ için $L(C)$'nin sonlu olduğunu gösterin ve bütün $2^n$ başlangıç üzerinden $L(C)$'nin ortalamasını bulun.
:::

Bu, Bath'te yapılan olimpiyatın 5. problemiydi [@imo2019] ve Bath Bankası adıyla anılıyordu. H sayısı bir monovaryant değildir: bir adım tek bir parayı çevirir ve H sayısı 1 artar ya da 1 azalır. @fig:mono-bath-graph, $n = 3$ için sekiz başlangıcın hepsini gösteriyor. En uzun koşu THH'den başlar ve 6 adım sürer.

::: figure fig:mono-bath-graph {fig=d11-mono-bath-graph}
$n = 3$ için paraların durum çizgesi. Her konfigürasyondan sonrakine giden tek bir ok çıkar ve oklar TTT'de biter. Konfigürasyonlar, adım sayılarına $L$ göre 0'dan 6'ya kadar sütunlar hâlinde dizilmiştir.
:::

Durum çizgesi, bütün okları TTT'ye bakan bir ağaçtır. Bu, sürecin $n = 3$ için durduğunu ispatlar. Genel $n$ için son paraya bakarız.

## Son para

$n$ paralık bir başlangıcı $C'X$ biçiminde yazın. Burada $C'$ ilk $n - 1$ para, $X$ son paradır. Bir $C'$ satırı için $\overline{C'}$, satırın sağdan sola okunmuş ve her parası çevrilmiş hâlidir. Örneğin $C' = \mathrm{HHT}$ ise $\overline{C'} = \mathrm{HTT}$ olur.

::: proposition prop:mono-bath (Bath Bankası'nın paraları)
$n - 1$ paralık her $C'$ satırı için şunlar geçerlidir:
$$ L(C'\mathrm{T}) = L(C') , \qquad L(C'\mathrm{H}) = L(\overline{C'}) + n , $$
Burada $L(C')$ ve $L(\overline{C'})$, $n - 1$ paralık satırların adım sayılarıdır. Yani her $C$ başlangıcı için $L(C)$ sonludur ve $2^n$ başlangıç üzerinden $L(C)$'nin ortalaması $n(n + 1)/4$'tür.
:::

::: proof
Önce son para T göstersin. Son para T gösterdiği sürece en çok $n - 1$ para H gösterir, bu yüzden Harry $n$. parayı hiç çevirmez. O hâlde ilk $n - 1$ para, $n - 1$ paralık sürece uyar ve son para T kalır. Yani $L(C'\mathrm{T}) = L(C')$.

Şimdi son para H göstersin ve $h$, $C'$ içindeki H sayısı olsun. Harry soldan sayarak $h + 1$ numaralı parayı çevirir. $\overline{C'}$ içinde $(n - 1) - h$ tane H vardır, bu yüzden onun süreci soldan $(n - 1) - h$ numaralı parayı çevirir. Geriye doğru okuyunca bu, $C'$ içindeki $h + 1$ numaralı paradır. Yani $C'\mathrm{H}$ üzerindeki adım ile $\overline{C'}$ üzerindeki adım, iki yönde okunan aynı parayı çevirir. Adımdan sonra son para hâlâ H gösterir ve ilk $n - 1$ para yine $\overline{D}$ satırıdır. Burada $D$, sürecin $\overline{C'}$'den bir adımda yaptığı satırdır. Bu, $h + 1 \le n - 1$ olduğu sürece, yani $C'$ tamamen H olmadığı ya da $\overline{C'}$ tamamen T olmadığı sürece adım adım devam eder.

Böylece $L(\overline{C'})$ adım sonra $\overline{C'}$ tamamen T olur ve Harry'nin elinde $n$ tane H'den oluşan $\mathrm{H}^n$ satırı bulunur. Sonraki adım $n$ numaralı parayı çevirir ve $\mathrm{H}^{n-1}\mathrm{T}$ verir. İlk kısma göre bu satır $\mathrm{H}^{n-1}$ gibi davranır. $\mathrm{H}^m$ satırından başlayan süreç sırayla $m, m - 1, \dots, 1$ numaralı paraları çevirir ve $m$ adım sürer. Toplamda $L(C'\mathrm{H}) = L(\overline{C'}) + 1 + (n - 1)$ olur.

Sonluluk, $n$ üzerinden [[proof-by-induction|tümevarımla]] çıkar: $n = 1$ için $L(\mathrm{T}) = 0$ ve $L(\mathrm{H}) = 1$'dir. İki formül, $n - 1$ paralık satırların $L$ değerlerinden $n$ paralık satırların $L$ değerlerini verir.

Ortalama için $E_n$, $n$ paralık $2^n$ satır üzerinden $L$'nin ortalaması olsun. Satırların yarısı T ile, yarısı H ile biter. $C'$, $n - 1$ paralık bütün satırları dolaşırken $\overline{C'}$ de bütün satırları dolaşır, çünkü tersine çevirip paraları çevirme işlemi bir kez daha yapılınca geri alınır. Yani T ile biten satırların ortalaması $E_{n-1}$, H ile biten satırların ortalaması $E_{n-1} + n$ olur. O zaman şu olur:
$$ E_n = \tfrac12 E_{n-1} + \tfrac12 (E_{n-1} + n) = E_{n-1} + \frac{n}{2} . $$
$E_0 = 0$ ile bu, $E_n = \frac12 (1 + 2 + \dots + n) = n(n + 1)/4$ verir.
:::

$n = 3$ için ortalama 3'tür ve @fig:mono-bath-graph içindeki $0, 1, 2, 3, 3, 4, 5, 6$ değerlerinin toplamı 24'tür. $n = 4$ için ortalama 5'tir ve @fig:mono-bath-steps on altı değerin hepsini gösteriyor. H ile biten satırların değerleri, üç paralık satırların değerlerinin 4 fazlasıdır.

::: figure fig:mono-bath-steps {fig=d11-mono-bath-steps}
$n = 4$ para için 16 başlangıcın her birinin adım sayısı $L(C)$. Her başlangıcın harfleri çubuğunun altına yazılmıştır. Koyu çubuklar H ile biten başlangıçlara aittir. Değerlerin toplamı 80'dir ve kesikli çizgi 5 ortalamasını gösterir. En uzun koşu TTHH'den başlar ve 10 adım sürer.
:::

Monovaryant nerede? $r$, satırın sağ ucunda, son H'den sonra T gösteren para sayısı olsun. Bu $r$ para T gösterdiği sürece en çok $n - r$ para H gösterir, bu yüzden Harry onları hiç çevirmez. Yani $r$ hiç azalmaz ve bir monovaryanttır. Her adımda artmaz ve yukarıdaki ispat, iki artış arasındaki süreyi sınırlayan şeydir: tümevarım, her düzeyde ölçülmüş bir bekleme içeren bir monovaryant argümanıdır.

examples/D11/process programı ortalamayı 12'ye kadar her $n$ için kontrol eder. H sayısı $k$'yı ilerledikçe tutar, böylece her adım bir para çevirmeye mal olur.

```go file=examples/D11/process/process.go region=coins
c = append([]bool(nil), c...)
k := 0 // the number of heads
for _, h := range c {
    if h {
        k++
    }
}
steps := 0
for k > 0 {
    c[k-1] = !c[k-1] // turn over the k-th coin
    if c[k-1] {
        k++
    } else {
        k--
    }
    steps++
}
return steps
```

Aynı indirgeme bağıntısı en uzun koşuyu da verir. $n$ para için $L$'nin en büyük değeri $n(n + 1)/2$'dir ve bir başlangıç bu değere ulaşır. Bunu @exr:mono-bath-max ile ispatlamanız istenir. $n = 4$ için bu başlangıç TTHH'dir ve 10 adım sürer.

::: check chk:mono-how-long
1. Para sürecini THH'den ve HTHT'den çalıştırın ve adımları sayın. İlk cevabı $L(C'\mathrm{H}) = L(\overline{C'}) + n$ formülüyle kontrol edin.
2. $n = 4$ ve $\operatorname{inv}(p) = 6$ olan sıralama sürecinin her satırının $4, 3, 2, 1$ satırı olduğunu gösterin.
3. @prop:mono-bath içindeki formülleri kullanarak $n = 2$ için $L$'nin ortalamasını bulun ve dört başlangıçla kontrol edin.
:::
