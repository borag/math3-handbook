---
title: Aynı değerleri veren tablolar
source: content/S11-expressions-and-equations/04-same-expressions/01-tables-that-agree.md
source_hash: "fa83fd88"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

A makinesi $2(x + 3)$, B makinesi de $2x + 6$ hesaplar. İlk deneme, daha fazla girdi denemektir. @fig:sam-machine-table, açılıştaki üç makineyi tek bir [[table-of-values|değer tablosu]] içinde bir araya getirir.

::: figure fig:sam-machine-table {fig=s11-sam-machine-table width=0.75}
Yedi girdi için $2(x + 3)$, $2x + 6$ ve $2x + 3$ ifadelerinin değerleri. Boyalı iki satırın değerleri her sütunda aynıdır. Son satır her sütunda onlardan farklıdır.
:::

A ve B'nin satırları yedi girdinin hepsi için aynı değerleri verir. Bu güçlü bir kanıttır ama bir ispat değildir, çünkü sayılar hiçbir tablonun alamayacağı kadar çoktur. Bunun gerekçesi [[distributive-law|dağılma özelliğidir]]. A makinesi $x + 3$ ifadesinin iki kopyasını oluşturur. @fig:sam-tiles, bu iki kopyayı cebir karolarıyla gösterir, sonra aynı karoları türlerine göre ayırır.

::: figure fig:sam-tiles {fig=s11-sam-tiles width=0.75}
(a) $x + 3$ ifadesinin iki kopyası. (b) Aynı karolar türlerine göre ayrılmış: 2 uzun karo ve 6 birim karo. Hiçbir karo eklenmez ya da çıkarılmaz, bu yüzden toplamlar her $x$ uzunluğu için eşittir.
:::

Resimde uzun karonun uzunluğu kullanılmaz. Bu yüzden $2(x + 3)$ ve $2x + 6$, her $x$ sayısı için aynı değere sahiptir. Buna bir ad veririz.

::: definition def:sam-equivalent (Denk ifadeler)
İki ifade, harfin yerine koyduğunuz her sayı için aynı değeri veriyorsa **denk**tir. İfadelerde birden fazla harf varsa, harflere verilen her sayı seçimi için aynı değeri vermeleri gerekir.
:::

::: lean def:sam-equivalent
:::

$2(x + 3) = 2x + 6$ yazarız ve bununla iki tarafın denk olduğunu kastederiz. İki denk ifade arasında “$=$” bulunan bir cümle her sayı için doğrudur. Bölüm 5, “$=$” işaretini başka bir biçimde, yalnızca bazı sayılar için doğru olan bir denklem için kullanır. Cümlenin çevresindeki sözcükler hangisini kastettiğimizi söyler.

::: example ex:sam-equivalent-pairs (Denk ifadeler)
Her ikili denktir. Gerekçe, sayıların bir özelliği ya da kısa yazımın anlamıdır.

- $x + x$ ve $2x$: $x$'in iki kopyası, $x$'in $2$ katıdır.
- $3(a + b)$ ve $3a + 3b$: her $a$ ve her $b$ için dağılma özelliği.
- $x \cdot x$ ve $x^2$: $x^2$ kısa yazımı $x \cdot x$ demektir.
- $x + 1$ ve $1 + x$: bir toplamın terimlerinin sırası toplamı değiştirmez.
:::

::: example ex:sam-not-equivalent (Denk değil)
$2(x + 3)$ ve $2x + 3$ ifadeleri denk değildir. $x = 0$ için birincisi $6$, ikincisi $3$ olur. @fig:sam-machine-table içinde her sütunda farklıdırlar. C makinesi 3'ü iki katına çıkarmayı unutur.
:::

Bir tablo, iki ifadenin denk olmadığını söyleyebilir: değerlerin farklı olduğu tek bir sütun yeterlidir. Bir tablo, iki ifadenin denk olduğunu söyleyemez. Sonraki uyarı bunun nedenini gösterir.

::: pitfall pit:sam-table-not-proof (Aynı değerleri veren bir tablo ispat değildir)
$x$ ile $x + x(x - 1)(x - 2)(x - 3)$ ifadelerini karşılaştırın. $x = 0, 1, 2, 3$ için parantezlerden biri sıfır olur, bu yüzden çarpım sıfırdır ve iki değer aynı olur. $x = 4$ için birinci ifade $4$, ikinci ifade $4 + 4 \cdot 3 \cdot 2 \cdot 1 = 28$ olur. Değerlerin aynı olduğu dört sütun hiçbir şeyi ispatlamadı. Değerlerin hep aynı çıkması ispat değildir. Yalnızca bir ispat aramak için iyi bir nedendir.
:::

::: check chk:sam-agree
1. $3(x - 2)$ ve $3x - 6$ ifadelerinin $x = 0, 1, 2, 3$ için bir tablosunu yapın. İki satırın değerleri aynı mı?
2. $x + x + x$ ve $x^3$ denk midir? Bir gerekçe verin.
3. İki ifade $x = 1, 2, \ldots, 10$ için aynı değerleri veriyor. Denk olduklarını söyleyebilir misiniz?
:::
