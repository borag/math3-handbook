---
title: Diğer cisimler
source: content/A1-linear-algebra/04-spaces/07-other-fields.md
source_hash: "e6311158"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar skalerler gerçek sayılardı. Vektör uzayı tanımı onlar hakkında yalnızca birkaç olgu kullanır: onları toplayabiliriz ve çarpabiliriz, cebirin olağan kuralları geçerlidir ve yok etme pivotlara bölme de yapar. Başka sayı sistemleri de bu özelliklere sahiptir ve onlar üzerindeki vektör uzayları aynı biçimde çalışır. Bu kısım özellikleri adlandırır, sonra 0 ve 1 sayılarından oluşan en küçük bu tür sistemi kullanarak hataları düzelten bir kod kurar.

::: definition def:field (Cisim)
**Cisim** (field), elemanlarının bir $a + b$ toplamı ve bir $ab$ çarpımı ile $0 \neq 1$ olacak biçimde iki elemanı $0$ ve $1$ olan bir $F$ kümesidir; öyle ki $F$ içindeki her $a$, $b$, $c$ için:

1. $a + b = b + a$ ve $ab = ba$;
2. $(a + b) + c = a + (b + c)$ ve $(ab)c = a(bc)$;
3. $a(b + c) = ab + ac$;
4. $a + 0 = a$ ve $1a = a$;
5. her $a$ için $F$ içinde $a + (-a) = 0$ olan bir $-a$ negatifi vardır;
6. her $a \neq 0$ için $F$ içinde $aa^{-1} = 1$ olan bir $a^{-1}$ tersi vardır.
:::

::: lean def:field
:::

Bir cisimde çıkarabiliriz, $a - b = a + (-b)$, ve sıfırdan farklı her $b$ ile bölebiliriz, $a/b = ab^{-1}$. Gerçek sayılar $\mathbb{R}$ bir cisim oluşturur. Rasyonel sayılar $\mathbb{Q}$ da, yani $q \neq 0$ olan tam sayıların $p/q$ kesirleri de öyledir. Karmaşık sayılar $\mathbb{C}$ da bir cisim oluşturur: $a + bi \neq 0$ sayısının tersi $(a - bi)/(a^2 + b^2)$'dir. Tam sayılar $\mathbb{Z}$ bir cisim oluşturmaz, çünkü $2$'nin bunlar arasında tersi yoktur: $2b = 1$ denkleminin tam sayı çözümü yoktur.

En küçük cismin iki elemanı vardır. $\mathbb{F}_2 = \{0, 1\}$ olsun ve tablolar şöyle olsun:
$$ \begin{array}{c|cc} + & 0 & 1 \\ \hline 0 & 0 & 1 \\ 1 & 1 & 0 \end{array} \qquad\qquad \begin{array}{c|cc} \cdot & 0 & 1 \\ \hline 0 & 0 & 0 \\ 1 & 0 & 1 \end{array} $$
Bunlar, tam sayıların toplamlarında ve çarpımlarında yalnızca 2'ye bölümden kalanın tutulmasıyla elde edilir: çift sayılar 0, tek sayılar 1 olur. Cisim kuralları geçerlidir, çünkü tam sayılar için geçerlidir ve bir toplamın ya da çarpımın kalanı yalnızca terimlerin kalanlarına bağlıdır. Yeni olan, $1 + 1 = 0$ olmasıdır, yani $-1 = 1$ ve $\mathbb{F}_2$ içinde çıkarma toplamayla aynıdır. Sıfırdan farklı tek eleman 1'dir ve tersi 1'dir.

4'e bölümden kalanlar bir cisim oluşturmaz. Bu sistemde $2 \cdot 2 = 4$ sayısının kalanı 0'dır ve her $b$ için $2b$ sayısı 0 ya da 2'dir, bu yüzden 2'nin tersi yoktur. Genel olarak $n$'ye bölümden kalanlar, ancak ve ancak $n$ bir asal sayı olduğunda bir cisim oluşturur (@exr:f2-arithmetic, $n = 3$ durumuna bakar).

## Bir cisim üzerinde vektör uzayları

@def:vector-space içinde gerçek sayıların yerine bir $F$ cismi koyun: $c$ ve $d$ skalerleri artık $F$'nin elemanlarıdır ve sekiz kural $F$ içinde okunur. Sonuç, $F$ üzerinde bir vektör uzayıdır. @sec:examples kısmındaki örnekler aynen geçer. $F$'nin $n$ elemanlık listelerinden oluşan $F^n$ kümesi $F$ üzerinde bir vektör uzayıdır. Elemanları $F$'de olan $m \times n$ matrislerin $F^{m \times n}$ kümesi de öyledir, bir $S$ kümesinden $F$'ye giden fonksiyonların kümesi de öyledir.

