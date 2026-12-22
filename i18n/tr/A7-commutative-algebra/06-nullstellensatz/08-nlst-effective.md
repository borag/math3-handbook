---
title: "Efektif biçimler"
source: content/A7-commutative-algebra/06-nullstellensatz/08-nlst-effective.md
source_hash: "e7c93190"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $1 = g_1 f_1 + \dots + g_m f_m$ sertifikasını hesaplamak için $g_i$'lerin dereceleri için bir sınıra ihtiyacımız vardır.

## Sınırlı derecede doğrusal cebir

$N$'yi sabit tutun ve toplam derecesi en çok $N$ olan $g_i$'ler arayın. $n$ değişkenli, derecesi en çok $N$ olan tek terimlilerin sayısı $\binom{n + N}{n}$'dir. Demek ki $m\binom{n + N}{n}$ bilinmeyen katsayı vardır ve @eq:nlst-certificate, her tek terimli için bir doğrusal denklemdir.

Gauss yok etmesi $k$ üzerinde de $\overline{k}$ üzerinde de aynı cevabı verir. Demek ki $k$ yerine $\overline{k}$ konduğunda en küçük $N$ değişmez. Bu, @cor:nlst-any-field sonucunun 3. maddesini yeniden ispatlar.

Bir $N$ sınırı önceden biliniyorsa, bir doğrusal sistem, polinomların $\overline{k}$ üzerinde ortak bir sıfırı olup olmadığına karar verir.

## İki sınır

