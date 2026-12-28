---
title: "Binom teoremi"
source: content/S21-counting-and-probability/05-binomial-expansion/index.md
source_hash: "a95579c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$11^2 = 121$, $11^3 = 1331$ ve $11^4 = 14\,641$ sayılarını hesaplayın. Rakamlar, Bölüm 4'teki Pascal üçgeninin satırlarındaki sayılardır. Örüntü sürüyor mu, yani $11^5$ sayısı “1 5 10 10 5 1” mi? Olamaz, çünkü 10 bir rakam değildir. Gerçekte $11^5 = 161051$ olur. Üçgenin satırları neden 11'in kuvvetlerinde karşımıza çıkıyor ve örüntü neden beşinci kuvvette bozuluyor gibi görünüyor?

::: figure fig:bnt-opening {fig=s21-bnt-opening width=0.9}
Pascal üçgeninin 0'dan 5'e kadar olan satırları ve $11^0$ ile $11^5$ arasındaki kuvvetler. $11^4$'e kadar kuvvetin rakamları satırın sayılarıdır. 5. satırda iki sayı iki basamaklıdır ve örüntü bozuluyor gibi görünür.
:::

Cevap @fig:bnt-opening içinde ve tek bir formüldedir. $11 = 10 + 1$ yazın. O zaman $11^n = (10 + 1)^n$ olur ve bu bölümün binom teoremi, her $n$ doğal sayısı için $(a + b)^n$ ifadesinin nasıl açılacağını söyler. Terimlerin önündeki sayılar, Bölüm 3'teki binom katsayılarıdır ve Pascal üçgeninin satırlarını oluştururlar. Böylece teorem, Bölüm 1-4'teki saymayı S15'in cebiriyle birleştirir.

::: note {for=teachers}
@sec:bnt-expand, küçük $n$ değerleri için $(a + b)^n$ ifadesini açar ve benzer terimleri birleştirmeden önce her çarpımın a ve b harflerinden oluşan bir dizgi olduğunu gösterir. @sec:bnt-theorem, binom teoremini iki kez ispatlar: dizgileri sayarak ve Pascal kuralıyla tümevarım yaparak. @sec:bnt-terms, bir açılımın diğer terimleri bulmadan tek bir terimini bulur ve $1.02^{10}$ gibi kuvvetleri tahmin etmek için ilk terimleri kullanır. @sec:bnt-sums, teoremde özel değerler kullanarak binom katsayılarının toplamlarını bulur ve bunları sayma yoluyla da ispatlar. Sık yapılan hatalar şunlardır: $(a + b)^n = a^n + b^n$ yazmak, $(-2x)^3$ gibi bir terimde işareti ya da kuvveti kaybetmek ve bir soru dördüncü terimi istediğinde bir sıra kaymak. Öğrencilerden her hesaptan önce genel terimi yazmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $(a + b)^n$ ifadesinde $a^{n-k} b^k$ teriminin katsayısının neden $\binom{n}{k}$ olduğunu dizgilerle açıklamak;
2. binom teoremini ifade etmek ve onu sayarak ve tümevarımla ispatlamak;
3. $(2x - 3)^5$ gibi bir kuvveti tam olarak açmak;
4. $x^5$ teriminin katsayısı ya da $x$ içermeyen terim gibi bir açılımın tek bir terimini bulmak;
5. $1.02^{10}$ gibi bir kuvveti bir açılımın ilk terimleriyle tahmin etmek;
6. teoremle ve bir sayımla binom katsayılarının toplamlarını bulmak.

## Başlamadan önce

S15'ten parantez açmayı, [[square-of-sum|bir toplamın karesini]] $(a + b)^2 = a^2 + 2ab + b^2$ ve üs kurallarını bilmeniz gerekir. S20'den toplamlar için [[sigma-notation|toplam sembolünü]] ve [[mathematical-induction>|tümevarımla ispatı]] bilmeniz gerekir. @sec:multiplication-principle içinden harflerden oluşan [[letter-string|dizgileri]] ve $n$ elemanlı bir kümenin alt kümelerinin sayısı olan $2^n$ sayısını bilmeniz gerekir. @sec:choosing-subsets içinden [[binomial-coefficient-school|binom katsayılarını]] $\binom{n}{k} = \frac{n!}{k!\,(n - k)!}$ ve onların simetrisini $\binom{n}{k} = \binom{n}{n - k}$ bilmeniz gerekir. @sec:pascals-triangle içinden Pascal kuralını (@thm:pas-rule) $\binom{n}{k} = \binom{n - 1}{k - 1} + \binom{n - 1}{k}$ bilmeniz gerekir.