Bu bölümde şimdiye kadar anlatılan her şey yalnızca cisim kurallarını kullandı. Aynısı Bölüm 2 ve 3'teki yok etme, rank, temel çözümler ve ters için de geçerlidir: bunlar yalnızca toplar, çıkarır, çarpar ve sıfırdan farklı pivotlara böler. Bu yüzden @alg:gauss-jordan, @thm:rank-nullity ve @alg:column-space-test, o cismin aritmetiğiyle, her cisim üzerinde çalışır. Bölüm 1'deki uzunluklar, açılar ve iç çarpım ise ayrı bir konudur. Bunlar gerçek sayıların sıralamasını ve karekökleri kullanır ve cismi değiştirdiğimizde geride kalırlar.

$\mathbb{F}_2$ üzerinde $\mathbb{F}_2^n$ vektör uzayı sonludur: $n$ elemanın her biri 0 ya da 1'dir, dolayısıyla $2^n$ vektörü vardır. Vektörleri, bilgisayarların sakladığı ve gönderdiği $n$ bitlik kelimelerdir. Her vektör kendisinin negatifidir, çünkü $\mathbf{v} + \mathbf{v} = (1 + 1)\mathbf{v} = \mathbf{0}$. Tek skalerler 0 ve 1'dir, bu yüzden 1. koşul sağlandığında @thm:subspace-test içindeki 3. koşul da sağlanır: $\mathbb{F}_2^n$ içinde bir alt küme, ancak ve ancak $\mathbf{0}$'ı içeriyorsa ve toplama altında kapalıysa bir alt uzaydır.

::: example ex:parity-code (Parite denetimi)
$\mathbb{F}_2$ üzerinde $1 \times 3$ boyutlu $\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}$ matrisinin sıfır uzayı, $x_1 + x_2 + x_3 = 0$ olan $x_1x_2x_3$ kelimelerinin kümesidir:
$$ N\left(\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}\right) = \{000, 110, 101, 011\}. $$
Bunlar çift sayıda 1 içeren kelimelerdir. $x_1x_2$ iki bitini göndermek için $x_3 = x_1 + x_2$ denetim bitini ekleyin. Hat bir biti değiştirirse alınan kelime tek sayıda 1 içerir ve denetimi geçemez. Alıcı bir hata olduğunu bilir ama nerede olduğunu bilmez.
:::

## Hamming kodu