$f_1, \dots, f_m \in k[x_1, \dots, x_n]$ polinomlarının toplam dereceleri en çok $d$ olsun ve $\overline{k}^n$ içinde ortak sıfırları olmasın. Hermann 1926'da şu koşulu sağlayan bir sertifikanın var olduğunu ispatladı:
$$ \deg(g_i f_i) \leq 2 (2d)^{2^{n-1}} \quad \text{şu değerlerin her biri için: } i $$ {#eq:nlst-hermann}
[@hermann1926]. Sınır $n$'ye göre çift üsteldir. Kollár 1988'de, $n \geq 2$ için her zaman şu koşulu sağlayan bir sertifikanın var olduğunu ispatladı:
$$ \deg(g_i f_i) \leq \max(3, d)^n $$ {#eq:nlst-kollar}
[@kollar1988]. İki sınırı da [@krickpardosombra2001] kaynağının giriş kısmının aktardığı biçimde ifade ediyoruz ve ispatlamıyoruz. $n = 3$ ve $d = 3$ için birinci sınır $2 \cdot 6^4 = 2592$, ikincisi ise $27$'dir.

Kollár'ın sınırı $n \geq 2$ gerektirir. $\mathbb{Q}$ üzerinde her $1 = g_1 x^4 + g_2 (x - 1)^4$ sertifikası için $\deg(g_1 x^4) \geq 7$'dir. Gerçekten de türev, $(x - 1)^3$'ün, sıfır olmayan $4g_1 + x g_1'$ polinomunu böldüğünü gösterir, dolayısıyla $\deg g_1 \geq 3$ olur.

## Büyük dereceler gerektiren bir sistem

Hiçbir sınır Kollár'ınkinden çok daha küçük olamaz. İki değişken için bunu elle ispatlayabiliriz.

::: example ex:nlst-degree (Derecesi $d^2$ olan bir sertifika)
$d \geq 2$ olsun ve herhangi bir $k$ cismi için $k[x, y]$ içinde
$$ f_1 = x^d , \qquad f_2 = 1 - x y^{d-1} $$
olsun. Bir ortak sıfırda $x = 0$ olurdu, o zaman da $f_2 = 1$ olurdu. Demek ki ortak sıfır yoktur. $u = x y^{d-1}$ ile $1 = u^d + (1 - u)(1 + u + \dots + u^{d-1})$ olur; bu, şu sertifikadır:
$$ 1 = y^{d(d-1)} \cdot f_1 + (1 + u + \dots + u^{d-1}) \cdot f_2 . $$
Burada $\deg g_1 = \deg g_2 = d(d-1)$ ve $\deg(g_1 f_1) = d^2$ olur.

Hiçbir sertifikada $g_1$'in derecesi daha küçük değildir. $1 = g_1 f_1 + g_2 f_2$ olsun ve bir $t$ değişkeniyle $x = t^{d-1}$ ve $y = 1/t$ koyun. O zaman $x y^{d-1} = 1$, dolayısıyla $f_2$'nin değeri $0$ olur ve şu elde edilir:
$$ g_1(t^{d-1}, 1/t) \cdot t^{d(d-1)} = 1 . $$
Demek ki $g_1(t^{d-1}, 1/t)$ içinde $t^{-d(d-1)}$ terimi geçer. Bir $x^i y^j$ tek terimlisi $t^{(d-1)i - j}$ olur. Demek ki $g_1$'in bir tek terimlisi için $(d - 1)i - j = -d(d-1)$, dolayısıyla $j \geq d(d-1)$ olur. Bu, $\deg g_1 \geq d^2 - d$ ve $\deg(g_1 f_1) \geq d^2$ olduğunu ispatlar. $d \geq 3$ için bu tam olarak Kollár'ın sınırıdır.
:::

$(t^{d-1}, 1/t)$ noktaları $f_2 = 0$ eğrisi boyunca ilerler ve orada $t$, $0$'a yakınsarken $f_1 = t^{d(d-1)}$ de $0$'a yakınsar. Demek ki iki eğri yalnızca sonsuzda kesişir ve $g_1$, $f_1$'in küçük değerini karşılayacak kadar hızlı büyümek zorundadır. $n$ değişkende aynı fikir, $n = 3$ için @exr:nlst-degree-three alıştırmasındaki gibi, derecesi $d$ olan ve $\deg(g_1 f_1) \geq d^n$ gerektiren sistemler verir. [@krickpardosombra2001] kaynağının aktardığına göre bu türden örnekler Masser ve Philippon'undur.

`examples/A7/nullstellensatz` içindeki testler bunu doğrular. $d = 2$ için $N = 1$ ile sertifika yoktur, $N = 2$ ile vardır. $d = 3$ için en küçük $N$, $6$'dır.

Sınırlı arama yavaştır. Bölüm 13, sertifikaları $(f_1, \dots, f_m)$'nin bir Gröbner tabanıyla hesaplar; bu taban ancak ve ancak ideal halkanın tamamı ise sıfırdan farklı bir sabit içerir. @lem:nlst-rabinowitsch ile birlikte, bir polinomun bir idealin radikalinde olup olmadığına da karar verir.

@fig:nlst-map, bölümün sonuçlarının birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:nlst-map {fig=a7-nlst-map width=0.95}
Bölümün ana sonuçları. Bir kutudan ötekine giden ok, birinci sonucun ikinciyi ispatlamak için kullanıldığı anlamına gelir. Vurgu rengi, ikinci ve üçüncü sütunlardaki bütün sonuçların kullandığı Zariski lemmasını işaretler. Noether normalleştirmesi onsuz ispatlanır.
:::

::: check chk:nlst-effective
1. $m = 2$, $n = 2$ ve $N = 6$ için bir sertifika aramasında kaç bilinmeyen katsayı vardır?
2. @ex:nlst-degree örneğinin sertifikasını $d = 2$ için açık olarak yazın ve kontrol edin.
3. $f_1, f_2 \in \mathbb{Q}[x]$, tek değişkenli, sabit olmayan ve ortak karmaşık kökü bulunmayan polinomlar olsun. Kalanlı bölmeyle, $\deg g_1 < \deg f_2$ ve $\deg g_2 < \deg f_1$ olan bir sertifikanın var olduğunu gösterin.
:::
