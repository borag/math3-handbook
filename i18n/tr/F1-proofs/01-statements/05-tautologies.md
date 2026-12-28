---
title: Totolojiler ve geçerli çıkarımlar
source: content/F1-proofs/01-statements/05-tautologies.md
source_hash: "cc766461"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı formüller, harfleri ne söylerse söylesin, doğruluk tablosunun her satırında doğrudur. En basit örnek $p \vee \neg p$ formülüdür: “yağmur yağıyor veya yağmıyor”. Hava durumu hakkında hiçbir haber vermez ama asla yanlış olamaz.

| $p$ | $\neg p$ | $p \vee \neg p$ | $p \wedge \neg p$ |
| --- | --- | --- | --- |
| D | Y | D | Y |
| Y | D | D | Y |

Son sütun karşıt durumu gösterir: $p \wedge \neg p$, yani “yağmur yağıyor ve yağmıyor”, her satırda yanlıştır.

::: definition def:tautology (Totoloji)
Doğruluk tablosunun her satırında doğru olan formüle **totoloji** (tautology), doğruluk tablosunun her satırında yanlış olan formüle **çelişki** (contradiction) denir.
:::

::: lean def:tautology
:::

Demek ki $p \vee \neg p$ bir totoloji, $p \wedge \neg p$ ise bir çelişkidir. Çoğu formül ne totoloji ne çelişkidir: $p \Rightarrow q$ üç satırda doğru, bir satırda yanlıştır. Bir formül, ancak ve ancak değillemesi bir çelişkiyse totolojidir, çünkü $\neg$ son sütundaki her D'yi Y yapar.

Totolojiler ve denklikler aynı fikrin iki yüzüdür. $\Leftrightarrow$ tanımına göre, $A \Leftrightarrow B$ formülü bir satırda ancak ve ancak $A$ ile $B$ o satırda aynı değeri alıyorsa doğrudur. Bu yüzden $A \equiv B$ olması, ancak ve ancak $A \Leftrightarrow B$ formülünün totoloji olmasıdır. @sec:not-and-or kısmındaki Go programı bir denkliği bu yolla test eder.

::: example ex:stmt-tautologies (Üç totoloji)
1. Üçüncü hâlin imkânsızlığı ilkesi $p \vee \neg p$: her önerme ya doğrudur ya yanlıştır.
2. $(p \wedge q) \Rightarrow p$. Hipotezi yalnızca ilk satırda doğrudur ve orada $p$ de doğrudur. Öbür satırlarda hipotez yanlıştır, bu yüzden koşullu önerme doğrudur.
3. $p \Rightarrow (p \vee q)$. $p$'nin doğru olduğu satırlarda $p \vee q$ de doğrudur. Öbür satırlarda hipotez yanlıştır.
:::

## Geçerli çıkarımlar

Bir çıkarım bazı önermelerden, yani öncüllerden başlar ve bir önermeyle, yani sonuçla biter. Doğal sayılar hakkında bir örnek:

> $n$ sayısı 6'ya bölünüyorsa $n$ çifttir. $n$ sayısı 6'ya bölünür. O hâlde $n$ çifttir.

Bu çıkarıma $n$'yi bilmeden güveniriz. Biçimi “$p \Rightarrow q$ ve $p$, o hâlde $q$” biçimidir ve önemli olan yalnızca biçimdir. Her $p$ ve $q$ önermesi için iki öncül de doğruysa sonuç da doğrudur. Sıradaki tanım bunu kesinleştirir.

::: definition def:stmt-valid-argument (Geçerli çıkarım)
Öncülleri $A_1, \dots, A_n$ ve sonucu $B$ olan bir çıkarım, $A_1, \dots, A_n$ öncüllerinin hepsinin doğru olduğu her satırda $B$ doğruysa **geçerli çıkarım** (valid argument) olur. Başka bir deyişle $(A_1 \wedge \dots \wedge A_n) \Rightarrow B$ formülü bir totolojidir.
:::

::: lean def:stmt-valid-argument
:::

Geçerli bir çıkarım, sonucun doğru olacağına söz vermez. Yalnızca öncüller doğruysa sonucun doğru olacağına söz verir. “7 çiftse 49 çifttir; 7 çifttir; o hâlde 49 çifttir” çıkarımı geçerlidir ve sonucu yanlıştır, çünkü ikinci öncülü yanlıştır. Her ispatın çatısı bu ayrıma dayanır: mantık geçerli olmalı, başladığımız olgular doğru olmalıdır.