Richard Hamming, $\mathbb{F}_2^7$ içinde daha fazlasını yapan bir alt uzay buldu: tek bir hatanın yerini bulur, böylece alıcı onu düzeltebilir [@hamming1950]. $\mathbb{F}_2$ üzerinde, $j$. sütunu, $j$ sayısının ikilik tabanda en düşük basamak üstte olacak biçimde yazılışı olan $3 \times 7$ boyutlu matrisi alın:
$$ H = \begin{bmatrix} 1 & 0 & 1 & 0 & 1 & 0 & 1 \\ 0 & 1 & 1 & 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 1 & 1 & 1 & 1 \end{bmatrix}. $$ {#eq:hamming-matrix}
Örneğin 5. sütun $(1, 0, 1)$'dir, çünkü $5 = 1 + 0 \cdot 2 + 1 \cdot 4$. Yedi sütun, $\mathbb{F}_2^3$ içindeki sıfırdan farklı yedi vektörün her biridir ve her biri bir kez geçer. Hamming kodu, $N(H)$ sıfır uzayıdır ve @thm:null-space-subspace gereğince $\mathbb{F}_2^7$ içinde bir alt uzaydır. Vektörleri kod kelimeleridir.

$H$'nin 1, 2 ve 4. sütunları birim matrisin sütunlarıdır, bu yüzden $H$, sütunlarının sırası farkıyla, zaten indirgenmiş basamak biçimindedir. Pivot değişkenler $x_1$, $x_2$, $x_4$'tür ve serbest değişkenler $x_3$, $x_5$, $x_6$, $x_7$'dir. $H\mathbf{x} = \mathbf{0}$ denkleminin 1. satırı $x_1 + x_3 + x_5 + x_7 = 0$ olarak okunur, yani $x_1 = x_3 + x_5 + x_7$, çünkü $\mathbb{F}_2$ içinde eksi artıdır. Serbest değişkenler $2^4 = 16$ değerden herhangi birini alabilir, bu yüzden kodun 16 kod kelimesi vardır ve 4 veri bitinin her listesi bunlardan tek birinin serbest yerlerini doldurur.

::: algorithm alg:hamming (Hamming kodu)
1. $d_1, d_2, d_3, d_4$ veri bitlerini $\mathbf{c}$'nin 3, 5, 6, 7. yerlerine koyun
2. toplamlar $\mathbb{F}_2$ içinde olmak üzere $c_1 = c_3 + c_5 + c_7$, $c_2 = c_3 + c_6 + c_7$ ve $c_4 = c_5 + c_6 + c_7$ olsun
3. $\mathbf{c}$'yi gönderin ve alınan kelime $\mathbf{r}$ olsun
4. $\mathbf{s} = H\mathbf{r}$ sendromunu hesaplayın
5. $\mathbf{s} \neq \mathbf{0}$ ise
6. | $\mathbf{s}$'yi ikilik tabanda bir $j$ sayısı olarak okuyun ve $\mathbf{r}$'nin $j$. bitini değiştirin
7. $\mathbf{r}$'nin 3, 5, 6, 7. yerlerindeki bitleri döndürün
:::

1\. ve 2. adımlar $H\mathbf{c} = \mathbf{0}$ denklemini çözer, dolayısıyla $\mathbf{c}$ bir kod kelimesidir. Hattın en fazla bir biti değiştirdiğini varsayın. Hiçbirini değiştirmezse $\mathbf{r} = \mathbf{c}$ ve $H\mathbf{r} = \mathbf{0}$ olur. $j$. biti değiştirirse $\mathbf{r} = \mathbf{c} + \mathbf{e}_j$ olur. Burada $\mathbf{e}_j$ kelimesinin $j$. yerinde tek bir 1 vardır ve
$$ H\mathbf{r} = H\mathbf{c} + H\mathbf{e}_j = \mathbf{0} + (\text{şu matrisin } j \text{. sütunu: } H). $$
$j$. sütun ikilik tabanda $j$ sayısıdır, bu yüzden 6. adım hatanın yerini bulur ve biti geri değiştirir. İspat kod hakkında tek bir olgu kullanır: kod bir sıfır uzayıdır, yani $H$ bir kod kelimesi artı bir hatayı hatanın sütununa gönderir.

::: example ex:hamming-run (1011'i göndermek)
Veri bitleri $1011$'dir. 1. adım onları 3, 5, 6, 7. yerlere koyar ve 2. adım $c_1 = 1 + 0 + 1 = 0$, $c_2 = 1 + 1 + 1 = 1$, $c_4 = 0 + 1 + 1 = 0$ verir. Kod kelimesi $\mathbf{c} = 0110011$'dir. Hattın 5. biti değiştirdiğini varsayın, böylece $\mathbf{r} = 0110111$ olur. $\mathbf{r}$'nin 1'leri 2, 3, 5, 6, 7. yerlerdedir ve $H\mathbf{r}$, $H$'nin bu sütunlarının toplamıdır:
$$ H\mathbf{r} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} + \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix} + \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} + \begin{bmatrix} 0 \\ 1 \\ 1 \end{bmatrix} + \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix}. $$
Sendrom $1 + 0 \cdot 2 + 1 \cdot 4 = 5$'tir, bu yüzden 6. adım 5. biti geri değiştirir ve $\mathbf{c}$'yi elde eder. 7. adım $1011$ döndürür.
:::

Go listesi bir kelimeyi 7 bitlik bir dizi olarak tutar ve metindeki $i$. yer $i - 1$ indisindedir. `Encode` fonksiyonu 1. ve 2. adımları yapar. 2'ye bölümden kalan için `% 2` kullanır.

```go file=examples/A1/codes/hamming.go region=encode
w[2], w[4], w[5], w[6] = d[0], d[1], d[2], d[3]
w[0] = (w[2] + w[4] + w[6]) % 2 // row 1 of H: places 1, 3, 5, 7
w[1] = (w[2] + w[5] + w[6]) % 2 // row 2 of H: places 2, 3, 6, 7
w[3] = (w[4] + w[5] + w[6]) % 2 // row 3 of H: places 4, 5, 6, 7
```

`Syndrome` fonksiyonu, 1'lerin yerlerindeki $H$ sütunlarını toplar. $H$'nin bir sütunu ikilik tabanda bir sayıdır ve $\mathbb{F}_2^3$ içinde iki sütunun toplamı basamakları elde olmadan toplar. Bu, Go'nun `^` işlemidir, yani iki sayının dışlayıcı veya işlemidir. Sonuç doğrudan 6. adımdaki $j$ sayısıdır. Paketin testi 16 veri kelimesinin hepsini kodlar, 7 bitin her birini sırayla değiştirir ve `Correct` fonksiyonunun veriyi geri verdiğini kontrol eder.

