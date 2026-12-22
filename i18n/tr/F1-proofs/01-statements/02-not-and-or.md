---
title: Değil, ve, veya
source: content/F1-proofs/01-statements/02-not-and-or.md
source_hash: "1dad186e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir lamba, $A$ ve $B$ adlı iki anahtarı olan bir telin üzerinde asılıdır. @fig:stmt-switches içindeki ilk devrede anahtarlar tel üzerinde art arda durur. Akım lambaya ancak $A$ kapalı ve $B$ kapalı olduğunda ulaşır. İkinci devrede tel iki kola ayrılır ve her kolda bir anahtar vardır. Akım lambaya $A$ kapalı olduğunda ya da $B$ kapalı olduğunda, ya da ikisi birden kapalı olduğunda ulaşır. $p$, “$A$ anahtarı kapalı” önermesi, $q$ da “$B$ anahtarı kapalı” önermesi olsun. Birinci lamba ancak ve ancak “$p$ ve $q$” doğruysa yanar, ikinci lamba ancak ve ancak “$p$ veya $q$” doğruysa yanar. Her devrede lambanın durumu yalnızca iki anahtarın durumuna bağlıdır ve her devrenin altındaki dört satır bütün durumları sıralar.

::: figure fig:stmt-switches {fig=f1-switches width=1}
İki anahtar ve bir lamba. (a) Seri bağlıyken lamba yalnızca iki anahtar da kapalıyken yanar: bu “ve”dir. (b) Paralel bağlıyken lamba en az bir anahtar kapalıyken yanar: bu “veya”dır. Her devrenin altındaki satırlar anahtarların dört durumunu sıralar; 1, anahtarın kapalı, lambanın yanık olduğunu gösterir.
:::

“Değil”, “ve” ve “veya” sözcükleri önermelerde de aynı biçimde çalışır. “6 çifttir” ve “6, 4'e bölünür” önermelerinden “6 çifttir ve 6, 4'e bölünür” önermesini kurarız. Bu yeni önerme yanlıştır ve bunu yalnızca iki parçasının doğruluk değerlerinden (D ve Y) biliriz, 6 sayısına yeniden bakmamıza gerek yoktur.

::: definition def:connective (Bağlaç)
**Bağlaç** (connective), verilen bir ya da daha fazla önermeden yeni bir önerme yapan ve yeni önermenin doğruluk değerinin yalnızca verilenlerin doğruluk değerlerine bağlı olduğu bir kuraldır. $p$ ve $q$ birer önerme olsun.

1. $p$ önermesinin **değilleme**si (negation), “$p$ değil” diye okunan $\neg p$ önermesidir. $p$ yanlışken doğru, $p$ doğruyken yanlıştır.
2. $p$ ve $q$ önermelerinin **tümel evetleme**si (conjunction), “$p$ ve $q$” diye okunan $p \wedge q$ önermesidir. $p$ ve $q$ ikisi de doğruyken doğru, diğer durumlarda yanlıştır.
3. $p$ ve $q$ önermelerinin **tikel evetleme**si (disjunction), “$p$ veya $q$” diye okunan $p \vee q$ önermesidir. $p$ ve $q$'dan en az biri doğruyken doğru, ikisi de yanlışken yanlıştır.
:::

::: lean def:connective
:::

Bir **doğruluk tablosu** (truth table), bir önermenin doğruluk değerini, parçalarının doğruluk değerlerinin her seçimi için, her satırda bir seçim olacak biçimde sıralar. Üç bağlacın tabloları tanımın en açık biçimidir:

| $p$ | $\neg p$ |
| --- | --- |
| D | Y |
| Y | D |

| $p$ | $q$ | $p \wedge q$ | $p \vee q$ |
| --- | --- | --- | --- |
| D | D | D | D |
| D | Y | Y | D |
| Y | D | Y | D |
| Y | Y | Y | Y |

$p \wedge q$ sütunu, D için 1, Y için 0 alınırsa @fig:stmt-switches içindeki seri devredir; $p \vee q$ sütunu ise paralel devredir. $\wedge$ simgesi, İngilizcede “ve” anlamına gelen “and” sözcüğünün A harfine benzer ama çubuğu yoktur. $\vee$ simgesi, “veya” anlamına gelen Latince *vel* sözcüğünden gelir.

::: example ex:stmt-connectives-numbers (Sayılarla bağlaçlar)
$p$, “6 çifttir”; $q$, “6, 4'e bölünür”; $r$ de “6, 3'e bölünür” olsun. Doğruluk değerleri D, Y, D'dir.