Bir çıkarımı test etmek için bütün öncüller ve sonuç için sütunları olan tek bir tablo yazın. Bütün öncüllerin doğru olduğu satırları işaretleyin. İşaretli her satırda sonuç doğruysa çıkarım geçerlidir. “$p \Rightarrow q$ ve $p$, o hâlde $q$” için tablo şöyledir:

| $p$ | $q$ | öncül $p \Rightarrow q$ | öncül $p$ | sonuç $q$ |
| --- | --- | --- | --- | --- |
| D | D | D | D | D |
| D | Y | Y | D | Y |
| Y | D | D | Y | D |
| Y | Y | D | Y | Y |

İki öncül birden yalnızca ilk satırda doğrudur ve orada sonuç doğrudur. Demek ki çıkarım geçerlidir.

::: proposition prop:stmt-argument-forms (Üç geçerli biçim)
$p$, $q$ ve $r$ önermeler olsun. Aşağıdaki üç çıkarım biçimi geçerlidir.

1. **Modus ponens**: $p \Rightarrow q$ ve $p$ önermelerinden $q$ sonucuna varılır.
2. **Modus tollens**: $p \Rightarrow q$ ve $\neg q$ önermelerinden $\neg p$ sonucuna varılır.
3. Zincir kuralı: $p \Rightarrow q$ ve $q \Rightarrow r$ önermelerinden $p \Rightarrow r$ sonucuna varılır.
:::

::: proof
1. Yukarıdaki tablo bunu ispatlar.
2. $\neg q$ öncülü yalnızca $q$'nun Y olduğu satırlarda, yani yukarıdaki tablonun ikinci ve dördüncü satırında doğrudur. İkinci satırda $p \Rightarrow q$ yanlıştır. Böylece iki öncül birden yalnızca dördüncü satırda doğrudur ve orada $p$ Y, sonuç $\neg p$ ise doğrudur.
3. Bir satırın $p \Rightarrow r$ sonucunu yanlış yaptığını varsayalım. O zaman o satırda $p$ D ve $r$ Y'dir. O satırda $q$ D ise $q \Rightarrow r$ öncülü Y olur. $q$ Y ise $p \Rightarrow q$ öncülü Y olur. Dolayısıyla hiçbir satır iki öncülü doğru, sonucu yanlış yapmaz ve çıkarım geçerlidir.
:::

::: lean prop:stmt-argument-forms
:::

Madde 3'ün ispatı sekiz satırın hepsine bakmaz. Çıkarımın geçerli olmadığını gösterecek bir satır arar ve böyle bir satırın bulunmadığını gösterir. Bölüm 3 bu fikri sayılar hakkındaki ispatlarda kullanır. @fig:stmt-argument-forms içindeki resim ilk iki biçimi gösterir.

::: figure fig:stmt-argument-forms {fig=f1-argument-forms width=1}
Modus ponens (a) ve modus tollens (b). İkisinde de ok, $p \Rightarrow q$ öncülüdür. (a)'da okun başlangıcını biliriz ve bitişini elde ederiz. (b)'de okun bitişinin sağlanmadığını biliriz ve böylece başlangıcı da sağlanmaz.
:::

Adlar Latincedir. Modus ponens “koyan yol” demektir: $p$'yi koyarız ve $q$'yu elde ederiz. Modus tollens “kaldıran yol” demektir: $q$'yu kaldırırız ve $p$ da gider. Modus tollens, @prop:contrapositive önermesindeki $\neg q \Rightarrow \neg p$ karşıt tersi için modus ponens'tir.

::: example ex:stmt-valid-numbers (Sayılar hakkında çıkarımlar)
1. “$x > 3$ ise $x^2 > 9$. $x^2 \le 9$ olduğunu biliyoruz. O hâlde $x \le 3$.” Bu, $p$ “$x > 3$” ve $q$ “$x^2 > 9$” olmak üzere modus tollens'tir. Geçerlidir.
2. “$n$ sayısı 4'e bölünüyorsa 2'ye bölünür. $n$ sayısı 2'ye bölünüyorsa $n^2$ sayısı 4'e bölünür. O hâlde $n$ sayısı 4'e bölünüyorsa $n^2$ sayısı 4'e bölünür.” Bu, zincir kuralıdır. Geçerlidir.
:::

