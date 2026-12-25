---
title: Harflerle yazmak
source: content/S11-expressions-and-equations/01-letters/02-writing-with-letters.md
source_hash: "798327dc"
translator: agent:tr-claude-2026-12
reviewed_by: "Bora Gonul"
---

Bir dükkân şekerleri torbalarla satıyor. Her torbada aynı sayıda şeker var ve bu sayıya $n$ diyoruz. @fig:let-bags içindeki gibi 3 torba ve 2 tane açık şeker alıyorsunuz. Kaç şekeriniz var? Her torbada $n$ şeker olduğu için torbalarda $n + n + n$ şeker vardır, bu da $3 \times n$ eder. 2 açık şekerle birlikte $3 \times n + 2$ şekeriniz olur.

::: figure fig:let-bags {fig=s11-let-bags width=0.5}
Her birinde $n$ şeker olan üç torba ve iki açık şeker. $n$ sayısı ne olursa olsun, hepsi birlikte $3n + 2$ şeker eder.
:::

Bir torbada 10 şeker varsa 32 şekeriniz olur. Bir torbada 25 şeker varsa 77 şekeriniz olur. Kısa $3 \times n + 2$ satırı bütün bu cevapları aynı anda içinde taşır.

## Kısa yazımlar

Matematikçiler harfleri kısa bir biçimde yazar. Kitabın tamamında kullanılan kurallar şunlardır.

| Uzun yazım | Kısa yazım | Okunuşu |
| --- | --- | --- |
| $3 \times n$ | $3n$ | “üç $n$” |
| $n \times 3$ | $3n$ | önce sayı yazılır |
| $1 \times n$ | $n$ | 1 yazılmaz |
| $a \times b$ | $ab$ | “$a$ $b$” |
| $n \times n$ | $n^2$ | “$n$ kare” |
| $n \times n \times n$ | $n^3$ | “$n$ küp” |
| $n \div 4$ | $\frac{n}{4}$ | “$n$ bölü 4” |
| $3 \times (n + 2)$ | $3(n + 2)$ | “üç çarpı parantez içinde $n$ artı 2” |

İki sayının arasında “çarpı” için bir işaret bırakırız, çünkü $3 \times 4$ ifadesini $34$ diye yazarsak başka bir sayı elde ederiz. Bu kitapta bu işaret satırın ortasında duran bir noktadır: $3 \cdot 4 = 12$. $\times$ işareti $x$ harfiyle kolayca karışır, bu yüzden harfler çoğaldıkça onu daha az kullanırız.

$n^2$ karesinin bir resmi vardır: her kenarında $n$ kare bulunan bir karedeki küçük karelerin sayısıdır. @fig:let-square ilk dördünü gösteriyor.

::: figure fig:let-square {fig=s11-let-square width=0.7}
Kenarı $n$ olan bir kare $n \cdot n = n^2$ küçük kare içerir. $1, 4, 9, 16$ sayıları ilk kare sayılardır.
:::

## İfadeler

$3n + 2$ satırı bir ifadedir. $n$'yi bildiğiniz anda bir sayıyı nasıl hesaplayacağınızı söyler.

::: definition def:let-expression (İfade) {lean="none: a word of school algebra; Lean has its own terms"}
Her harfe bir sayı verildiğinde bir sayı veren; sayılardan, harflerden, işlem işaretlerinden ve parantezlerden oluşan diziye **ifade** denir. En az bir harf içeren bir ifadeye **cebirsel ifade** de denir.
:::

::: example ex:let-expressions (İfadeler)
Her satır bir ifadedir.

- $3n + 2$, @fig:let-bags içindeki şekerler.
- $2a + 2b$, kenarları $a$ ve $b$ olan bir dikdörtgenin çevresi.
- $n^2$, kenarı $n$ olan bir karedeki küçük karelerin sayısı.
- $\frac{p}{4}$, $p$ lirayı paylaşan 4 arkadaştan her birinin payı.
- $7$, harf içermeyen bir ifade. Değeri her zaman 7'dir.
:::

Şu iki işaret dizisi ise ifade değildir. $3 + \times n$ dizisinin bir anlamı yoktur, çünkü $+$ işaretinin sağında hiçbir şey yoktur. $3n + 2 = 17$ dizisi, iki ifadenin eşit olduğunu söyleyen bir cümledir: bir $n$ sayısı için doğru, diğer bütün sayılar için yanlıştır. Böyle bir cümleye denklem denir ve Bölüm 5 denklemler hakkındadır. Bir ifade doğru ya da yanlış olmaz; bir sayının tarifidir.

## Sözcüklerden harflere

Bir kuraldan ifade yazmak için değişen sayıya bir harf seçin, harfin neyin yerine geçtiğini söyleyin, sonra kuralın her adımını yazın.

::: example ex:let-words (Kuraldan ifadeye)
Bir sinema bileti 9 lira, bir içecek 3 lira. $g$ kişilik bir arkadaş grubunda herkes bir bilet ve bir içecek alıyor. Toplam tutarı yazın.

Adım 1. Harf: $g$, arkadaş sayısıdır.

Adım 2. Bir arkadaş $9 + 3 = 12$ lira öder.

Adım 3. Grup $12$ lirayı $g$ kez öder, bu da $12g$ lira eder.

Biletleri ve içecekleri ayrı ayrı toplarsanız $9g + 3g$ lira bulursunuz. Bu, her $g$ için aynı sayıdır. Bunu bir bakışta nasıl göreceğinizi Bölüm 3 gösterir.
:::

::: pitfall pit:let-three-forms (Birbirine benzeyen üç ifade)
$2n$, $n + 2$ ve $n^2$ ifadeleri birbirinden farklıdır. $n = 5$ için değerleri $10$, $7$ ve $25$'tir. Her birini sesli okuyun: “iki çarpı $n$”, “$n$ artı iki”, “$n$ çarpı $n$”. $n2$ yazmayın, $2n$ yazın: önce sayı gelir.
:::

::: check chk:let-writing
1. Kısa yazımla yazın: $5 \times x$, $y \times 4$, $1 \times t$, $m \times m$.
2. Bir kurşun kalem $p$ kuruş. 6 kurşun kalemle 80 kuruş tutan bir cetvelin toplam fiyatını yazın.
3. $4 + 5 = 9$ bir ifade midir?
4. $n = 3$ için $2n$, $n + 2$ ve $n^2$ değerlerini hesaplayın.
:::
