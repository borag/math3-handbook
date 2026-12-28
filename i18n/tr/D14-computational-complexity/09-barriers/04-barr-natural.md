---
title: Doğal ispatlar
source: content/D14-computational-complexity/09-barriers/04-barr-natural.md
source_hash: "5e868942"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Devreler için bir alt sınır tek bir $h$ fonksiyonu hakkında bir önermedir, ama ispatı genellikle daha fazlasını gösterir. $h$'nin taşıdığı ve küçük devreli hiçbir fonksiyonun taşımadığı bir özelliği adlandırır. Bu kısımda böyle özelliklere bakarız. Bir $f \colon \{0, 1\}^n \to \{0, 1\}$ fonksiyonunu *doğruluk tablosu*, yani $N = 2^n$ değerinin kelimesi olarak düşünürüz.

## Üç koşul

::: definition def:barr-natural (Doğal özellik) {lean="none: Mathlib has no Boolean circuits"}
Bir $\mathcal{P}$ *özelliği*, her $n \geq 1$ için, $n$ değişkenli Boole fonksiyonlarından oluşan bir $\mathcal{P}_n$ kümesi verir.

1. Deterministik bir makine $f$'nin doğruluk tablosundan $f \in \mathcal{P}_n$ olup olmadığına $2^{O(n)}$ zamanda karar veriyorsa $\mathcal{P}$ *yapıcıdır*. Bu, girdisinin $2^n$ uzunluğuna göre polinom zamandır.
2. Bütün büyük $n$'ler için en az $2^{-cn} \cdot 2^{2^n}$ fonksiyon $\mathcal{P}_n$ içinde olacak şekilde bir $c$ sabiti varsa $\mathcal{P}$ *büyüktür*.
3. Her $k$ için ve bütün $n \geq n_k$ için $\mathcal{P}_n$ içindeki her fonksiyonun büyüklüğü $n^k$'den büyükse $\mathcal{P}$, $\mathrm{P/poly}$'ye *karşı yararlıdır*.

1 ve 2 koşullarını sağlayan bir özellik *doğaldır*. Belli bir doğal özelliği olan bütün fonksiyonların zor olduğunu gösteren bir alt sınır ispatına [[natural-proof|**doğal ispat**]] (natural proof) denir.
:::

$\mathcal{P}$'nin yararlı olduğunu ve bütün büyük $n$'ler için $h_n \in \mathcal{P}_n$ olduğunu varsayalım. O zaman bu fonksiyonların kümesi $\mathrm{P/poly}$ içinde değildir. $\mathrm{NP}$ içindeki bir kümeyle bu, $\mathrm{P} \neq \mathrm{NP}$ verir (@cor:ckts-lower-bound). Daha zayıf devreler için “yararlı” sözcüğünün anlamı, büyüklük daha zayıf modelde alınmak üzere, aynıdır. @fig:barr-natural üç koşulu gösterir.

::: figure fig:barr-natural {fig=d14-barr-natural width=0.75}
$n$ değişkenli bütün Boole fonksiyonları. Yararlı bir $\mathcal{P}_n$ özelliği küçük devreli fonksiyonların kümesiyle kesişmez. Büyükse rastgele bir fonksiyon bu özelliği en az $2^{-cn}$ olasılıkla taşır.
:::

Tek bir $h$ fonksiyonu için olan bir özellik neden büyük olsun? Fonksiyonları ölçen ispatlar için bir neden şudur.

::: proposition prop:barr-half (Zor bir fonksiyon, fonksiyonların yarısını zor yapar) {lean="none: a short count; Mathlib has no Boolean circuits"}
$\mu$, $n$ değişkenli her Boole fonksiyonuna, bütün $f, g$ için $\mu(f \oplus g) \leq \mu(f) + \mu(g) + 1$ olacak şekilde bir sayı versin. Bir $h \neq 0$ için $\mu(h) > 2s + 1$ ise bütün $f$ fonksiyonlarının en az yarısı için $\mu(f) > s$ olur.
:::

::: proof
Fonksiyonlar $\{ f, f \oplus h \}$ ikililerini oluşturur. Bir ikilinin iki fonksiyonunun toplamı $h$'dir. Demek ki ikisi birden $\mu \leq s$ koşulunu sağlayamaz.
:::

