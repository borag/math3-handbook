---
title: Gerçek sayılar ne yapmalı
source: content/F1-proofs/11-n-to-q/06-reals-preview.md
source_hash: "a22df1c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün her adımı, bir eksikliği gidermek için sayılar ekledi. Tam sayılar çıkarmayı, rasyonel sayılar da bölmeyi onardı. @prop:rationals-gap, $\mathbb{Q}$ kümesinin eksikliğini gösterir: üstten sınırlı bazı kümelerin en küçük üst sınırı yoktur. Gerçek sayılar bu eksikliği giderir. Bu kısım, gerçek sayıların ne yapması gerektiğini sıralar. Gerçek sayıların asıl yeri N1, Bölüm 1'dir. Orada bu liste aksiyom olarak alınır ve sonuçları çıkarılır.

## Liste

$\mathbb{Q}$ kümesini içeren bir $\mathbb{R}$ kümesi istiyoruz. Bu kümenin toplamı, çarpması ve sıralaması rasyonel sayılar üzerinde $\mathbb{Q}$ kümesinin toplamı, çarpması ve sıralamasıyla aynı olmalı. Ayrıca şunlar sağlanmalı:

1. $\mathbb{R}$ bir cisim olmalı: @prop:rat-pair-field-ops içindeki kurallar geçerli olmalı;
2. $\mathbb{R}$ bir sıralı cisim olmalı: sıralama tam olmalı, toplamayla ve pozitif sayılarla çarpmayla uyumlu olmalı;
3. $\mathbb{R}$ tam olmalı: $\mathbb{R}$ içindeki üstten sınırlı her boş olmayan alt kümenin $\mathbb{R}$ içinde bir en küçük üst sınırı olmalı.

Rasyonel sayılar 1. ve 2. özelliğe sahiptir, 3. özelliğe sahip değildir. $\mathbb{R}$ içinde @sec:gaps-in-q kısmındaki $A$ kümesinin bir $b$ en küçük üst sınırı vardır ve N1, $b^2 = 2$ olduğunu ispatlar. Böylece $\sqrt2$ bir gerçek sayı olarak vardır. N1 ayrıca bu üç özelliğin $\mathbb{R}$ kümesini belirlediğini söyler (@prop:reals-unique-field): iki tam ve sıralı cisim, işlemleri ve sıralamayı koruyan birebir örten bir dönüşüm farkıyla aynıdır.

## ℝ kümesini kurmanın iki yolu

N1, $\mathbb{Q}$ kümesinden başlayarak tam ve sıralı bir cisim kurmanın iki yolunu ana çizgileriyle anlatır (@sec:constructions-of-r). İkisi de bu cildin araçlarını kullanır.

Dedekind kesimi (@def:reals-dedekind-cut), rasyonel sayılardan oluşan, boş olmayan, $\mathbb{Q}$ kümesinin tamamı olmayan, her elemanının altındaki her rasyonel sayıyı içeren ve en büyük elemanı olmayan bir kümedir. $A$ kümesi negatif rasyonel sayılarla birlikte bir kesimdir ve $\sqrt2$ sayısını temsil eder. Bir gerçek sayı bir kesimdir, sıralama kümelerin kapsamasıdır ve bir kesim kümesinin en küçük üst sınırı onların birleşimidir. Yani gerçek sayılar rasyonel sayı kümeleridir ve tamlık, Bölüm 4'teki birleşimden gelir.

Rasyonel sayılardan oluşan bir Cauchy dizisi, terimleri birbirine yaklaşan bir dizidir. @fig:rationals-gap içindeki iki zincir de böyledir. Böyle iki dizinin farkı 0'a yakınsarsa bu diziler denktir ve bir gerçek sayı bir denklik sınıfıdır. Yani gerçek sayılar bir bölüm kümesidir. Bu küme, bu bölümde $\mathbb{Z}$ ve $\mathbb{Q}$ kümelerinin kurulduğu yöntemle kurulur.

Sonsuz ondalık gösterimler okul düzeyine yakın üçüncü bir modeldir. Uzun bölme her rasyonel sayıya bir ondalık açılım verir ve sonsuz bir ondalık gösterim, ilk $n$ basamağının yaklaştığı gerçek sayıyı adlandırır. Burada da bir denklik devreye girer: $0.4999\ldots$ ve $0.5000\ldots$ aynı gerçek sayıyı adlandırır, çünkü her $n$ için farkları $10^{-n}$ değerinden küçüktür.

## Her adımın bedeli

Her yeni sistem bir özellik kazanır ve bir özellik kaybeder. $\mathbb{Z}$ çıkarmayı kazanır ve iyi sıralama ilkesini kaybeder: negatif tam sayılar kümesinin en küçük elemanı yoktur. $\mathbb{Q}$ bölmeyi kazanır ve ayrıklığı kaybeder: hiçbir rasyonel sayı, $x$ sayısından sonra gelen sayı değildir. $\mathbb{R}$ tamlığı kazanır ve sayılabilirliği kaybeder: Bölüm 10'a göre $\mathbb{N}$, $\mathbb{Z}$ ve $\mathbb{Q}$ sayılabilirdir, $\mathbb{R}$ değildir. S23'teki karmaşık sayılara atılan bir adım daha, $-1$ sayısının karekökünü kazanır ve sıralamayı kaybeder: $\mathbb{C}$ üzerinde işlemleriyle uyumlu hiçbir tam sıralama yoktur.

::: check chk:nq-reals
1. Listedeki üç özellikten hangisi $\mathbb{Q}$ için sağlanmaz ve bunu hangi küme gösterir?
2. $\frac12$ rasyonel sayısı hangi Dedekind kesimidir?
3. $0.999\ldots$ ve $1$ sayılarının neden aynı gerçek sayıyı adlandırdığını açıklayın.
:::
