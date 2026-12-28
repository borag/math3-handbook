---
title: Razborov ve Rudich teoremi
source: content/D14-computational-complexity/09-barriers/05-barr-razborov-rudich.md
source_hash: "7c5b2759"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğal bir özellik bir testtir: birçok rastgele fonksiyonu kabul eder ve hiçbir kolay fonksiyonu kabul etmez. Ama hiçbir hızlı testin rastgele fonksiyonlardan ayırt edemediği kolay fonksiyonlar olabilir. O zaman hiçbir doğal özellik yararlı değildir.

## Rastgele görünen fonksiyonlar

Anahtarlı fonksiyonlar için tek bir devre ailenin bütün fonksiyonlarını hesaplar.

::: definition def:barr-family (Devrelere karşı sözde rastgele) {lean="none: Mathlib has no Boolean circuits"}
Her $k \geq 1$ için $F_k \colon \{0, 1\}^k \times \{0, 1\}^k \to \{0, 1\}$ bir fonksiyon olsun. Bir $y \in \{0, 1\}^k$ *anahtarı* için $f_y(x) = F_k(y, x)$ olsun. $F_k$'nin büyüklüğü $k$'nin bir polinomuyla sınırlıysa $F$ ailesi *$\mathrm{P/poly}$ içindedir*.

