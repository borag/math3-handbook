---
title: Aralık üzerinde düzgün olasılık
source: content/P1-probability/01-probability-spaces/07-ps-uniform-interval.md
source_hash: "233d3690"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çarkıfeletin ibresi, uzunluğu 1 olan bir çemberin $x$ noktasında durur. Bu çemberi $[0, 1)$ aralığı olacak şekilde kesip açıyoruz. Hiçbir nokta diğerlerinden üstün tutulmaz. İbrenin $[0.2, 0.5]$ aralığında durma şansı nedir? Doğal cevap, aralığın $0.3$ olan uzunluğudur. Aynı biçimde, ayrık aralıkların birleşiminin şansı, @fig:ps-interval-lengths içindeki gibi uzunluklarının toplamı olmalıdır. Bu kısım bu cevapları bir olasılık uzayına dönüştürür.

::: figure fig:ps-interval-lengths {fig=p1-interval-lengths width=1.0}
$[0, 1]$ aralığında düzgün seçilen bir nokta için $[0.1, 0.3] \cup [0.55, 0.6] \cup [0.8, 0.95]$ olayının olasılığı $0.2 + 0.05 + 0.15 = 0.4$'tür. Bu, üç aralığın toplam uzunluğudur.
:::

## Tanım ve varlık teoremi

$\Omega = [0, 1]$ alıyoruz. σ-cebir olarak, @sec:ps-axioms içindeki gibi, $[0, 1]$ aralığının alt aralıklarının ürettiği σ-cebir olan Borel kümelerinin $\mathcal{B}([0, 1])$ σ-cebirini alıyoruz.

::: definition def:uniform-interval (Aralık üzerinde düzgün olasılık)
$[0, 1]$ üzerindeki **düzgün olasılık** (uniform probability), $([0, 1], \mathcal{B}([0, 1]))$ üzerinde şu koşulu sağlayan bir $\mathbb{P}$ olasılık ölçüsüdür:
$$ \mathbb{P}([c, d]) = d - c \quad \text{şu değerlerin her biri için: } 0 \le c \le d \le 1 . $$
Bu olasılıkla seçilen bir $\omega$ noktasına $[0, 1]$ aralığında düzgün seçilmiş nokta denir.
:::

::: lean def:uniform-interval
:::

Tanım, henüz kurmadığımız bir şeyi ister. Yalnızca aralıkların üzerindeki değerleri belirler ve bir Borel kümesi, aralıkların bir birleşiminden çok daha karmaşık olabilir. Böyle bir ölçü var mıdır ve tek midir? İki sorunun cevabı da evettir.

::: theorem thm:uniform-interval-exists (Düzgün olasılığın varlığı)
$0 \le c \le d \le 1$ olan her $c, d$ için $\mathbb{P}([c, d]) = d - c$ koşulunu sağlayan, $([0, 1], \mathcal{B}([0, 1]))$ üzerinde tek bir $\mathbb{P}$ olasılık ölçüsü vardır.
:::

::: lean thm:uniform-interval-exists
:::

Bu teoremi burada ispatlamıyoruz. İspat, ölçü teorisinin araçlarını gerektirir ve N6 analiz dersi onu tam olarak verir. İspat, bir kümenin uzunluğunu sayılabilir çoklukta aralıkla yapılan örtülerden kurar ve bu uzunluğun Borel kümeleri üzerinde sayılabilir toplamsal olduğunu gösterir. Fikir 1902'de Henri Lebesgue'e dayanır [@lebesgue1902]. Bu ciltte teoremi, birçok olasılık kitabının ilk bölümlerinde yaptığı gibi bir olgu olarak kullanırız [@billingsley1995; @grimmett2020].

Aynısı $a < b$ olan her $[a, b]$ aralığı için de geçerlidir: $[a, b]$ üzerindeki düzgün olasılık, $[c, d] \subseteq [a, b]$ aralığına $(d - c)/(b - a)$ olasılığını verir. Düzlemde, birim kare üzerindeki düzgün olasılık her dikdörtgene alanını verir ve bu, @sec:ps-beyond-finite kısmındaki dart modelidir.