1. $\neg q$, “6, 4'e bölünmez” önermesidir. Doğrudur.
2. $p \wedge q$, “6 çifttir ve 6, 4'e bölünür” önermesidir. Tablonun D, Y satırına göre yanlıştır.
3. $p \wedge r$, “6 çifttir ve 3'e bölünür” önermesidir. Doğrudur.
4. $q \vee r$, “6, 4'e veya 3'e bölünür” önermesidir. Y, D satırına göre doğrudur.
5. $q \vee \neg p$, “6, 4'e bölünür veya 6 tek sayıdır” önermesidir. İki parçası da yanlıştır, bu yüzden yanlıştır.
:::

## Formüller ve doğruluk tabloları

$\neg p \vee (q \wedge r)$ gibi, harflerden bağlaçlar ve parantezlerle kurulan bir ifade bir formüldür. Her harf bir önermenin yerine geçtiği anda formül bir önerme olur ve doğruluk değeri yalnızca harflerin doğruluk değerlerine bağlıdır. Parantezden tasarruf etmek için $\neg$, kendisinden sonra gelen en küçük parçaya uygulanır: $\neg p \wedge q$, $(\neg p) \wedge q$ demektir ve “ikisi birden değil” $\neg(p \wedge q)$ diye yazılır. Hem $\wedge$ hem $\vee$ içeren bir formülde parantezleri her zaman yazarız, çünkü $p \wedge q \vee r$ iki farklı anlama gelebilir.

$n$ harfli bir formülün doğruluk tablosunda $2^n$ satır vardır. Her harf D ya da Y olabilir ve her yeni harf seçenek sayısını ikiye katlar; @fig:stmt-truth-rows bunu üç harf için ağaçla gösteriyor. Satırları sabit bir sırayla yazarız. İlk harf, satırların ilk yarısında D, ikinci yarısında Y'dir. Sonraki harf, yarı uzunlukta bloklarla değişir ve son harf her satırda değişir. Böylece her satır bir ve yalnızca bir kez gelir ve aynı harfleri içeren iki tablonun satırları aynı sıradadır.

::: figure fig:stmt-truth-rows {fig=f1-truth-rows width=1}
Üç harfli bir formülün neden $2^3 = 8$ satırı olduğu. Ağacın her düzeyi bir harf daha için D ya da Y seçer ve üstten alta her yol doğruluk tablosunun bir satırıdır. Vurgulu yol, $p$ = D, $q$ = Y, $r$ = D satırıdır.
:::

Bir formülün tablosunu doldurmak için ona her parça için bir sütun verin, içeriden dışarıya doğru. Her yeni sütun, bir bağlacın tablosuyla önceki sütunlardan elde edilir.

::: example ex:stmt-xor-table (Veya, ama ikisi birden değil)
$(p \vee q) \wedge \neg(p \wedge q)$ formülü “$p$ veya $q$, ama ikisi birden değil” der. Tablosunda $p \vee q$ için bir sütun, $p \wedge q$ için bir sütun, $\neg(p \wedge q)$ için bir sütun ve bütün formül için son bir sütun vardır:

| $p$ | $q$ | $p \vee q$ | $p \wedge q$ | $\neg(p \wedge q)$ | $(p \vee q) \wedge \neg(p \wedge q)$ |
| --- | --- | --- | --- | --- | --- |
| D | D | D | D | Y | Y |
| D | Y | D | Y | D | D |
| Y | D | D | Y | D | D |
| Y | Y | Y | Y | D | Y |

Formül ancak ve ancak $p$ ile $q$'nun doğruluk değerleri farklıysa doğrudur. Bu bağlacın kendi adı vardır: dışlayan veya. @exr:stmt-xor alıştırması onu inceler.
:::

Örnekteki yöntem mekaniktir, bu yüzden bir program onu yürütebilir. Programın formülün harflerine ve formülün bir satırdaki doğruluk değerini bulmanın bir yoluna ihtiyacı vardır.

::: algorithm alg:truth-table (Bir formülün doğruluk tablosu)
1. $p_1, \dots, p_n$, $A$ formülünün sırayla harfleri olsun
2. $r = 0, 1, \dots, 2^n - 1$ için:
3. | $i = 1, \dots, n$ için: $r$'nin $n$ bit içinde soldan sayılan $i$. biti 0 ise $p_i$'ye D, 1 ise Y değerini verin
4. | harflerin değerlerinden, içeriden dışarıya doğru $A$'nın doğruluk değerini hesaplayın
5. | satırı yazdırın
:::

Bu cildin örneklerindeki Go fonksiyonu, 3. adımın satırlarını kitabın sırasıyla üretir. 0 biti D'yi gösterir, bu yüzden ilk satırda, $r = 0$ için, bütün harfler doğrudur.

