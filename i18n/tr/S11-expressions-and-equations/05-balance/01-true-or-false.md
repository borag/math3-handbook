---
title: Doğru mu yanlış mı
source: content/S11-expressions-and-equations/05-balance/01-true-or-false.md
source_hash: "b1c02224"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Şu üç cümleyi okuyun ve her birinin doğru olup olmadığına karar verin.

- $7 + 5 = 12$. Bu doğrudur.
- $3 \cdot 4 = 13$. Bu yanlıştır, çünkü $3 \cdot 4$, $12$'dir.
- $2x + 1 = 7$. Bunu henüz söyleyemeyiz. Bu, $x$ sayısına bağlıdır.

Üçüncü cümle bazı sayılar için doğru, bazıları için yanlıştır. @fig:bal-true-table, $0$ ile $5$ arasındaki sayıları dener. Her sayı için sol taraftaki $2x + 1$ ifadesinin [[value-of-expression|değeri]]ni hesaplarız ve onu sağ taraftaki $7$ ile karşılaştırırız. İki taraf yalnızca bir sütunda aynı değeri verir: $x = 3$.

::: figure fig:bal-true-table {fig=s11-bal-true-table width=0.75}
$2x + 1 = 7$ denkleminin iki tarafı, $x = 0$ ile $5$ arasında. Cümle, iki tarafın da $7$ olduğu gölgeli $x = 3$ sütununda doğrudur. Diğer her sütunda yanlıştır.
:::

## Denklemler ve çözümler

::: definition def:bal-equation (Denklem, bilinmeyen ve çözüm)
İki [[expression|ifade]]nin aynı değere sahip olduğunu söyleyen cümleye **denklem** denir. Denklemde, sayısını bulmak istediğimiz harfe **bilinmeyen** denir. Bir sayıyı bilinmeyenin yerine koyduğunuzda cümle doğru oluyorsa bu sayı denklemin bir **çözüm**üdür.
:::

::: lean def:bal-equation
:::

Buna göre $3$, $2x + 1 = 7$ denkleminin bir çözümüdür, $4$ ise değildir. Ayrıca “$3$ denklemi **sağlar**” deriz. Bir denklemi çözmek, onun bütün çözümlerini bulmak demektir.

İki sayı eşit olmadığında $\ne$ işaretini yazarız ve “eşit değildir” diye okuruz. Örneğin $3 \cdot 4 \ne 13$ ve $x = 4$ için $2x + 1 = 7$ denkleminin iki tarafı $9 \ne 7$ verir.

::: example ex:bal-equations (Denklemler)
Her satır, bilinmeyeni $x$ olan bir denklemdir.

- $x + 4 = 9$. $5$ sayısı bir çözümdür, çünkü $5 + 4 = 9$ doğrudur. $4$ sayısı çözüm değildir, çünkü $4 + 4 = 8 \ne 9$.
- $10 = 2x$. $5$ sayısı bir çözümdür. Bilinmeyen denklemin sağ tarafında da olabilir.
- $x^2 = 9$. $3$ sayısı bir çözümdür, $-3$ de bir çözümdür, çünkü $(-3)^2 = 9$.
:::

$2x + 1$ dizisi bir denklem değildir. “$=$” işareti yoktur, bu yüzden doğru ya da yanlış olabilecek bir şey söylemez. Bu bir ifadedir: bir sayının tarifi. Bir denklem iki ifadeyi yan yana koyar ve değerlerinin aynı olduğunu ileri sürer.

## Bir sayıyı deneyin

Bir sayının çözüm olup olmadığını denemek için her tarafı ayrı ayrı hesaplayın, sonra karşılaştırın. İki tarafı tek bir zincir hâlinde yazmayın.

::: example ex:bal-test (Sayı bir çözüm mü?)
$4$, $3x - 2 = x + 6$ denkleminin bir çözümü mü? Peki $3$?

Adım 1. Sol tarafta bilinmeyenin yerine $4$ koyun: $3 \cdot (4) - 2 = 10$.

Adım 2. Sağ tarafta bilinmeyenin yerine $4$ koyun: $(4) + 6 = 10$.

Adım 3. Karşılaştırın: $10 = 10$, yani $4$ bir çözümdür.

$3$ için: sol taraf $3 \cdot 3 - 2 = 7$, sağ taraf $3 + 6 = 9$ olur. $7 \ne 9$ olduğundan $3$ sayısı bir çözüm değildir.
:::

## “$=$” işareti ne söyler

İki ifade arasındaki “$=$” işareti tek bir şey söyler: bu ifadeler aynı değere sahiptir. Bu, doğru ya da yanlış olabilecek bir iddiadır. Hesap yapma buyruğu değildir ve bir sorudan bir cevaba işaret etmez.

@fig:bal-equals-chain, birçok öğrencinin $3 + 4 + 2$ işlemini hesaplamak için yazdığı bir zinciri okumamızı sağlar. Her “$=$” işareti, iki yanındaki ifadeleri karşılaştırır. İlk işaret $3 + 4$ ile $7 + 2$'nin eşit olduğunu ileri sürer ve bu yanlıştır. İki satırlı yazım öğrencinin kastettiğini söyler ve buradaki her işaret doğrudur.

::: figure fig:bal-equals-chain {fig=s11-bal-equals-chain width=0.7}
Her ifadenin altında değeri, her “$=$” işaretinin altında da yanındaki değerlerin aynı olup olmadığı yazıyor. Tek satırda ilk işaret yanlıştır: $7 \ne 9$. İki satırda ise her işaret doğrudur.
:::

::: pitfall pit:bal-answer-is (“$=$” işareti “cevap şudur” anlamına gelmez)
“$=$” işaretini “cevap şudur” diye okursanız üç tür hata yaparsınız. $3 + 4 = 7 + 2 = 9$ gibi, bir işaretin yanlış olduğu zincirler yazarsınız. $8 = 3 + 5$ ifadesinin ters yazıldığını düşünürsünüz, oysa bu doğrudur: iki taraf da $8$'dir. Ayrıca $8 + 4 = \square + 5$ ifadesindeki kutuyu, $8 + 4$'ün “cevabı” olan $12$ ile doldurursunuz. Kutuda $7$ olmalıdır, çünkü o zaman iki taraf da $12$ olur. Her “$=$” işaretini “ile aynı değere sahiptir” diye okuyun ve iki tarafın aynı değeri verdiğini kontrol edin.
:::

::: check chk:bal-true-false
1. $15 - 6 = 3 \cdot 3$ cümlesi doğru mu?
2. $2$, $5x - 3 = 2x + 3$ denkleminin bir çözümü mü? Peki $1$?
3. Kutuya hangi sayı gelir: $6 + 9 = \square + 10$?
4. $x^2 + 1$ bir denklem midir?
:::