```go file=examples/A1/codes/hamming.go region=syndrome
s := 0
for i := 0; i < 7; i++ {
    if w[i] == 1 {
        s ^= i + 1 // column i+1 of H is the number i+1 in base two
    }
}
return s
```

Kod kelimelerinin bir biçimi vardır. $0000000$ ve $1111111$ dışında, üç tane 1 içeren yedi ve dört tane 1 içeren yedi kod kelimesi vardır. $a$, $b$, $c$ yerlerinde 1'leri olan bir kelime, $H$'nin $a$, $b$, $c$ sütunları toplandığında $\mathbf{0}$ veriyorsa bir kod kelimesidir. Bu, $a$ ve $b$'nin ikilik basamakları elde olmadan toplandığında $c$ vermesiyle olur. @fig:hamming-cube bu yedi üçlüyü, yedi noktalı bir şeklin, Fano düzleminin, yedi doğrusu olarak çizer. Yedi noktadan herhangi ikisi, doğrulardan tam olarak birinin üzerinde birlikte bulunur. Dolayısıyla herhangi iki yer, üç tane 1 içeren kod kelimelerinden tam olarak birinde birlikte 1'dir.

::: figure fig:hamming-cube {fig=a1-hamming-cube width=0.5}
Hamming kodunun üç tane 1 içeren yedi kod kelimesi. Noktalar 1 ile 7 arasındaki yerlerdir ve çember dahil her doğru bir kod kelimesinin üç yerini tutar. Renkli kenar, 1, 2 ve 3. yerlerde 1'leri olan $1110000$ kod kelimesidir.
:::

İki farklı kod kelimesi en az üç yerde birbirinden ayrılır (@exr:hamming-distance). Bir hata, bir kod kelimesini ondan tek bir yerde, diğer her kod kelimesinden en az iki yerde ayrılan bir kelimeye taşır. Dolayısıyla en yakın kod kelimesi doğru olandır ve sendrom onu bulur. İki hata kod için fazladır: o zaman sendrom iki farklı sütunun toplamıdır, bu toplam sıfır değildir ve 6. adım üçüncü bir biti değiştirir.

Bu kitabın Lean kütüphanesi cisim kurallarını bir tanım olarak yazar ve her Mathlib `Field` yapısının bunlara uyduğunu ispatlar. $\mathbb{F}_2$'yi `ZMod 2` olarak yazar, $H$'yi sütun numaralarının ikilik basamaklarıyla tanımlar ve @alg:hamming arkasındaki olguları ispatlar. Kod bir alt uzaydır. $j$. yerde hatası olan bir kod kelimesinin sendromu $j$. sütundur. Yedi sütun farklıdır ve sıfırdan farklıdır. Lean son iki olguyu bütün durumları hesaplayarak kontrol eder.

::: lean alg:hamming
:::

::: pitfall pit:division-by-two
2'ye bölen sonuçlar, $2 = 1 + 1 = 0$ olan $\mathbb{F}_2$ üzerinde geçersiz olur. @sec:subspace-sums kısmındaki $A = \tfrac12(A + A^{\mathsf T}) + \tfrac12(A - A^{\mathsf T})$ ve $f(x) = \tfrac12(f(x) + f(-x)) + \tfrac12(f(x) - f(-x))$ ayrışımları orada anlamsızdır. Gerçekten de $\mathbb{F}_2$ üzerinde çarpık simetrik bir matris için $A^{\mathsf T} = -A = A$ olur, yani matris simetriktir ve $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ matrisi her ikisidir. İki alt uzayın toplamı direkt değildir. Aynı biçimde $\mathbb{F}_2^2$ içindeki $(1, 1)$ vektörü için $(1, 1) \cdot (1, 1) = 1 + 1 = 0$ olur, yani sıfırdan farklı bir vektör kendisine ortogonal olabilir.
:::

::: check chk:fields
1. $\mathbb{F}_2^3$ içinde $(1, 1, 0) + (0, 1, 1)$ ve $(1, 0, 1) + (1, 0, 1)$ işlemlerini hesaplayın.
2. $\{000, 111\}$ kümesi $\mathbb{F}_2^3$ içinde bir alt uzay mıdır? $\{000, 100, 010\}$ kümesi bir alt uzay mıdır?
3. $0001$ veri bitlerini @alg:hamming ile kodlayın ve kod kelimesinin 2. biti değiştiğinde sendromu bulun.
:::