## Sonuçlar

@sec:ps-rules ve @sec:ps-continuity içindeki bütün kurallar düzgün olasılık için geçerlidir, çünkü o bir olasılık ölçüsüdür. Bu kurallar, aralık olmayan birçok kümenin değerini verir.

::: proposition prop:ps-uniform-consequences (Noktalar ve sayılabilir kümeler)
$\mathbb{P}$, $[0, 1]$ üzerindeki düzgün olasılık olsun.

1. Her $x \in [0, 1]$ için $\mathbb{P}(\{x\}) = 0$.
2. $0 \le c \le d \le 1$ için $(c, d)$, $[c, d)$, $(c, d]$ ve $[c, d]$ aralıklarının hepsinin olasılığı $d - c$'dir.
3. Her sayılabilir $C \subseteq [0, 1]$ kümesi için $\mathbb{P}(C) = 0$. Özellikle $\mathbb{P}(\mathbb{Q} \cap [0, 1]) = 0$.
4. Sonlu ya da sayılabilir sonsuz sayıda ikişerli ayrık aralığın birleşiminin olasılığı, uzunluklarının toplamıdır.
:::

::: proof
1. $\{x\} = [x, x]$, bu yüzden $\mathbb{P}(\{x\}) = x - x = 0$.
2. Örneğin $c < d$ için $[c, d] = (c, d) \cup \{c\} \cup \{d\}$ ayrık bir birleşimdir. 1. madde ve sonlu toplamsallıkla $\mathbb{P}((c, d)) = \mathbb{P}([c, d]) = d - c$ olur. Yarı açık aralıklar da aynı biçimde çıkar.
3. $C = \{x_1, x_2, \ldots\}$ kümesini tekrarsız listeleyin. O zaman $C$, $\{x_k\}$ kümelerinin ayrık birleşimidir ve sayılabilir toplamsallık $\mathbb{P}(C) = \sum_k 0 = 0$ verir. $[0, 1]$ içindeki rasyonel sayılar sayılabilir bir küme oluşturur.
4. Bu, 2. maddenin değerleriyle sayılabilir toplamsallıktır.
:::

::: lean prop:ps-uniform-consequences
:::

Üçüncü madde ilk bakışta şaşırtıcıdır. Rasyonel sayılar $[0, 1]$ içinde her yerdedir: her aralık, ne kadar kısa olursa olsun, birini içerir. Yine de düzgün seçilen bir nokta $0$ olasılıkla rasyoneldir. İrrasyonel sayıların olasılığı $1$'dir.

::: example ex:ps-decimal-digits (Ondalık basamaklar)
$[0, 1)$ aralığında düzgün seçilen bir $\omega$ noktasını ondalık olarak yazın: $\omega = 0.d_1 d_2 d_3 \ldots$. “$d_1 = 7$” olayı $[0.7, 0.8)$ aralığıdır ve olasılığı $0.1$'dir. “$d_1 = 7$ ve $d_2 = 3$” olayı $[0.73, 0.74)$ aralığıdır ve olasılığı $0.01$'dir. Genel olarak, verilen $n$ basamaklık her bloğun olasılığı $10^{-n}$'dir. Yani basamaklar, on yüzlü hilesiz bir zarın atışları gibi davranır.

Şimdi $F_n$, “ilk $n$ basamağın arasında 7 yok” olayı olsun. Bu olay, uzunlukları $10^{-n}$ olan $9^n$ ayrık aralığın birleşimidir, bu yüzden $\mathbb{P}(F_n) = (9/10)^n$. $F_n$ olayları, “bütün basamakların arasında 7 yok” olayına doğru azalır. Yukarıdan süreklilikle bu olayın olasılığı $\lim (9/10)^n = 0$'dır. Yani düzgün seçilen bir noktanın ondalık gösteriminde $1$ olasılıkla bir 7 vardır.
:::