İki çıkarım bu biçimlere benzer ama geçerli değildir. Tabloda bütün öncüllerin doğru, sonucun yanlış olduğu bir satır, bir çıkarımın geçerli olmadığını gösterir.

::: pitfall pit:stmt-affirm-consequent (Hükmü onaylamak)
“$n$ sayısı 6'ya bölünüyorsa $n$ çifttir. $n$ sayısı çifttir. O hâlde $n$ sayısı 6'ya bölünür.” Biçim “$p \Rightarrow q$ ve $q$, o hâlde $p$” biçimidir ve geçerli değildir. $p$'nin Y, $q$'nun D olduğu satırda iki öncül doğru, sonuç yanlıştır. $n = 4$ sayısı böyle bir durumdur. Hata, koşullu önermeyle karşıtını karıştırır.
:::

::: pitfall pit:stmt-deny-antecedent (Hipotezi yadsımak)
“$n$ sayısı 6'ya bölünüyorsa $n$ çifttir. $n$ sayısı 6'ya bölünmez. O hâlde $n$ çift değildir.” Biçim “$p \Rightarrow q$ ve $\neg p$, o hâlde $\neg q$” biçimidir ve aynı satır, yani $p$ Y ve $q$ D, çıkarımın geçerli olmadığını gösterir. Yine $n = 4$ bir örnektir. Hata, koşullu önermeyle tersini karıştırır.
:::

## Kart bilmecesinin cevabı

Şimdi bölümü açan bilmeceyi çözebiliriz. Her kart için $p$ “kartın bir yüzünde ünlü harf var” ve $q$ “kartın öbür yüzünde çift sayı var” olsun. Kural her kart için $p \Rightarrow q$ olduğunu iddia eder ve bir kart için ancak ve ancak o kartta $p$ doğru, $q$ yanlışsa bozulur: ünlü harfin arkasında tek sayı.

1. E kartı bir ünlü harf gösterir, yani $p$ doğrudur. Gizli sayı tekse kural bozulur. Kartı çevirmelisiniz.
2. K kartı bir ünsüz harf gösterir, yani $p$ yanlıştır ve gizli sayı ne olursa olsun $p \Rightarrow q$ doğrudur. Kartı bırakabilirsiniz.
3. 4 kartı bir çift sayı gösterir, yani $q$ doğrudur ve gizli harf ne olursa olsun $p \Rightarrow q$ doğrudur. Kartı bırakabilirsiniz. Çevirmek, @pit:stmt-affirm-consequent içindeki hatadır.
4. 7 kartı bir tek sayı gösterir, yani $q$ yanlıştır. Gizli harf ünlüyse kural bozulur. Kartı çevirmelisiniz. Bu, modus tollens'tir: kural geçerliyse 7 kartında ünlü harf yoktur.

Cevap E ve 7 kartlarıdır. Wason, çok az kişinin 7 kartını çevirdiğini buldu [@wason1968]. İnsanlar kuralın söz ettiği yerde işlediğini kontrol etti ama onu bozabilecek tek durumu aramadı. Matematikte bu ikinci alışkanlık en çok önem taşır: “$p$ ise $q$” biçimindeki bir iddiayı test etmek için $p$'nin doğru, $q$'nun yanlış olduğu bir durum arayın.

::: check chk:stmt-tautologies
1. $(p \Rightarrow q) \vee (q \Rightarrow p)$ bir totoloji mi, bir çelişki mi, yoksa ikisi de değil mi?
2. “$p \vee q$ ve $\neg p$, o hâlde $q$” çıkarımı geçerli mi?
3. “Fonksiyon bir polinomsa süreklidir. Fonksiyon sürekli değil. O hâlde polinom değildir.” Bu çıkarımın biçiminin adını söyleyin.
4. Bir kural şöyle diyor: “Bir kişi bira içiyorsa en az 18 yaşındadır.” Bir masada dört kişi görüyorsunuz: biri bira, biri meyve suyu içiyor, biri 25, biri 16 yaşında. Kimin içeceğini ya da yaşını kontrol etmelisiniz?
:::