Bir *test*, $k$ girdi düğümlü bir kâhin için kapıları olabilen, girdisiz bir $C$ devresidir. Böyle bir kapı $k + 1$ kapı olarak sayılır. Her kâhin kapısı $k$ değişkenli $g$ fonksiyonunu uygularsa devrenin değeri için $C^g$ yazarız. $\varepsilon > 0$ olsun. Bütün büyük $k$'ler ve büyüklüğü en çok $2^{k^\varepsilon}$ olan bütün $C$ testleri için aşağıdaki eşitsizlik geçerliyse aileye, büyüklüğü $2^{k^\varepsilon}$ olan [[pseudorandom-circuit-family|**devrelere karşı sözde rastgele fonksiyon ailesi**]] (pseudorandom function family against circuits) denir:
$$ \left| \Pr_y [ C^{f_y} = 1 ] - \Pr_g [ C^g = 1 ] \right| < 2^{-k^\varepsilon} . $$ {#eq:barr-gap}
Burada $y$, $\{0, 1\}^k$ içinde, $g$ ise $k$ değişkenli bütün fonksiyonlar arasında düzgün dağılır.
:::

$2^{2^k}$ fonksiyon arasında yalnızca $2^k$ tane $f_y$ fonksiyonu vardır. Büyüklüğü için bir sınır olmayan bir test onları uzun bir listeyle tanır. Demek ki sınır gereklidir.

O. Goldreich, S. Goldwasser ve S. Micali, sözde rastgele herhangi bir üreteçten sözde rastgele fonksiyonlar kurar [@goldreichgoldwassermicali1986]. Kuruluş ve ispatı kriptografi üzerine olan cilttedir (C9). Aynı ispatla, büyüklüğü $2^{k^{\varepsilon}}$ olan devreler için zor olan bir üreteç, belki daha küçük bir $\varepsilon$ ile, @def:barr-family içindeki gibi bir aile verir. Aileyi yalnızca bir varsayım olarak kullanırız. Bu güçlü bir varsayımdır: $\mathrm{NP} \not\subseteq \mathrm{P/poly}$ olmasını gerektirir. Bunu görmek için, $k \geq 3$ olmak üzere $2k$ tane $x_i$ kelimesini sabitleyin. $F_k$'nin devresi girdinin bir parçasıysa “bütün $i$'ler için $f_y(x_i) = b_i$ değerlerini veren bir $y$ anahtarı var mı?” sorusu $\mathrm{NP}$ içindedir. $\mathrm{NP}$ için küçük devrelerle, $b_i$ değerlerini soran ve bu soruyu cevaplayan küçük bir test vardır. Bu test her $f_y$'yi kabul eder. Rastgele bir fonksiyonu en çok $2^k \cdot 2^{-2k} = 2^{-k}$ olasılıkla kabul eder.

::: example ex:barr-toy (Sekiz fonksiyonluk bir aile)
$k = 3$ için $f_y(x) = (x_1 \oplus y_1)(x_2 \oplus y_2) \oplus x_3 \oplus y_3$ olsun. Bu sekiz fonksiyon farklıdır ve her birine iki kapı yeter. Test olarak @ex:barr-small içindeki “$f$'nin büyüklüğü $2$'den büyüktür” özelliğini alın. Bu test rastgele bir fonksiyonu $\frac{13}{32}$ olasılıkla kabul eder ve hiçbir $f_y$'yi kabul etmez, dolayısıyla fark $\frac{13}{32}$'dir (@fig:barr-distinguish).
:::

::: figure fig:barr-distinguish {fig=d14-barr-distinguish width=0.9}
Üç değişkenli fonksiyonların doğruluk tabloları, her satırda bir tane. Solda sekiz rastgele fonksiyon. Sağda @ex:barr-toy içindeki sekiz $f_y$ fonksiyonu. Bir işaret, “iki kapıdan büyük” testinin kabul ettiğini gösterir.
:::

Program iki olasılığı hesaplar. Bir `Table`, üç değişkenli bir fonksiyonun sekiz değerini bir sayının bitleri olarak tutar. `keyed` fonksiyonu, numarası `key` olan anahtar için $f_y$'nin tablosunu döndürür.

```go file=examples/D14/barriers/distinguish.go region=gap
// Gap returns how often the test accepts a random function of three variables, and how often it
// accepts the function of a random key with k letters.
func Gap(test func(Table) bool, k int, keyed func(key int) Table) (random, family float64) {
    for f := range 256 {
        if test(Table(f)) {
            random += 1.0 / 256
        }
    }
    for y := range 1 << k {
        if test(keyed(y)) {
            family += 1 / float64(int(1)<<k)
        }
    }
    return random, family
}
```

## Teorem

::: theorem thm:barr-razborov-rudich (Razborov ve Rudich) {lean="none: Mathlib has no Boolean circuits"}
Bir $\varepsilon > 0$ için, $\mathrm{P/poly}$ içinde, büyüklüğü $2^{k^\varepsilon}$ olan devrelere karşı sözde rastgele bir aile olduğunu varsayalım. O zaman hiçbir doğal özellik $\mathrm{P/poly}$'ye karşı yararlı değildir.
:::

Doğal bir özellik doğruluk tablosunun tamamını okur. $k$ değişkenli fonksiyonlar için bu $2^{O(k)}$ zaman alır, oysa bir testin büyüklüğü yalnızca $2^{k^\varepsilon}$ olabilir. Bu yüzden fonksiyonları, $2^{O(m)}$'ye izin verilecek kadar az sayıda $m$ değişkene keseriz. Ama $m$, $k$'nin bir kuvveti olarak kalır, dolayısıyla $k$'ye göre polinom olan bir büyüklük $m$'ye göre de polinomdur.

::: proof
Daha küçük bir $\varepsilon$ daha zayıf bir koşul verir, bu yüzden $\varepsilon \leq 1$ olsun. $\mathcal{P}$'nin doğal ve $\mathrm{P/poly}$'ye karşı yararlı olduğunu varsayalım.

*Kesme.* $k \geq 1$ için $m = \lceil k^{\varepsilon/2} \rceil$ olsun, dolayısıyla $m \leq k \leq m^{2/\varepsilon}$ olur. $k$ değişkenli bir $g$ fonksiyonu, $m$ değişkenli $g'(z) = g(z \, 0^{k-m})$ fonksiyonunu verir. $g$ düzgün dağılıyorsa $g'$ de düzgün dağılır, çünkü değerleri $g$'nin $2^m$ farklı değeridir.

*Test.* $C^g$, $2^m$ kâhin kapısıyla $g'$ fonksiyonunun tablosunu hesaplasın ve sonra $g' \in \mathcal{P}_m$ olup olmadığına karar versin. Kâhin kapıları $2^m (k + 1)$ kapı olarak sayılır. Koşul 1 ve @thm:ckts-from-machines, karar için $2^{O(m)}$ büyüklüğünde bir devre verir. $k \leq m^{2/\varepsilon}$ olduğundan, bütün büyük $k$'ler için $C$'nin en çok $2^{am}$ kapısı olacak şekilde bir $a$ sabiti vardır. Ayrıca bütün büyük $k$'ler için $a m \leq a (k^{\varepsilon/2} + 1) \leq k^\varepsilon$ olur. Demek ki $C$ izin verilen bir testtir.

*Rastgele fonksiyonlar.* Koşul 2 gereğince bütün büyük $k$'ler için $\Pr_g[C^g = 1] \geq 2^{-cm}$ olur.

*Ailenin fonksiyonları.* Bütün büyük $k$'ler için $F_k$'nin büyüklüğü en çok $k^b$ olsun. $y$ anahtarını ve $0^{k-m}$ harflerini bu devreye sabitler olarak koyun. Bunun kapı olarak maliyeti yoktur. Demek ki her $y$ anahtarı için $f_y'$ fonksiyonunun büyüklüğü en çok $k^b \leq m^{2b/\varepsilon}$ olur. Üssü en az $2b/\varepsilon$ olan Koşul 3 gereğince, $k$ büyükse hiçbir $f_y'$ fonksiyonu $\mathcal{P}_m$ içinde değildir. Demek ki $\Pr_y[C^{f_y} = 1] = 0$ olur.

@eq:barr-gap içindeki fark en az $2^{-cm}$'dir. Büyük $k$ için $c m \leq k^\varepsilon$ olur, dolayısıyla fark en az $2^{-k^\varepsilon}$'dir. Bu bir çelişkidir.
:::

Razborov ve Rudich sözde rastgele bir üreteçten başlar ve fonksiyon ailesini ispatlarının içinde kurar [@razborovrudich1997]. Biz aileyi varsayım olarak alıyoruz.

İspat yalnızca bir büyük $k$'ye ihtiyaç duyar. Her $m$ için $\lceil k^{\varepsilon/2} \rceil = m$ olan bir $k$ vardır. Demek ki bir özellik yalnızca sonsuz çoklukta $n$ için yararlıysa da teorem doğru kalır.

::: pitfall pit:barr-natural (Teoremin söylemediği)
Teorem, alt sınırların yanlış olduğunu ya da ispatlanamayacağını söylemez. Yukarıda gördüğümüz gibi, varsayımı altında $\mathrm{NP} \not\subseteq \mathrm{P/poly}$ bile doğrudur. Teorem, her polinomun üzerindeki bir sınırın ispatının koşullardan birinden kaçınması gerektiğini söyler: özelliği seyrektir ya da tablodan karar verilmesi zordur.
:::

Varsayımın kendisi de, aileyi tanıma görevi için bir alt sınırdır. Demek ki güçlü bir alt sınır, doğruysa, başkalarını ispatlamanın bir yolunu kapatır.

::: check chk:barr-razborov-rudich
1. İspat neden $m = k$ almaz? Hangi adım geçersiz kalır?
2. “Yararlı” koşulu neden yalnızca bir üsten değil, her üsten söz etmelidir?
3. $\varepsilon = \frac12$ ve $k = 10^8$ olsun. $m$'yi hesaplayın ve $2^m$ ile $2^{k^\varepsilon}$ sayılarını karşılaştırın.
:::