Örnek olmayan bir durum: $\mathbb{R}$'nin tamamı üzerinde düzgün bir olasılık yoktur. $\mathbb{P}$'nin, $\mathbb{R}$'nin Borel kümeleri üzerinde bir olasılık olduğunu ve $n \in \mathbb{Z}$ için bütün $[n, n + 1)$ aralıklarına aynı $c$ olasılığını verdiğini varsayın. Sayılabilir çoklukta olan bu aralıklar ayrıktır ve birleşimleri $\mathbb{R}$'dir, bu yüzden $1 = \sum_{n \in \mathbb{Z}} c$ olur. Bu toplam $0$ ya da $\infty$'dur. Bu, @sec:ps-discrete kısmında $\mathbb{N}$ için yaptığımız akıl yürütmenin bir tekrarıdır.

## Buffon'un iğnesi

1777'de Georges-Louis Leclerc, Buffon Kontu, bir iğne hakkında bir soru sordu [@buffon1777]. Bir zeminde, aralarındaki uzaklık $d$ olan paralel doğrular var. Uzunluğu $\ell \le d$ olan bir iğne zemine rastgele düşüyor. İğnenin bir doğruyu kesme şansı nedir? @fig:ps-buffon (a) bazı iğneleri gösteriyor. Vurgu renginde olan iğneler bir doğruyu keser.

::: figure fig:ps-buffon {fig=p1-geometric-probability width=1.0}
$d = 2$ ve $\ell = 1$ için Buffon'un iğnesi. (a) Aralarındaki uzaklık $d$ olan doğrulara bırakılan iğneler. Vurgu renginde olan iğneler bir doğruyu keser. (b) Bir iğne, $[0, \frac{\pi}{2}] \times [0, \frac{d}{2}]$ dikdörtgeninin bir $(\theta, x)$ noktası olarak gösterilir. İğne ancak ve ancak nokta $x = \frac{\ell}{2} \sin\theta$ eğrisinin altındaki boyalı bölgedeyse bir doğruyu keser.
:::

Modeli, çözümlü bir örnekteki gibi üç adımda kurarız.

Adım 1: örnek uzay. İki sayı, iğnenin doğrulara göre konumunu belirler. Birincisi, iğnenin merkezinin en yakın doğruya olan $x$ uzaklığıdır ve $0 \le x \le \frac{d}{2}$. İkincisi, iğne ile doğrular arasındaki dar $\theta$ açısıdır ve $0 \le \theta \le \frac{\pi}{2}$. Yani $\Omega = [0, \frac{\pi}{2}] \times [0, \frac{d}{2}]$.

Adım 2: olasılık. “Rastgele”, hiçbir konumun ve hiçbir yönün üstün tutulmadığı anlamına gelir. Bu yüzden $\Omega$ dikdörtgeni üzerinde düzgün olasılığı alırız: bir bölgenin olasılığı, alanının $\Omega$'nın alanı olan $\frac{\pi d}{4}$'e bölümüdür.

Adım 3: olay. İğnenin en yakın doğru tarafındaki yarısı, doğrulara dik doğrultuda ölçüldüğünde merkezinden $\frac{\ell}{2} \sin\theta$ uzaklığa ulaşır. Yani iğne ancak ve ancak $x \le \frac{\ell}{2} \sin\theta$ ise doğruyu keser. Bu, @fig:ps-buffon (b) içindeki boyalı bölgedir.

