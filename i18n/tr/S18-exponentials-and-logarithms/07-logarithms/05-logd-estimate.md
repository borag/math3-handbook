---
title: "Logaritmaları elle tahmin etmek"
source: content/S18-exponentials-and-logarithms/07-logarithms/05-logd-estimate.md
source_hash: "3d2063ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Logaritmaları, kuvvetleri karşılaştırarak hesap makinesi olmadan da yaklaşık olarak bulabiliriz. Bu yöntem bir hesap makinesini kontrol etmenin hâlâ en hızlı yoludur ve bazı logaritmaların rasyonel olmadığının ispatına götürür.

## Bir logaritmayı iki kesir arasına almak

::: proposition prop:logd-estimate (Bir logaritma ve bir kesir)
$b > 1$ ve $y > 0$ olsun, $p$ ve $q$ da $q \ge 1$ olan tam sayılar olsun. O zaman ancak ve ancak $b^p < y^q$ ise $\frac{p}{q} < \log_b y$ olur. Aynısı $<$ yerine $>$ ya da $=$ ile de geçerlidir.
:::

::: proof
Tabanı $b > 1$ olan logaritma fonksiyonu artandır (@thm:logd-inverse) ve $x \mapsto b^x$ fonksiyonu da artandır. Bu yüzden ancak ve ancak $b^{p/q} < b^{\log_b y} = y$ ise $\frac{p}{q} < \log_b y$ olur. @prop:logd-compare önermesine göre bu, ancak ve ancak $b^p < y^q$ ise geçerlidir. Aynı adımlar $>$ ve $=$ için de işler.
:::

Demek ki iki tam sayı kuvvetinin her karşılaştırması bir logaritma için bir sınır verir. Yalnızca çarpma yapmamız yeter.

::: example ex:logd-log2-3
$\log_2 3$ sayısını iki kesir arasına alın.

(a) $3^2 = 9 > 8 = 2^3$. $p = 3$ ve $q = 2$ ile @prop:logd-estimate önermesi $\log_2 3 > \frac{3}{2}$ sonucunu verir.

(b) $3^5 = 243 < 256 = 2^8$. $p = 8$ ve $q = 5$ ile $\log_2 3 < \frac{8}{5}$ sonucunu verir.

Yani $1.5 < \log_2 3 < 1.6$ olur. Daha iyi sınırlar için daha büyük kuvvetler gerekir: $3^{12} = 531\,441 > 524\,288 = 2^{19}$ eşitsizliği $\log_2 3 > \frac{19}{12} \approx 1.5833$ sonucunu verir. Bir hesap makinesi $\log_2 3 = 1.58496\ldots$ verir.
:::

::: example ex:logd-log2
$\log 2$ sayısını iki kesir arasına alın. Burada $b = 10$ ve $y = 2$ olduğundan 10'un kuvvetlerini 2'nin kuvvetleriyle karşılaştırırız. $10^3 = 1000 < 1024 = 2^{10}$ olduğundan $\log 2 > \frac{3}{10}$ buluruz. $10^4 = 10\,000 > 8192 = 2^{13}$ olduğundan $\log 2 < \frac{4}{13} \approx 0.3077$ buluruz. Yani $0.3 < \log 2 < 0.308$ olur.
:::

@fig:logd-squeeze, $\log_2 3$ için sınırları bir sayı doğrusu üzerinde gösteriyor. Birbirine yakın her kuvvet çifti, logaritmaya yakın bir kesir verir.

::: figure fig:logd-squeeze {fig=s18-logd-squeeze width=1}
$\log_2 3 = 1.58496\ldots$ çevresindeki kesirler. (a) İlk sınırlar: $3^2 > 2^3$ eşitsizliğinden $\frac{3}{2}$ ve $3^5 < 2^8$ eşitsizliğinden $\frac{8}{5}$. (b) Uzunluğu $0.005$ olan bir parçaya yakınlaştırma: $3^{12} > 2^{19}$ eşitsizliğinden $\frac{19}{12}$ ve $3^{41} < 2^{65}$ eşitsizliğinden $\frac{65}{41}$.
:::

## Kesir olmayan bir logaritma

$\log_2 3$ için sınırlar giderek yaklaşır ama hiçbir kesir ona eşit olmaz.

