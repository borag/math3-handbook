---
title: "Değişken katsayılı doğrusal denklemler ve Wronskiyen"
source: content/N4-ordinary-differential-equations/05-variable-coefficients/index.md
source_hash: "b2cddf19"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Salıncakta sallanan bir çocuk dışarıdan itilmez. En alçak noktaya yakınken ayağa kalkar, en yüksek noktalara yakınken çömelir. Bunu her tam salınımda iki kez yapar ve salıncak daha yükseğe çıkar. @fig:lvar-opening bunun bir modelini gösteriyor: sertliği kendi frekansının iki katıyla değişen bir osilatör. Denklem doğrusaldır ama katsayısı zamana bağlıdır ve Bölüm 2'deki yöntemler uygulanamaz.

::: figure fig:lvar-opening {fig=n4-lvar-opening width=0.9}
$y(0) = 1$ ve $y'(0) = 0$ için $y'' + (1 - 0.2\cos 2t) y = 0$ denkleminin $0 \le t \le 60$ aralığındaki çözümü (sürekli çizgi). $1 - 0.2\cos 2t$ sertliği $\pi$ periyoduyla değişir. Bu periyot, serbest salınımın (kesikli çizgi) $2\pi$ periyodunun yarısıdır. Genlik $e^{0.05 t}$ gibi büyür; bunu ince zarf gösterir. Bu, parametrik rezonanstır.
:::

Bu bölüm, sürekli katsayılı $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ sistemini inceler. Genel olarak çözümler için formül yoktur ama çözüm kümesinin yapısı, sabit katsayılı durumdakiyle aynıdır. Çözümler, katsayılar var olduğu sürece vardır. Homojen sistemin çözümleri $n$ boyutlu bir vektör uzayı oluşturur ve bir temel matris bir taban taşır. Bu matrisin determinantı olan Wronskiyen, Abel formülüne uyar ve zorlanmış sistem daha önceki gibi sabitlerin değişimiyle çözülür. İkinci mertebeden denklemlerde bilinen bir çözüm ikincisini verir ve Euler ile Cauchy denklemleri sabit katsayılı denklemlere indirgenir.

Son iki kısım periyodik katsayıları ele alır. Floquet teoremi böyle bir sistemi, periyodik bir koordinat değişimiyle sabit katsayılı bir sisteme indirger. Kararlılığı da tek bir matrisin, yani monodromi matrisinin özdeğerleri belirler. $y'' + Q(t)y = 0$ Hill denklemi için bu matris tek bir sayıya, yani izine indirgenir. Bir program bunu Mathieu denklemi için hesaplar ve @fig:lvar-opening içindeki salıncağın kararsız olduğu bölgeleri çizer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sürekli katsayılı bir doğrusal sistemin çözümlerinin bütün aralıkta var olduğunu ispatlamak ve çözümleri sınırlamak;
- çözümlerin $n$ boyutlu bir uzay oluşturduğunu ispatlamak, temel matrislerle ve esas matris çözümle çalışmak;
- Wronskiyenleri hesaplamak, Abel formülünü kullanmak ve çözümlerin bir temel sistem oluşturup oluşturmadığına karar vermek;
- zorlanmış denklemleri sabitlerin değişimiyle çözmek, değişken katsayılı ikinci mertebeden denklemlerde de;
- mertebe düşürme ile ikinci bir çözüm bulmak ve Euler-Cauchy denklemlerini çözmek;
- Floquet teoremini ifade etmek ve ispatlamak, periyodik bir sistemin kararlılığına Floquet çarpanlarından karar vermek;
- Hill denkleminin kararlılığına monodromi matrisinin izinden karar vermek ve Mathieu denkleminin kararlılık haritasını hesaplamak.

## Ön koşullar

N1, Bölüm 17'den birinci mertebeden doğrusal denklemleri bilmeniz gerekir. A1'den determinantı, bir matrisin tersini ve Cramer kuralını, A2'den Jordan biçimini ve bir Jordan bloğunun kuvvetlerini (@cor:jor-complex, @prop:jor-power, @cor:jor-stability) bilmeniz gerekir. Bölüm 2, matris üstelini, eşlik sistemini ve sabit katsayılar için sabitlerin değişimini verdi (@thm:lsys-variation-constants, @thm:lsys-order-n-basis). Bölüm 3, maksimal çözümü ve büyümesi doğrusal olan alanları verdi (@thm:exu-maximal, @prop:exu-linear-growth). Bölüm 4, Grönwall eşitsizliğini ve bir çözüm boyunca determinantın türevini verdi (@thm:dep-gronwall, @lem:dep-det).
