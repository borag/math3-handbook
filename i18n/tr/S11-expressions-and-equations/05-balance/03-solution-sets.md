---
title: Çözüm kümeleri
source: content/S11-expressions-and-equations/05-balance/03-solution-sets.md
source_hash: "f2319597"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Hangi sayılar $x^2 = 9$ denklemini sağlar? $3$ sayısı sağlar, çünkü $3 \cdot 3 = 9$. Orada durursanız bir çözümü gözden kaçırırsınız. @fig:bal-square-table, $-4$ ile $4$ arasındaki tam sayıların karelerini listeliyor. $9$ değeri iki kez görünür: $x = 3$ ve $x = -3$ için, çünkü $(-3) \cdot (-3) = 9$.

::: figure fig:bal-square-table {fig=s11-bal-square-table width=0.75}
$-4$ ile $4$ arasındaki tam sayıların kareleri. Çerçeveli iki sütun, karesi $9$ olan sayıları gösterir: $-3$ ve $3$.
:::

Bir denklemin bir, iki, daha fazla çözümü olabilir ya da hiç çözümü olmayabilir. Bir denklemi çözmek, çözümlerin hepsini bulmak demektir. Bu yüzden bütün bu topluluğa bir ad vermemiz gerekir.

## Bütün çözümlerin kümesi

::: definition def:bal-solution-set (Çözüm kümesi)
Bir denklemin **çözüm kümesi**, o denklemin bütün çözümlerinin kümesidir. Bir kümeyi, elemanlarını küme parantezleri içine yazarak gösteririz.
:::

::: lean def:bal-solution-set
:::

$2x + 1 = 7$ denkleminin çözüm kümesi $\{3\}$'tür; bu, tek elemanlı bir kümedir. $x^2 = 9$ denkleminin çözüm kümesi $\{-3, 3\}$'tür. Küme parantezleri içindeki elemanların sırası önemli değildir, bu yüzden $\{3, -3\}$ aynı kümedir.

Bir kümenin hiç elemanı da olmayabilir. Ona boş küme deriz ve $\{\ \}$ diye yazarız; bu, içinde hiçbir şey olmayan bir küme parantezi çiftidir. @fig:bal-sets, dört çözüm kümesini sayı doğruları üzerinde gösteriyor.

::: figure fig:bal-sets {fig=s11-bal-sets width=0.9}
Dört denklemin çözüm kümeleri. Noktalar çözümleri gösterir. $x + 1 = x$ için olan doğruda hiç nokta yoktur. $x + x = 2x$ için olan doğru baştan sona işaretlidir, çünkü her sayı bir çözümdür.
:::

::: example ex:bal-four-sets (Dört tür çözüm kümesi)
Adım 1. $x + 2 = 5$. $3$ sayısı bir çözümdür ve başka herhangi bir sayı için sol taraf $5$ değildir. Çözüm kümesi $\{3\}$'tür.

Adım 2. $x^2 = 9$. Çözümler $3$ ve $-3$ sayılarıdır. Çözüm kümesi $\{-3, 3\}$'tür.

Adım 3. $x + 1 = x$. Hiçbir sayı çözüm değildir. Çözüm kümesi $\{\ \}$'tür.

Adım 4. $x + x = 2x$. Her sayı bir çözümdür. Çözüm kümesi bütün sayıların kümesidir.
:::

Son denklem, $x + x$ ve $2x$ ifadelerinin [[equivalent-expressions|denk ifadeler]] olduğunu söyler. İki tarafı denk ifadeler olan bir denklem her sayı için doğrudur. Böyle denklemlerle Bölüm 12'de yeniden karşılaşacaksınız.

## Özel kümeler için ispatlar

Bir tablo bazı sayıları denetler. Bir kümenin bütün çözümleri içerdiğinden ve başka hiçbir şey içermediğinden emin olmak için her sayı için geçerli bir gerekçeye ihtiyacımız vardır.

::: proposition prop:bal-no-solution (Hiçbir sayı $x + 1 = x$ denklemini sağlamaz)
$x + 1 = x$ denkleminin çözüm kümesi $\{\ \}$'tür.
:::

::: proof
Herhangi bir $x$ sayısı alın. Sol taraf olan $x + 1$, sağ taraf olan $x$'ten $1$ fazladır. Aralarındaki fark $1$ olan iki sayı eşit değildir. Bu yüzden cümle her sayı için yanlıştır ve hiçbir sayı çözüm değildir.
:::

::: lean prop:bal-no-solution
:::

@fig:bal-never, bazı sayılar için iki tarafı gösteriyor. Sol satır her zaman sağ satırın $1$ önündedir. Bir terazide sol kefede her zaman bir birim fazla vardır, bu yüzden sol kefe hep aşağı iner.

::: figure fig:bal-never {fig=s11-bal-never width=0.75}
$x + 1 = x$ denkleminin iki tarafı. Her sütunda sol taraf sağ taraftan $1$ fazladır, bu yüzden hiçbir sütunda eşitlik yoktur.
:::

::: proposition prop:bal-two-solutions ($x^2 = 9$ denkleminin çözümleri)
$x^2 = 9$ denkleminin çözüm kümesi $\{-3, 3\}$'tür.
:::

::: proof
Önce, $3^2 = 9$ ve $(-3)^2 = 9$ olduğundan iki sayı da çözümdür. Şimdi başka çözüm olmadığını gösterelim. $0$'a eşit veya daha büyük bir $x$ sayısı alın. $x$, $3$'ten büyükse $x \cdot x$, $3 \cdot 3 = 9$'dan büyüktür. $x$, $3$'ten küçükse $x \cdot x$, $9$'dan küçüktür. Demek ki $0$'a eşit veya daha büyük olan tek çözüm $3$'tür. Negatif bir $x$ sayısının karesi, pozitif $-x$ sayısının karesiyle aynıdır. Bu yüzden negatif bir $x$ çözümü için $-x$ pozitif bir çözüm olur ve bu çözüm $3$ olmalıdır. O hâlde $x = -3$ olur.
:::

::: lean prop:bal-two-solutions
:::

::: pitfall pit:bal-one-is-enough (Bütün çözümleri bulun)
Bir çözüm bulduğunuzda iş her zaman bitmiş olmaz. $x^2 = 9$ denkleminin iki çözümü vardır ve $3$ bunlardan yalnızca biridir. Durmadan önce şunu sorun: başka bir sayı cümleyi doğru yapabilir mi? $x^2 = 9$ için negatif sayıyı deneyin.
:::

::: pitfall pit:bal-zero-is-not-empty (Çözümün olmaması, çözümün $0$ olması demek değildir)
$x + 1 = x$ denkleminin hiç çözümü yoktur. Çözüm kümesi $\{\ \}$'tür ve içinde hiçbir şey yoktur. $\{0\}$ kümesi farklıdır: bu küme $0$ sayısının bir çözüm olduğunu söyler. Ama $0 + 1 = 1 \ne 0$ olduğundan $0$ bir çözüm değildir. $\{\ \}$ yazın ya da “çözüm yok” deyin. $x = 0$ yazmayın.
:::

::: check chk:bal-sets
1. $x + 4 = 4$ denkleminin çözüm kümesini yazın.
2. $x^2 = 16$ denkleminin çözüm kümesini yazın.
3. $x - 2 = x$ denkleminin çözüm kümesini yazın.
4. $\{0\}$ ile $\{\ \}$ aynı mıdır? Açıklayın.
:::