::: proposition prop:logd-irrational (3'ün 2 tabanına göre logaritması irrasyoneldir)
$\log_2 3$ sayısı rasyonel değildir.
:::

::: proof
$\log_2 3 = \frac{p}{q}$ olduğunu varsayalım; burada $p$ ve $q \ge 1$ doğal sayılardır. $2 < 3$ olduğundan @prop:logd-estimate önermesi $\log_2 3 > 1$ sonucunu verir, yani $p > q \ge 1$. @prop:logd-estimate önermesini $=$ işaretiyle kullanırsak $2^p = 3^q$ buluruz. $p \ge 1$ olduğundan sol taraf çift sayıdır. Sağ taraf tek sayıların çarpımı olduğundan tek sayıdır. Çift sayı hiçbir zaman tek sayıya eşit olmaz. Bu yüzden varsayım yanlıştır ve $\log_2 3$ rasyonel değildir.
:::

Aynı ispat birçok logaritma için işler. Örneğin $\log 2$ rasyonel değildir: $\log 2 = \frac{p}{q}$ olsaydı $p \ge 1$ olmak üzere $10^p = 2^q$ çıkardı. 5 sol tarafı böler ama sağ tarafı bölmez (@exr:logd-irrational-log2).

::: pitfall pit:logd-calculator-fraction
Bir öğrenci şöyle diyor: “Hesap makinem $\log_2 3 = 1.584962501$ gösteriyor. Bu, $\frac{1\,584\,962\,501}{1\,000\,000\,000}$ kesridir, yani $\log_2 3$ rasyonel bir sayıdır.” Ekran yuvarlanmış bir değer gösterir. @prop:logd-irrational önermesine göre $\log_2 3$'ün ondalık gösterimi sonsuza kadar gider ve devirli değildir. Ekrandaki kesir $\log_2 3$ sayısına yakındır ama ona eşit değildir.
:::

## Beşliler ve oktavlar

Müzikte, bir oktav arayla duran iki notanın frekansları $2 : 1$ oranındadır. Bir beşli arayla duran iki notanın frekansları $3 : 2$ oranındadır. Bir notadan başlayın ve beşli beşli yukarı çıkın. 12 beşliden sonra frekans $\left(\frac{3}{2}\right)^{12} \approx 129.7$ ile çarpılmış olur. Bu, yedi oktav olan $2^7 = 128$ sayısına yakındır ama ona eşit değildir.

$m$. beşli için $t_m$, $2^{t_m} = \left(\frac{3}{2}\right)^m$ koşulunu sağlayan üs olsun. O zaman $t_m$, $m$ beşlinin kaç oktavı kapladığını sayar. @fig:logd-fifths, $t_0, t_1, \ldots, t_{12}$ sayılarını bir sayı doğrusu üzerinde gösteriyor. $t_{12} \approx 7.02$ noktası 7'nin biraz ilerisindedir.

::: figure fig:logd-fifths {fig=s18-logd-fifths width=1}
On iki beşli ve yedi oktav. Doğrunun yukarısındaki işaretler, $m = 0, 1, \ldots, 12$ için $2^{t_m} = \left(\frac{3}{2}\right)^m$ olan $t_m$ üslerini yaklaşık $0.585$ adımlarla gösterir. Doğrunun altındaki işaretler $0, 1, \ldots, 7$ oktavlarını gösterir. On ikinci beşli yaklaşık $7.02$ noktasına, yedinci oktavın biraz ilerisine düşer.
:::

$m \ge 1$ tane beşli, $n$ bir doğal sayı olmak üzere tam $n$ oktavı kaplayabilir mi? O zaman $\left(\frac{3}{2}\right)^m = 2^n$ olur, yani $3^m = 2^{m + n}$. Yine sol taraf tek, sağ taraf çifttir. Demek ki hiçbir beşli zinciri tam olarak kapanmaz. Piyanolar oktavı $2^{1/12}$ oranlı 12 eşit adıma böler ve beşli olan $1.5$ yerine 7 adımı, yani $2^{7/12} \approx 1.4983$ değerini kullanır. Küçük hata, 12 notalık kapalı bir çemberin bedelidir.

::: check chk:logd-estimate
1. $\log_2 5$ için bir sınır vermek üzere $5^2 = 25 < 32 = 2^5$ eşitsizliğini kullanın. Bu alt sınır mı, üst sınır mı?
2. $\log 3$ için bir sınır vermek üzere $3^4 = 81 < 100 = 10^2$ eşitsizliğini kullanın.
3. $\log_2 8$ neden rasyoneldir de $\log_2 3$ değildir?
4. $\left(\frac{3}{2}\right)^{12}$ sayısı $2^7$ sayısından büyük mü, küçük mü? $3^{12}$ ile $2^{19}$ sayılarını karşılaştırın.
:::