```go file=examples/F1/truthtable/truthtable.go region=rows
n := len(letters)
v := make(map[string]bool, n)
for r := 0; r < 1<<n; r++ { // the rows 0, 1, ..., 2^n - 1
    for i, name := range letters {
        bit := (r >> (n - 1 - i)) & 1 // bit i of r, from the left
        v[name] = bit == 0            // 0 stands for T, 1 for F
    }
    visit(v)
}
```

Bir formülün bir satırdaki doğruluk değeri, parçalarına uygulanan bağlaçların tablolarından gelir. Program formülü bir ağaç olarak saklar; her dalda bir bağlaç, her yaprakta bir harf vardır ve ağacı yapraklardan yukarı doğru okur:

```go file=examples/F1/truthtable/truthtable.go region=eval
switch f.Op {
case "var":
    return v[f.Name]
case "~":
    return !f.Left.Eval(v)
case "&":
    return f.Left.Eval(v) && f.Right.Eval(v)
case "|":
    return f.Left.Eval(v) || f.Right.Eval(v)
case "->":
    return !f.Left.Eval(v) || f.Right.Eval(v) // false only for T -> F
default: // "<->"
    return f.Left.Eval(v) == f.Right.Eval(v)
}
```

Paket ayrıca `(p | q) & ~(p & q)` gibi bir formülü metinden okur ve tablosunu yazdırır. Testleri bu bölümün tablolarını ve yasalarını kontrol eder.

## Türkçe sözcükler ve simgeleri

Türkçede üç bağlaç için çok sayıda sözcük vardır. Matematikte “ama”, “her ne kadar” ve “iken” sözcükleri “ve” anlamına gelir: bir karşıtlık duygusu katarlar ve bu karşıtlığın doğruluk değerine etkisi yoktur. “Ne $p$ ne $q$”, $\neg p \wedge \neg q$ demektir.

::: example ex:stmt-translate (Türkçeden simgelere)
$p$, “hava soğuk” ve $q$, “yağmur yağıyor” olsun.

1. “Hava soğuk ama yağmur yağmıyor”, $p \wedge \neg q$ olur.
2. “Hava ne soğuk ne de yağmurlu”, $\neg p \wedge \neg q$ olur.
3. “Hava aynı anda hem soğuk hem yağmurlu değil”, $\neg(p \wedge q)$ olur.
4. “Hava soğuk ya da yağmurlu, ama ikisi birden değil”, @ex:stmt-xor-table içindeki formüldür.

İkinci ve üçüncü cümle birbirinden farklıdır. Soğuk ve kuru bir günde üçüncüsü doğru, ikincisi yanlıştır.
:::

::: pitfall pit:stmt-inclusive-or
Günlük konuşmada “veya” çoğu kez “ikisinden biri, ama ikisi birden değil” anlamına gelir: “çay veya kahve alabilirsiniz”. Matematikte “veya” her zaman ikisinin birden olduğu durumu da kapsar. “$6$ çifttir veya $6$, 3'e bölünür” önermesi doğrudur ve iki parçası da doğru olduğu için doğrudur. Dışlayan veyayı kasteden bir yazar “ama ikisi birden değil” sözlerini ekler.
:::

::: pitfall pit:stmt-negate-inequality
“$a > b$” önermesinin değillemesi “$a \le b$”dir, “$a < b$” değildir. İki gerçek sayı için $a < b$, $a = b$, $a > b$ önermelerinden tek bir tanesi doğrudur ve değilleme diğer iki durumun ikisini de kapsamalıdır. Aynı biçimde, bir $n$ tam sayısı için “$n$ pozitiftir” önermesinin değillemesi “$n$, 0'dır veya negatiftir” önermesidir, “$n$ negatiftir” değildir.
:::

::: check chk:stmt-not-and-or
1. $p$, “$5 < 3$” ve $q$, “$5$ tek sayıdır” olsun. $\neg p$, $p \wedge q$, $p \vee q$ ve $\neg p \wedge \neg q$ önermelerinin doğruluk değerlerini bulun.
2. $p$, $q$, $r$, $s$ harflerini içeren bir formülün doğruluk tablosunda kaç satır vardır? İlk üç satırını ve son satırını yazın.
3. $\neg p \vee q$ formülünün tablosunu yazın.
4. Bir $x$ gerçek sayısı için “$1 \le x \le 2$” önermesini bağlaçlarla ve $x < 1$ ile $x > 2$ önermeleriyle yazın. Sonra değillemesini aynı biçimde yazın.
:::
