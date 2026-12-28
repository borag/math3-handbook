---
title: Yollar üzerinde toplamlar
source: content/D14-computational-complexity/08-quantum/05-bqpc-simulation.md
source_hash: "84d3c80d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Klasik bir makine bir kuantum devresi hakkında ne kadarını söyleyebilir? Genliklerin vektörü yazılamayacak kadar uzundur. Ama her genlik, yollar üzerinde bir toplamdır ve bir yol kısadır.

## Bir devrenin yolları

$z_0$ kelimesiyle başlayan, Hadamard kapıları ve Toffoli kapılarından oluşan bir $Q$ devresi alın. $h$, Hadamard kapılarının sayısı olsun. Bir $y \in \{0, 1\}^h$ kelimesi bir *yol*, yani bir kelime dizisi verir. Yol $z_0$ ve $+1$ işaretiyle başlar ve kapıları izler.

- Bir Toffoli kapısı kelimeleri permüte eder ve yol $z$'den $z$'nin görüntüsüne gider.
- $i$ numaralı Hadamard kapısında $a$, o andaki kelimenin kapının kübitindeki harfi olsun. Yol, $a$'nın yerine $y_i$ koyar ve işareti $(-1)^{a y_i}$ ile çarpar.

$e(y)$ yolun son kelimesi, $\sigma(y) \in \{1, -1\}$ de işareti olsun. Bir makine ikisini de $y$ ve $Q$'dan polinom zamanda bulur.

