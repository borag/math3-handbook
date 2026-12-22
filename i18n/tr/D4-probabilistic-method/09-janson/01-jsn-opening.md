---
title: "Üçgen bulunmaması olasılığı"
source: content/D4-probabilistic-method/09-janson/01-jsn-opening.md
source_hash: "0fb07a05"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$, $G(n, p)$'nin üçgenlerinin sayısı olsun. $\binom{n}{3}$ üçlünün her biri $p^3$ olasılıkla bir üçgen oluşturur, dolayısıyla $\mathbb{E} X = \binom{n}{3} p^3$'tür. $p = c/n$'de sayım dağılımda, beklenen değeri $c^3/6$ olan Poisson dağılımına yakınsar ve $\mathbb{P}(X = 0) \to e^{-c^3/6}$ olur (@prop:gnp-cycles-poisson). Bu bölüm aynı soruyu bütün $p$'ler için, her $n$ için geçerli olan sınırlarla sorar.

## $B_i \subseteq R$ biçimindeki olaylar

Üçgenler genel bir ortamın bir örneğidir. Rastgele bir $R$ kümesi, sonlu bir kümenin her noktasını bağımsız olarak alır ve her olay, sabit bir kümenin $R$'nin içinde olmasını ister.

::: definition def:jsn-setting (Janson'ın ortamı)
$\Omega$ sonlu bir küme ve her $x \in \Omega$ için $p_x \in [0, 1]$ olsun. $R$, her $x$'i $p_x$ olasılıkla, birbirinden bağımsız olarak içeren, $\Omega$'nın rastgele alt kümesi olsun. $m \ge 0$ olmak üzere $B_1, \dots, B_m$, $\Omega$'nın alt kümeleri ve $A_i$, $B_i \subseteq R$ olayı olsun. $i \ne j$ için, $B_i \cap B_j \ne \emptyset$ olduğunda $i \sim j$ yazın. Şunları koyun:
$$ \mu = \sum_{i=1}^{m} \mathbb{P}(A_i) , \qquad \Delta = \sum_{(i, j) : \, i \sim j} \mathbb{P}(A_i \cap A_j) , $$ {#eq:jsn-mu-delta}
burada $\Delta$, sıralı ikililer üzerinden alınan bir toplamdır.
:::

::: lean def:jsn-setting
:::

Burada $\mathbb{P}(A_i) = \prod_{x \in B_i} p_x$ ve $\mathbb{P}(A_i \cap A_j) = \prod_{x \in B_i \cup B_j} p_x$'tir. $B_i$ kümelerinin birbirinden farklı olması gerekmez ve $B_i = \emptyset$, olasılığı $1$ olan bir olay verir. $i \ne j$ ve $i \not\sim j$ ise $A_i$ ve $A_j$ ayrık nokta kümelerine bağlıdır, dolayısıyla bağımsızdır. Demek ki $\sim$ bağıntısı @def:smm-delta tanımında kullanılabilir ve $\mu$ ile $\Delta$, Bölüm 3'ün toplamlarıdır. Gerçekleşen olayların sayısı olan $X = \sum_i \mathbf{1}_{A_i}$'nin beklenen değeri $\mu$'dür.

Her $A_i$ artan bir olaydır: $R$, $B_i$'yi içeriyorsa onu kapsayan her küme de $B_i$'yi içerir. Bölüm 8'in diliyle $A_i$, $\Omega$'nın $B_i$'yi içeren alt kümelerinin yukarı kümesidir (@def:corr-up-set). Hiçbir $A_i$'nin gerçekleşmemesi olayı $\bigcap_i A_i^c$, yani $X = 0$ olayıdır.

::: example ex:jsn-triangles (G(n, p)'nin üçgenleri)
$n \ge 3$ olmak üzere $\Omega$, $K_n$'nin köşelerinin $\binom{n}{2}$ ikilisinin kümesi ve her $p_x = p$ olsun; böylece $R$, $G(n, p)$'nin ayrıt kümesidir. Köşelerden oluşan her $T$ üçlüsü için $B_T$, $T$'nin üç ikilisinin kümesi olsun. O zaman $A_T$, $T$'nin bir üçgen oluşturması olayıdır ve $\mu = \binom{n}{3} p^3$'tür. İki üçlü için $T \sim T'$ olması, ortak bir ikilileri olması, yani $\lvert T \cap T' \rvert = 2$ olması demektir. Bir üçlünün $3(n - 3)$ başka üçlüyle ortak bir ikilisi vardır ve iki üçgenin birleşiminin $5$ ayrıtı vardır. Dolayısıyla
$$ \Delta = 3 (n - 3) \binom{n}{3} p^5 = 3 (n - 3) p^2 \mu . $$ {#eq:jsn-triangle-delta}
:::

Yalnız bir ortak köşesi olan iki üçlü bağımsız olaylar verir, çünkü ortak bir ikilileri yoktur. @fig:jsn-pairs bu iki tür üçgen çiftini gösteriyor. $n = 6$ için $20$ üçlü ve farklı üçlülerden oluşan $380$ sıralı çift vardır: $180$ çiftin ortak bir ayrıtı, $180$ çiftin ortak tek bir köşesi vardır ve $20$ çift ayrıktır.

::: figure fig:jsn-pairs {fig=d4-jsn-pairs width=1}
$K_n$ içindeki iki tür üçgen çifti. (a) $123$ ve $234$ üçgenlerinin ortak ayrıtı $23$'tür. İkisi birden $p^5$ olasılıkla bulunur ve çift $\Delta$'ya katılır. (b) $123$ ve $345$ üçgenlerinin ortak köşesi $3$'tür, ama ortak ayrıtları yoktur. Bağımsızdırlar, ikisinin birden bulunması olasılığı $p^6$'dır ve çift $\Delta$'ya katılmaz.
:::

## Harris eşitsizliğinden bir alt sınır

$A_i^c$ olayları azalandır, dolayısıyla Harris eşitsizliği, kesişimlerinin olasılığını alttan çarpımla sınırlar (@cor:corr-harris-product). Her $i$ için $\mathbb{P}(A_i) \le \varepsilon < 1$ olsun. $0 \le x < 1$ için $\ln(1 - x) \ge -x/(1 - x)$'tir, dolayısıyla $1 - \mathbb{P}(A_i) \ge \exp(-\mathbb{P}(A_i)/(1 - \varepsilon))$ olur. Buradan
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \ge \prod_{i=1}^{m} \big( 1 - \mathbb{P}(A_i) \big) \ge e^{-\mu / (1 - \varepsilon)} . $$ {#eq:jsn-harris}
Bütün $\mathbb{P}(A_i)$'ler küçük olduğunda alt sınır, bağımsız olaylar için geçerli değer olan $e^{-\mu}$'ye yakındır. $G(100, 0.03)$ için çarpım $(1 - 0.03^3)^{161\,700} = 0.0127$'dir ve dört basamağa kadar $e^{-\mu}$ ile aynıdır.

@eq:jsn-harris eşitsizliği bağımlılıklar üzerine hiçbir koşul gerektirmez. Bölümün geri kalanının bir üst sınıra ihtiyacı vardır. Bu sınır genel olarak $e^{-\mu}$ olamaz: $G(6, 1/2)$'de çarpım $(7/8)^{20} \approx 0.0692$, hiç üçgen bulunmamasının kesin olasılığı ise $5789/32\,768 \approx 0.177$'dir (@ex:corr-no-triangle). Üst sınır $\Delta$'yı kullanmalıdır.

## Bir programla kestirim

Bir program $\mathbb{P}(X = 0)$'ı örnekleyerek kestirebilir. Sabit bir tohumla birçok $G(n, p)$ çizgesi çeker ve hiç üçgen içermeyenleri sayar.

::: algorithm alg:jsn-triangle-free (Üçgen bulunmaması olasılığını örnekleyerek bulma)
1. rastgele üretecin tohumunu sabitleyin ve sayacı $0$ yapın
2. $T$ kez tekrarlayın: yalnızca ayrıt olan ikilileri ziyaret ederek $G(n, p)$'yi çekin; bir ayrıttan bir sonrakine kadarki ikililerin sayısı, $p$ parametreli geometrik dağılımlıdır
3. bir üçgen olup olmadığını test edin: ayrıt olan her $u < v$ ikilisi için, $u$'nun ve $v$'nin komşularını gösteren bit satırlarını karşılaştırın. Hiçbir ayrıtın ortak komşusu yoksa sayaca $1$ ekleyin
4. sayacın $T$'ye oranını döndürün
:::

Bir örneği çekmek yaklaşık $p n^2 / 2$ adım sürer ve test $\binom{n}{2}$ ikilinin hepsini ziyaret eder. $q$ kestiriminin standart hatası $\sqrt{q (1 - q)/T}$'dir. $T = 20\,000$ için bu hata en çok $0.0036$'dır.

```go file=examples/D4/janson/janson.go region=triangle-free
free := 0
for t := 0; t < trials; t++ {
    if !Random(n, p, rng).HasTriangle() {
        free++
    }
}
return float64(free) / float64(trials), nil
```

@fig:jsn-opening, $n = 100$ için kestirimleri gösteriyor. Küçük $pn$ için $e^{-\mu}$ ile uyuşurlar. Daha büyük $pn$ için $e^{-\mu}$'nün üstünde kalırlar; $pn = 3$'te onun yaklaşık $1.5$ katıdırlar. Orada $\mu = 4.37$'dir ve $\Delta = 3 \cdot 97 \cdot 0.03^2 \cdot \mu = 1.14$ artık küçük değildir.

::: check chk:jsn-opening
1. @ex:jsn-triangles örneğinde $n = 6$ ve $p = 1/2$ için $\mu$ ve $\Delta$'yı bulun.
2. Üçgenler ailesi için hangi $n$ ve $p$'lerde $\Delta \ge \mu$ olur?
3. $\Omega = \{1, 2, 3\}$, her $p_x = 1/2$, $B_1 = \{1, 2\}$ ve $B_2 = \{2, 3\}$ olsun. $\mu$, $\Delta$ ve $\mathbb{P}(A_1^c \cap A_2^c)$'yi bulun.
:::