Büyüklük böyle bir $\mu$ sayısıdır. Demek ki bir $h$ için $\mu$'nün büyük bir değerini bulan bir ispat, bütün fonksiyonların yarısı için büyük değerler bulur.

## İki özellik

::: example ex:barr-small (Küçük devre yok, üç değişken için)
$\mathcal{P}_3$, üç değişkenli fonksiyonlardan ikiden fazla kapı gerektirenleri içersin. @sec:ckts-opening kısmındaki tabloya göre bunlar $256$ fonksiyonun $80 + 24 = 104$ tanesidir. Demek ki rastgele bir fonksiyon bu özelliği $\frac{104}{256} = \frac{13}{32}$ olasılıkla taşır.
:::

Genel $n$ için $\mathcal{H}_n$ *sayma özelliğini* alın: $f$'nin büyüklüğü $\frac{2^n}{2n}$'den büyüktür. @thm:ckts-shannon gereğince bu özellik büyüktür, çünkü $n \geq 6$ için bütün fonksiyonların yarısından fazlası onu taşır. Yararlıdır, çünkü $\frac{2^n}{2n}$, $n$'nin her kuvvetinden daha hızlı büyür. Yapıcı mıdır? Bu büyüklükteki bütün devrelerin aranması $2^{O(n)}$ adımdan çok daha fazlasını alır. @thm:barr-razborov-rudich varsayımı altında başka hiçbir yöntem $2^{O(n)}$ zamanda çalışmaz.

Demek ki Shannon'ın ispatı apaçık bir biçimde doğal değildir. Sıradaki ispat öyledir.

::: example ex:barr-depth-two (Derinlik iki için doğal bir özellik)
Değişkenlerin ve değillemelerin tümel evetlemelerinin tikel evetlemelerini ele alın. Boyutu $d$ olan bir *alt küp*, $n - d$ harfinin değeri sabit olan bütün kelimelerin kümesidir. Bir tümel evetlemeyi sağlayan kelimeler bir alt küp oluşturur ya da onu hiçbir kelime sağlamaz. $n \geq 2$ için $d = \lceil n/2 \rceil$ olsun ve şunlar geçerliyse $f \in \mathcal{D}_n$ olsun:

- $f$, en az $2^{n-2}$ kelimede $1$ değerini alır;
- $f$'nin sabit olarak $1$ değerini aldığı, boyutu $d$ olan hiçbir alt küp yoktur.

*Yararlı.* $f \in \mathcal{D}_n$, $s$ tümel evetlemenin bir tikel evetlemesi olsun. Her tümel evetlemenin alt küpünde en çok $2^{d-1}$ kelime vardır. Demek ki $s \, 2^{d-1} \geq 2^{n-2}$ ve $s \geq 2^{n - 1 - d} = 2^{\lfloor n/2 \rfloor - 1}$ olur.

*Büyük.* Rastgele bir fonksiyon en az $\frac12$ olasılıkla en az $2^{n-1}$ kelimede $1$ değerini alır. $3^n$ alt küp vardır ve fonksiyon, boyutu $d$ olan bir alt küpte $2^{-2^d}$ olasılıkla sabit $1$'dir. $n \geq 8$ için $3^n \, 2^{-2^d}$ toplamı $\frac18$'den küçüktür. Demek ki $\frac38$'den büyük olasılıkla $f \in \mathcal{D}_n$ olur.

*Yapıcı.* Bir makine $3^n$ alt küpün hepsinden geçer ve her biri için en çok $2^n$ elemana bakar. Bu $2^{O(n)}$ zaman alır.
:::

A. A. Razborov ve S. Rudich doğal ispatları 1997 tarihli bir makalede tanımladı [@razborovrudich1997]. Bildikleri bütün alt sınır ispatlarının, değillemesiz devreler için olanlar dışında, doğal olduğunu ya da doğal ispatlar olarak yazılabileceğini savunurlar.

::: check chk:barr-natural
1. “$f$ paritedir” özelliği yapıcı mıdır? Büyük müdür?
2. $n = 2$ değişkenli hangi fonksiyonlar @ex:barr-depth-two içindeki $\mathcal{D}_2$ kümesindedir?
3. “$f$, bütün kelimelerin tam yarısında $1$ değerini alır” özelliği büyük müdür? $\mathrm{P/poly}$'ye karşı yararlı mıdır?
:::