::: lemma lem:bqpc-paths (Genlikler yollar üzerinde toplamlardır) {lean="none: Mathlib has no quantum circuits"}
$Q$'nun sonunda $z$ kelimesinin genliği şudur:
$$ 2^{-h/2} \sum_{y : \, e(y) = z} \sigma(y) . $$
$q$ bir kübit olsun. Varışları aynı, yani $e(y) = e(y')$ olan ve bu varışın $q$'daki harfi $1$ olan $(y, y')$ kelime çiftlerini alın. $E$, bu çiftlerden $\sigma(y) = \sigma(y')$ olanların sayısı, $O$ da $\sigma(y) \neq \sigma(y')$ olanların sayısı olsun. Sonda $q$'nun bir ölçümü $1$'i şu olasılıkla verir:
$$ 2^{-h} (E - O) . $$ {#eq:bqpc-pairs}
:::

::: proof
Kapıların sayısı üzerinde tümevarım kullanırız. Hiç kapı yokken, varışı $z_0$ ve işareti $1$ olan tek bir yol, yani boş $y$ kelimesi vardır. Bir Toffoli kapısı genlikleri ve varışları aynı biçimde taşır. Bir Hadamard kapısı, harfi $a$ olan bir kelimeyi, $\frac{1}{\sqrt2} (-1)^{ab}$ çarpanıyla, harfleri $b = 0$ ve $b = 1$ olan iki kelimeye gönderir. Bu, $y$'de bir $b$ harfi daha olan yolların kuralıdır. Dönüşüm doğrusaldır, dolayısıyla birinci formül çıkar.

Birinci formüldeki toplamın karesi, $e(y) = e(y') = z$ olan bütün çiftler üzerinde $\sum \sigma(y) \sigma(y')$'dür. Bir çift, işaretler eşitse $1$, değilse $-1$ ekler. $q$'daki harfi $1$ olan bütün $z$'ler üzerinden toplam alırız.
:::

::: example ex:bqpc-eight-paths (Sekiz yol)
$\lvert 000 \rangle$ ile başlayın. Birinci kübite $H$, ikinci kübite $H$, ilk ikisi $1$ ise üçüncü kübiti tersine çeviren bir Toffoli kapısı ve yeniden birinci kübite $H$ uygulayın. Bir yolun harfleri $y_1, y_2, y_3$'tür. Varışı, harfleri $y_3$, $y_2$ ve $y_1 y_2$ olan kelimedir ve işareti $(-1)^{y_1 y_3}$'tür. @fig:bqpc-sum sekiz yolu gösterir. Genlikler, aşağıdaki sayıların $\frac{1}{\sqrt8}$ katıdır:
$$ 000 : 2 , \qquad 100 : 1 - 1 = 0 , \qquad 010 : 1 , \qquad 011 : 1 , \qquad 110 : 1 , \qquad 111 : -1 . $$
Şimdi birinci kübiti ölçün. $100$'e giden iki yol, işaretleri eşit iki çift ve işaretleri farklı iki çift verir. $110$'a ve $111$'e giden yolların her biri bir çift verir. Demek ki $E = 4$, $O = 2$ olur ve sonuç $\frac18 (4 - 2) = \frac14$ olasılıkla $1$'dir.
:::

::: figure fig:bqpc-sum {fig=d14-bqpc-sum width=1}
@ex:bqpc-eight-paths içindeki yollar. Her Hadamard kapısı bir yolu ikiye ayırır. Son kapıda kesikli bir çizginin çarpanı $-1$'dir. $100$'e giden iki yol birbirini götürür.
:::

## BQP, PP içindedir

$E - O$ sayısı iki sayımın farkıdır. Rastgele seçimlerinin çoğunluğuyla kabul eden bir makine böyle bir farkı bir eşikle karşılaştırabilir: $E$'nin çiftlerine her zamankinden daha çok, $O$'nun çiftlerine daha az kabul eden seçim verir.

::: theorem thm:bqpc-pp (Adleman, DeMarrais ve Huang) {lean="none: Mathlib has no classes defined by time and no quantum circuits"}
$\mathrm{BQP} \subseteq \mathrm{PP}$. Demek ki $\mathrm{BQP} \subseteq \mathrm{PSPACE}$ olur.
:::

::: proof
$A \in \mathrm{BQP}$, $Q_n$ devreleriyle verilmiş olsun. Uzunluğu $n$ olan bir $x$ girdisinde $M$ makinesi $Q_n$'yi yazar. $Q_n$'nin Hadamard kapısı yoksa $M$, başka bir kübit üzerinde bir tane ekler. Bu, çıktı kübitini değiştirmez. Böylece $h \geq 1$ olur. Şimdi $M$, $2h + 2$ para atar ve onları iki $y, y' \in \{0, 1\}^h$ kelimesi ve iki $c$ ve $d$ harfi olarak okur.

*$d = 0$ durumu.* Makine $y$ ve $y'$ yollarını $x \, 0^w \, 11$ başlangıç kelimesinden itibaren izler. $e(y) = e(y')$ ise ve bu kelimenin çıktı harfi $1$ ise, $M$ eşit işaretler için kabul eder, farklı işaretler için reddeder. Öbür bütün çiftler için $M$ ancak ve ancak $c = 1$ ise kabul eder. Demek ki $E$'nin bir çiftinin $c$ için iki kabul eden değeri vardır, $O$'nun bir çiftinin hiç yoktur ve öbür her çiftin bir tane vardır. Böylece $M$, $(y, y', c)$ kelimelerinin $2 E + (4^h - E - O) = 4^h + (E - O)$ tanesini kabul eder.

*$d = 1$ durumu.* Makine $2 \cdot 4^h$ tane $(y, y', c)$ kelimesinden tam olarak $4^h - 2^{h-1}$ tanesini kabul eder. Bunun için $y y'$'yü ikili yazılışta bir sayı olarak okur ve $c = 0$ ise ve bu sayı en az $2^{h-1}$ ise kabul eder. Burada $h \geq 1$ olması gerekir.

*Birlikte.* $4 \cdot 4^h$ kelimeden $M$, $2 \cdot 4^h + (E - O) - 2^{h-1}$ tanesini kabul eder. Bu, ancak ve ancak $E - O > 2^{h-1}$ ise yarıdan çoktur. @eq:bqpc-pairs gereğince bu, $\Pr[Q_n(x) = 1] > \frac12$ demektir. $x \in A$ ise olasılık en az $\frac23$, $x \notin A$ ise en çok $\frac13$'tür. Demek ki $x \in A$ ancak ve ancak $M$, $\frac12$'nin üstünde bir olasılıkla kabul ediyorsa geçerlidir ve $A \in \mathrm{PP}$ olur. İkinci cümle $\mathrm{PP} \subseteq \mathrm{PSPACE}$ (@prop:bppr-pp) olmasından çıkar.
:::

L. Adleman, J. DeMarrais ve M.-D. Huang bu sınırı 1997'de yayımladı [@adlemandemarrais1997]. İspat yalnızca, olasılığın ancak ve ancak $x \in A$ ise $\frac12$'nin üstünde olmasını gerektirir. Arada boşluk bulunmayan böyle devreler için teorem bir eşitliktir (@exr:bqpc-threshold).

Sınır her kâhin için de geçerlidir. Bir kapı kelimeleri permüte ediyorsa, bir yol onun içinden bir Toffoli kapısının içinden geçer gibi geçer ve $M$ görüntüyü kâhine sorabilir. Buna sonraki kısmın sonunda geri döneceğiz.

$\mathrm{PP}$ sınıfı $\mathrm{NP}$'yi içerir ve Toda teoremi (@thm:shrp-toda, @exr:shrp-pp-oracle) gereğince $\mathrm{PH} \subseteq \mathrm{P}^{\mathrm{PP}}$ olur.

::: check chk:bqpc-simulation
1. @ex:bqpc-eight-paths içinde üçüncü kübiti ölçün. $E$ ve $O$ nedir ve $1$ sonucunun olasılığı nedir?
2. Bir devrenin Hadamard kapısı yoktur ve sondaki çıktı harfi $1$'dir. @thm:bqpc-pp ispatı bir kapı eklemeden önce ve ekledikten sonra $h$, $E$ ve $O$ nedir?
3. @thm:bqpc-pp ispatı $\frac23$ ve $\frac13$ sayılarını nerede kullanır?
:::
