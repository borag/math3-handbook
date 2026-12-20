---
title: Gerçek sayılar sayılamazdır
source: content/N1-calculus/01-real-numbers/07-reals-uncountable.md
source_hash: "e49ae178"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, Bölüm 10, bir küme sonluysa ya da elemanları, her elemanın göründüğü bir $x_1, x_2, x_3, \dots$ dizisi olarak sıralanabiliyorsa o kümeye sayılabilir der. Doğal sayılar, tam sayılar ve rasyonel sayılar sayılabilirdir. F1, rasyonel sayıları kesirlerden oluşan bir ızgara üzerinde zikzak çizerek sıralar. Gerçek sayılar sayılabilir değildir. Georg Cantor bunu 1874'te iç içe aralıklarla ispatladı [@cantor1874]. Bu, daha çok bilinen 1891 tarihli köşegen yönteminden on yedi yıl öncesidir. Biz onun ilk ispatının fikrini izliyoruz.

::: theorem thm:reals-uncountable (Gerçek sayılar sayılamazdır)
Gerçek sayılardan oluşan her $x_1, x_2, x_3, \dots$ dizisi için $[0, 1]$ aralığında, dizinin terimi olmayan bir gerçek sayı vardır. Yani $[0, 1]$ ve $\mathbb{R}$ sayılamazdır.
:::

::: proof
$I_n$ aralığının uzunluğu $3^{-n}$ olan ve $x_n \notin I_n$ koşulunu sağlayan iç içe $I_0 \supseteq I_1 \supseteq I_2 \supseteq \dots$ kapalı aralıklarını kuruyoruz. $I_0 = [0, 1]$ olsun. $I_{n-1} = [a, b]$ aralığının kurulduğunu varsayalım. Onu üç kapalı üçte bire bölelim:
$$ [a, a + h], \quad [a + h, a + 2h], \quad [a + 2h, b], \qquad h = (b - a)/3 . $$
Üçte birlerden ikisi yalnızca bir noktada buluşur, birinci ile sonuncu ise hiç buluşmaz. Bu yüzden $x_n$ noktası üçte birlerin en çok ikisinde bulunur. $I_n$, $x_n$'yi içermeyen en soldaki üçte bir olsun.

$I_n$ aralıkları iç içe, kapalı ve sınırlıdır. $n \ge 1$ için $3^{-n} < 1/n$ olduğundan @cor:reals-one-over-n gereğince uzunlukları her $\varepsilon > 0$ sayısından küçük olur. @prop:reals-nested-intervals gereğince bu aralıkların tek bir $y$ ortak noktası vardır ve $y \in [0, 1]$ olur. Her $n$ için $y \in I_n$ ve $x_n \notin I_n$ olduğundan $y \neq x_n$ olur. Yani $y$, dizinin terimi değildir.

Hiçbir dizi $[0, 1]$ aralığının tamamını sıralayamaz ve $[0, 1]$ sonsuzdur, bu yüzden $[0, 1]$ sayılamazdır. Sayılabilir bir kümenin her alt kümesi sayılabilirdir (F1, Bölüm 10). Bu yüzden $\mathbb{R}$ de sayılamazdır.
:::

::: lean thm:reals-uncountable
:::

::: example ex:reals-uncountable-run (İspatın bir liste üzerinde işleyişi)
Liste $0.2$, $0.5$, $0.35$, $0.39$ ile başlasın. $x_1 = 0.2$ sayısı $[0, \tfrac13]$ içinde yer alır, bu yüzden $I_1 = [\tfrac13, \tfrac23]$ olur. Sonra $x_2 = 0.5$ sayısı, $I_1$ aralığının ortadaki üçte biri $[\tfrac49, \tfrac59]$ içinde yer alır, bu yüzden $I_2 = [\tfrac13, \tfrac49]$ olur, yani en soldaki üçte bir. Sonra $x_3 = 0.35$ sayısı $I_2$ aralığının birinci üçte biri $[\tfrac{9}{27}, \tfrac{10}{27}]$ içinde yer alır, bu yüzden $I_3 = [\tfrac{10}{27}, \tfrac{11}{27}] \approx [0.3704, 0.4074]$ olur. Son olarak $x_4 = 0.39$ sayısı $I_3$ aralığının ikinci üçte biri içinde yer alır, bu yüzden $I_4 = [\tfrac{30}{81}, \tfrac{31}{81}] \approx [0.3704, 0.3827]$ olur. Listenin tamamının ürettiği $y$ sayısı $I_4$ içinde yer alır, bu yüzden dört terimin hepsinden farklıdır. @fig:reals-uncountable-thirds dört adımı çiziyor.
:::

::: figure fig:reals-uncountable-thirds {fig=n1-uncountable-thirds width=1}
Cantor'un yönteminin $x_1 = 0.2$, $x_2 = 0.5$, $x_3 = 0.35$, $x_4 = 0.39$ listesi üzerindeki işleyişi. Her satır, büyütülmüş ve üçte birlere bölünmüş bir aralığı gösterir. Tutulan üçte bir (renkli), listenin noktasını (dolu nokta) içermeyen en soldaki üçte birdir ve sonraki satır onu büyütür. Tutulan üçte birler, her $x_n$ sayısından farklı bir sayıya yaklaşır.
:::

İspat, tamlığı @prop:reals-nested-intervals aracılığıyla kullanır ve buna ihtiyaç duyar. Aynı kurulum $\mathbb{Q}$ içinde, bütün rasyonel sayıların bir listesiyle işletilirse, ortak rasyonel noktası olmayan iç içe aralıklar verir. Bu bir çelişki değildir. Yalnızca $\mathbb{Q}$ içindeki iç içe aralıkların kesişiminin boş olabileceğini bir kez daha gösterir.

F1, Bölüm 10, 0 ve 1'lerden oluşan dizilerin kümesinin sayılamaz olduğunu köşegen yöntemiyle ispatlar. Aynı fikir ondalık gösterimler için de işler. $[0, 1]$ içindeki sayılardan oluşan bir listeden, $n$. ondalık basamağı $x_n$ sayısının $n$. ondalık basamağından farklı olan bir sayı kurun. 0 ve 9 basamaklarından kaçının, böylece @sec:nested-intervals kısmındaki $0.999\dots = 1$ sorunu ortaya çıkmaz. @exr:reals-diagonal ayrıntıları soruyor.

$\mathbb{Q}$ sayılabilir, $\mathbb{R}$ sayılamaz olduğundan irrasyonel sayılar sayılamazdır. Bunlar bir dizi oluştursaydı, iki listeden sırayla terim alarak onu $\mathbb{Q}$ listesiyle birleştirebilirdik. Bu, $\mathbb{R}$'nin tamamını sıralardı. Yani sayma anlamında hemen her gerçek sayı irrasyoneldir, her aralık rasyonel sayılar içerse bile.

::: check chk:reals-uncountable
1. @ex:reals-uncountable-run içindeki işlemi $x_5 = 0.38$ ile sürdürün. $I_5$, $I_4$ aralığının hangi üçte biridir?
2. $x_n$ noktası üçte birlerin neden ikisinde bulunabilir ama üçünde birden bulunamaz?
3. $q \in \mathbb{Q}$, $q \ge 0$ olmak üzere $x^2 = q$ denklemlerinin bütün gerçek köklerinin kümesi sayılabilir mi?
:::
