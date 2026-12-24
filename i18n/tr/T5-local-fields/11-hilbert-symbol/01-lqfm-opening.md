---
title: "Koniğin nerede bir noktası vardır?"
source: content/T5-local-fields/11-hilbert-symbol/01-lqfm-opening.md
source_hash: "543ec9fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şu denklemi alalım:
$$ x^2 + y^2 = 3z^2 . $$ {#eq:lqfm-opening}
$(0, 0, 0)$ her zaman bir çözümdür, bu yüzden bundan sonra bir *sıfır* ya da bir *nokta*, en az bir koordinatı $0$ olmayan bir çözümdür. $(x, y, z)$ bir sıfırsa $c \neq 0$ için $(cx, cy, cz)$ de bir sıfırdır. Demek ki $\mathbb{Q}_p$'deki bir sıfır, koordinatları $\mathbb{Z}_p$'de olan ve bunlardan en az biri $p$'ye bölünmeyen bir ilkel sıfır verir. $\mathbb{Q}$'nun yerlerini tek tek gözden geçiriyoruz.

*Gerçek sayılar.* $(\sqrt3, 0, 1)$ bir sıfırdır.

*$p > 3$ asalları.* $p$ modülünde, $z = 1$ olan bir sıfır arıyoruz. $x^2$ ifadesi $p$ modülünde $\frac{p + 1}2$ değer alır ve $3 - y^2$ de $\frac{p + 1}2$ değer alır. Bunlar birlikte $p$'den çoktur, dolayısıyla $x^2 \equiv 3 - y^2$ olan $x$ ve $y$ vardır. $3 \not\equiv 0$ olduğundan bunlardan biri bir birimdir ve $2x$ ya da $2y$ türevi bir birimdir. Öteki değişkenleri olduğu gibi bırakıyoruz ve @prop:lhen-newton gereğince bu değişkeni değiştirerek $\mathbb{Z}_p$'de bir sıfır elde edebiliyoruz. $p = 5$ için $5$ modülünde $x = 2$, $y = 2$ alabiliriz, çünkü $4 + 4 = 8 \equiv 3$'tür.

*$3$ asalı.* $(x, y, z)$, $\mathbb{Z}_3$'te bir ilkel sıfır olsun. O zaman $x^2 + y^2 \equiv 0 \pmod 3$ olur. $3$ modülünde kareler $0$ ve $1$'dir, dolayısıyla $3$, $x$'i ve $y$'yi böler. Şimdi $9$, $3z^2$'yi böler, dolayısıyla $3$, $z$'yi de böler. Bu bir çelişkidir ve $\mathbb{Q}_3$'te hiçbir sıfır yoktur.

*$2$ asalı.* $(x, y, z)$, $\mathbb{Z}_2$'de bir ilkel sıfır olsun. $-3 \equiv 1 \pmod 4$ olduğundan $x^2 + y^2 + z^2 \equiv 0 \pmod 4$ olur. Kareler $4$ modülünde $0$ ya da $1$'dir. Demek ki $4$ modülünde toplam, tek sayı olan koordinatların sayısıdır ve bu sayı $1$, $2$ ya da $3$'tür. Bu, $4$ modülünde $0$ değildir ve $\mathbb{Q}_2$'de hiçbir sıfır yoktur.

$2$ ve $3$'e @eq:lqfm-opening denkleminin *kötü yerleri* diyoruz. Hiçbir rasyonel sıfır olmadığını görmek için tek bir kötü yer yeter.

::: example ex:lqfm-minus-one ($x^2 + y^2 = -z^2$ denklemi)
$\mathbb{R}$ üzerinde hiçbir sıfır yoktur, çünkü sol taraf negatif değildir ve sağ taraf pozitif değildir. $p = 2$ için yukarıdaki akıl yürütme aynı $x^2 + y^2 + z^2$ toplamıyla işler. Tek sayı olan bir $p$ asalı için aynı sayımla $x^2 + y^2 \equiv -1$ olan $x$ ve $y$ buluruz ve bu sıfır yükseltilir. Demek ki kötü yerler $2$ ve $\mathbb{R}$'dir.
:::

İki örnekte de iki kötü yer vardı ve $\mathbb{R}$ de bir yer sayılır. @fig:lqfm-opening içindeki son iki satır $\mathbb{R}$'yi $2$ ile ve $\mathbb{R}$'yi $3$ ile gösterir. Birinci satırın, yani $x^2 + y^2 = 5z^2$'nin $\mathbb{Q}$'da $(2, 1, 1)$ sıfırı vardır, dolayısıyla hiçbir yer kötü değildir. Kötü yerlerin sayısı her zaman çift sayı mıdır? Evet. Bu, Hilbert'in bir teoremidir ve Bölüm 12 onu ispatlar. Demek ki biri dışında bütün yerleri kontrol etmişsek son yerdeki cevabı biliriz.

Böyle bir teoremi ispatlamak için cevaplarla hesap yapmanın bir yolu gerekir. Bir $v$ yerindeki cevabı bir işaret olarak yazıyoruz. $a, b \in \mathbb{Q}^\times$ için şöyle olsun:
$$ (a, b)_v = \begin{cases} 1 & \text{eğer } z^2 = ax^2 + by^2 \text{ denkleminin şu cisimde bir sıfırı varsa: } \mathbb{Q}_v , \\ -1 & \text{yoksa.} \end{cases} $$ {#eq:lqfm-sign}
Burada $v$ bir $p$ asalıdır ya da $\mathbb{Q}_\infty = \mathbb{R}$ olmak üzere $v = \infty$'dur. @eq:lqfm-opening denklemi $x^2 = 3z^2 - y^2$'dir. Demek ki onun $v$'deki işareti $(3, -1)_v$'dir ve bunun $v = 2$ ile $v = 3$ için $-1$, öteki bütün $v$'ler için $1$ olduğunu bulduk. Kötü yerlerin sayısının çift sayı olması, bütün işaretlerin çarpımının $1$ olması demektir.

$bb'$'nün işareti, $b$ ve $b'$'nün işaretlerine nasıl bağlıdır? Çarpımın işareti, işaretlerin çarpımıdır. @sec:lqfm-symbol kısmındaki ispat, kuadratik genişlemelerden gelen normları kullanır. Bundan önce kuadratik formların, her cisim üzerinde geçerli olan biraz cebiri gerekir.

::: check chk:lqfm-opening
1. $x^2 + y^2 = 3z^2$'nin $7$ modülünde, $z = 1$ olan bir sıfırını bulun. $\mathbb{Z}_7$'de bir sıfır elde etmek için hangi koordinatı düzeltebilirsiniz?
2. $3$'ün $x^2 + y^2 = -3z^2$ için kötü bir yer olduğunu, $2$'nin ise olmadığını gösterin. İpucu: $-7$, $\mathbb{Q}_2$'de bir karedir.
3. Hangi asallar $x^2 + y^2 = 15z^2$'nin kötü yerleri olabilir? Tek sayı olanlar için karar verin. O zaman Hilbert teoremi $2$ hakkında ne söyler?
:::