Bölgenin alanı, analiz dersindeki integralle $\int_0^{\pi/2} \frac{\ell}{2} \sin\theta \, d\theta = \frac{\ell}{2}$ olur. Böylece bir doğruyu kesme şansı şudur:
$$ \frac{\ell / 2}{\pi d / 4} = \frac{2 \ell}{\pi d} . $$
@exr:ps-buffon ile her adımı kontrol edebilirsiniz. $\ell = 1$ ve $d = 2$ için bu şans $\frac{1}{\pi} \approx 0.318$'dir. Formülde $\pi$ vardır, bu yüzden kesmelerin sayısı $\pi$ için bir kestirim verir: $n$ iğneden $h$ tanesi keserse $\frac{h}{n} \approx \frac{2\ell}{\pi d}$ ve $\pi \approx \frac{2 \ell n}{d h}$ olur.

::: algorithm alg:buffon (Simülasyonla Buffon'un iğnesi)
1. girdi: bir $n$ sayısı, bir $\ell$ uzunluğu ve bir $d \ge \ell$ uzaklığı
2. $h = 0$ olsun
3. $n$ kez tekrarlayın
4. | $[0, d/2]$ aralığında düzgün bir $x$ ve $[0, \pi/2]$ aralığında düzgün bir $\theta$ açısı çekin
5. | $x \le \frac{\ell}{2} \sin\theta$ ise $h = h + 1$ olsun
6. $\pi$ için $2 \ell n / (d h)$ kestirimini döndürün
:::

::: lean alg:buffon
:::

Aşağıdaki Go fonksiyonu @alg:buffon içindeki döngüyü çalıştırır. Açıyı çekmek için $\pi$'yi kullanmaz: nokta çeyrek diske düşene kadar birim kareden nokta çeker ve düşen noktanın açısı düzgündür. Böylece program, yalnızca iğneleri kullanan dürüst bir $\pi$ kestirimi verir.

```go file=examples/P1/buffon/buffon.go region=drop
for i := 0; i < n; i++ {
    x := d / 2 * rng.Float64() // distance of the centre to the nearest line
    s := Direction(rng)        // sine of the angle with the lines
    if Crosses(x, s, l) {
        hits++
    }
}
```

$\ell = 1$, $d = 2$ ve sabit bir tohumla program şu sayımları verir.

| iğne sayısı $n$ | kesen iğne sayısı $h$ | $\pi$ kestirimi |
| --- | --- | --- |
| 100 | 38 | 2.6316 |
| 1000 | 335 | 2.9851 |
| 10000 | 3200 | 3.1250 |
| 100000 | 31909 | 3.1339 |
| 1000000 | 318748 | 3.1373 |

Kestirimler $\pi = 3.14159\ldots$ değerine yaklaşır ama yavaş yaklaşır. Bir milyon iğne yalnızca iki doğru ondalık basamak verir. Bölüm 11 nedenini açıklar: böyle bir kestirimin hatası $1/\sqrt{n}$ gibi küçülür.

::: pitfall pit:ps-uniform-which (Hangi koordinatlarda düzgün?)
“Rastgele” ifadesi hangi niceliğin düzgün olduğunu söylemelidir. Buffon'un modelinde $\theta$ açısı düzgündür. Bunun yerine $\sin\theta$'yı $[0, 1]$ aralığında düzgün alsaydık başka bir model ve başka bir cevap elde ederdik: kesme şansı $\frac{2\ell}{\pi d}$ değil, $\frac{\ell}{2d}$ olurdu. Hangi modelin gerçek bir iğneye uyduğunu yalnızca bir deney söyleyebilir ve gerçek bir iğne için düzgün açı uyar.
:::

::: check chk:ps-uniform-interval
1. $[0, 1]$ aralığında düzgün seçilen bir nokta için $[0, \frac13] \cup (\frac12, \frac34)$ kümesinin olasılığını ve ilk ondalık basamağı tek sayı olan noktalar kümesinin olasılığını bulun.
2. Bir nokta $[2, 6]$ aralığında düzgün seçiliyor. Noktanın $[3, 3.5] \cup \{5\}$ kümesinde olma olasılığını bulun.
3. $\ell = d$ olan Buffon modelinde kesme şansı nedir? $\frac12$'den büyük mü, küçük mü?
:::
