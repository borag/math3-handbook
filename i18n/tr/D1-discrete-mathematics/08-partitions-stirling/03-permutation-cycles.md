---
title: Permütasyonlar ve devirleri
source: content/D1-discrete-mathematics/08-partitions-stirling/03-permutation-cycles.md
source_hash: "d4738e8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, $[n]$ kümesinin bir $\sigma$ permütasyonunu $\sigma(1) \sigma(2) \cdots \sigma(n)$ kelimesi olarak yazdı (@def:permutation). $[8]$ kümesinin bir permütasyonu olan $\sigma = 4\,7\,1\,3\,8\,6\,2\,5$ permütasyonunu alın ve $i \to \sigma(i)$ oklarını izleyin. 1'den 4'e, sonra 3'e gideriz ve sonra 1'e geri döneriz. 2'den 7'ye gider ve 2'ye geri döneriz. 5'ten 8'e gider ve geri döneriz, 6 ise kendisine gider. Böylece $\sigma$, elemanları @fig:ptn-cycles içindeki gibi dört kapalı halka üzerinde dolaştırır. Bu kısım, sonlu bir kümenin her permütasyonunun kümeyi böyle halkalara ayırdığını ispatlar ve permütasyonları halka sayılarına göre sayar.

::: figure fig:ptn-cycles {fig=d1-permutation-cycles width=0.9}
Solda: $[8]$ kümesinin $\sigma = 4\,7\,1\,3\,8\,6\,2\,5$ permütasyonu, her $i$'nin altında $\sigma(i)$ ile. Sağda: $i \to \sigma(i)$ okları dört devir oluşturur: $(1\,4\,3)$, $(2\,7)$, $(5\,8)$ ve sabit nokta $(6)$.
:::

## Devirler

$\sigma$, sonlu bir $A$ kümesinin bir permütasyonu olsun; $\sigma$'nın $i$ kez uygulanmasını $\sigma^i$ ile gösterin, $\sigma^0$ birim fonksiyon olsun. $a \in A$ olsun. $a, \sigma(a), \sigma^2(a), \dots$ elemanlarının hepsi sonlu $A$ kümesinde bulunur, bu yüzden bunlardan ikisi eşittir, örneğin $i < j$ için $\sigma^i(a) = \sigma^j(a)$. $\sigma$ birebir olduğundan soldan $i$ kez $\sigma$'yı sadeleştirebiliriz ve $\sigma^{j-i}(a) = a$ buluruz. Demek ki $\sigma^\ell(a) = a$ olan en küçük bir $\ell \ge 1$ tam sayısı vardır. $a, \sigma(a), \dots, \sigma^{\ell-1}(a)$ elemanlarının hepsi birbirinden farklıdır: $0 \le i < j < \ell$ için $\sigma^i(a) = \sigma^j(a)$ olsaydı, aynı sadeleştirme $0 < j - i < \ell$ için $\sigma^{j-i}(a) = a$ verirdi ve bu, $\ell$ seçimine aykırı olurdu.

::: definition def:cycle-decomposition (Devirler ve devir ayrışımı)
$\sigma$, sonlu bir $A$ kümesinin bir permütasyonu olsun, $a \in A$ olsun ve $\ell \ge 1$, $\sigma^\ell(a) = a$ olan en küçük tam sayı olsun. $\sigma$'nın $a$ üzerinden geçen devri $(a \; \sigma(a) \; \cdots \; \sigma^{\ell-1}(a))$ listesidir ve $\ell$ onun uzunluğudur. Uzunluğu 1 olan bir devir, $\sigma$'nın bir sabit noktasıdır. $\sigma$'nın **devir ayrışımı** (cycle decomposition), farklı devirlerinin yan yana yazılmış listesidir.
:::

::: lean def:cycle-decomposition
:::

@fig:ptn-cycles içindeki $\sigma$'nın devir ayrışımı $(1\,4\,3)(2\,7)(5\,8)(6)$'dır. 4 üzerinden geçen devir $(4\,3\,1)$'dir; bu, başka bir başlangıçla aynı halkadır. Biri diğerinin döndürülmüşü olan iki devri aynı sayarız. Her $\sigma$ için tek bir kelime elde etmek üzere her devri en küçük elemanıyla başlatın ve devirleri ilk elemanlarına göre sıralayın. Bu standart biçimdir ve yukarıdaki örnek bu biçimdedir.

::: theorem thm:cycle-decomposition-unique (Devir ayrışımları tektir)
$\sigma$, sonlu bir $A$ kümesinin bir permütasyonu olsun.

1. $\sigma$'nın devirlerinin eleman kümeleri $A$'nın bir bölüntüsünü oluşturur. Her $(a_1 \; a_2 \; \cdots \; a_\ell)$ devrinde $\sigma$, her $a_i$'yi $a_{i+1}$'e ve $a_\ell$'yi $a_1$'e gönderir.
2. $\sigma$'nın devir ayrışımı, devirlerin sırası ve her devrin döndürülmesi farkıyla tektir.
3. Tersine, $A$'nın her bölüntüsü ve her blok üzerinde seçilen her devirli sıra için, devirleri bu sıralarla bu bloklar olan tek bir permütasyon vardır.
:::

::: proof
1. $b = \sigma^i(a)$ olan bir $i \ge 0$ varsa $a \approx b$ yazın. Bu bağıntı $i = 0$ ile yansıyandır ve $\sigma^j(\sigma^i(a)) = \sigma^{i+j}(a)$ olduğundan geçişkendir. Simetriktir: $b = \sigma^i(a)$ olsun ve $\ell$, $a$ üzerinden geçen devrin uzunluğu olsun. $m \ell \ge i$ olacak biçimde bir $m$ seçin. O zaman $\sigma^{m\ell - i}(b) = \sigma^{m\ell}(a) = a$ olur. Demek ki $\approx$ bir denklik bağıntısıdır ve $a$'nın sınıfı, devrinin kümesi olan $\{a, \sigma(a), \dots, \sigma^{\ell-1}(a)\}$ kümesidir. @thm:equivalence-partition gereğince bu kümeler $A$'nın bir bölüntüsünü oluşturur. $\sigma$'nın bir devir üzerindeki kuralı, devrin tanımıdır.

2. $a$ üzerinden geçen devir yalnızca $\sigma$'ya ve $a$'ya bağlıdır. Aynı sınıftan başka bir $b$ elemanı üzerinden geçen devir $(b \; \sigma(b) \; \cdots)$'dir, yani $a$ üzerinden geçen devrin bir döndürülmüşüdür. Demek ki her biri döndürme farkıyla belirli olan devirlerin kümesi, $\sigma$ tarafından belirlenir.

3. Bloklar devirli sıralarıyla verilsin. $\sigma(a)$, $a$'nın kendi bloğunda ondan sonra gelen eleman olsun; sonuncudan sonra ilk eleman gelir. $a$'yı kendisinden önceki elemana gönderen fonksiyon bir terstir, bu yüzden $\sigma$ bir permütasyondur ve devirleri, verilen sıralarla verilen bloklardır. Bu devirleri olan her permütasyon, madde 1 gereğince her $a$'yı kendisinden sonraki elemana gönderir, yani bu $\sigma$'dır.
:::

::: lean thm:cycle-decomposition-unique
:::

Bir permütasyon devirleriyle belirlenir, bu yüzden bir permütasyonu devirleriyle de yazabiliriz. $3\,1\,2$ kelimesi ve $(1\,3\,2)$ devirleri $[3]$ kümesinin aynı permütasyonunu adlandırır. Devirler bazı olguları okumayı kolaylaştırır. $\sigma$'nın tersi her devri geriye doğru çalıştırır, bu yüzden @fig:ptn-cycles içindeki $\sigma$ için $\sigma^{-1} = (1\,3\,4)(2\,7)(5\,8)(6)$ olur. $\sigma^m$ kuvveti, ancak ve ancak $m$ her devir uzunluğunun bir katıysa birim fonksiyondur; bizim $\sigma$ için böyle en küçük $m$ 6'dır.

$\sigma$'nın devirlerinin uzunlukları toplamı $n$'dir. Büyükten küçüğe sıralanınca bunlar $n$'nin bir tam sayı bölüntüsünü (@def:integer-partition), yani $\sigma$'nın devir tipini oluşturur. @fig:ptn-cycles içindeki $\sigma$'nın devir tipi $3 + 2 + 2 + 1$'dir.

## Birinci tür Stirling sayıları

::: definition def:stirling-first (Birinci tür Stirling sayıları)
$n, k \ge 0$ tam sayılar olsun. $[n]$ kümesinin tam olarak $k$ devri olan permütasyonlarının sayısına **birinci tür Stirling sayısı** (Stirling number of the first kind) denir ve bu sayı $c(n, k)$ ile gösterilir.
:::

::: lean def:stirling-first
:::

$[0]$ kümesinin boş permütasyonunun devri yoktur, bu yüzden $c(0, 0) = 1$ ve $n \ge 1$ için $c(n, 0) = 0$'dır. $n$ devri olan tek permütasyon birim permütasyondur, bu yüzden $c(n, n) = 1$'dir. Her permütasyonun belli sayıda devri vardır, bu yüzden toplama ilkesi ve @thm:count-permutations şunu verir:
$$ \sum_{k=0}^{n} c(n, k) = n! . $$
Başka kitaplar $c(n, k)$ sayısına işaretsiz birinci tür Stirling sayısı der ve işaretli olanı $(-1)^{n-k} c(n, k)$ ile yazar. Biz yalnızca işaretsiz sayıları kullanırız.

::: theorem thm:stirling-first-recurrence ($c(n, k)$ için indirgeme bağıntısı)
Her $n, k \ge 1$ tam sayısı için şu eşitlik geçerlidir:
$$ c(n, k) = (n - 1) \, c(n - 1, k) + c(n - 1, k - 1) . $$ {#eq:ptn-first-rule}
:::

::: proof
$[n]$ kümesinin $k$ devirli permütasyonlarını, $n$'yi içeren devirlerine göre ayırın.

$n$ bir sabit nokta ise $(n)$ devrini çıkarın. Geriye $[n - 1]$ kümesinin $k - 1$ devirli bir permütasyonu kalır ve böyle her permütasyon bir kez ortaya çıkar. Bu, $c(n - 1, k - 1)$ permütasyon verir.

$n$, uzunluğu en az 2 olan bir devir üzerindeyse $n$'yi devrinden çıkarın: $n$'den önceki eleman şimdi $n$'den sonraki elemana gider. Sonuç olan $\tau$, $[n - 1]$ kümesinin $k$ devirli bir permütasyonudur. Tersine, böyle bir $\tau$'dan bu türden bir permütasyonu, $n$'yi bir devirde bir $i \in [n - 1]$ elemanının hemen arkasına koyarak, yani $\sigma(i) = n$ ve $\sigma(n) = \tau(i)$ alarak elde ederiz. $i$ için $n - 1$ seçenek $n - 1$ farklı permütasyon verir. Bu türden her $\sigma$, kendi $\tau$ permütasyonundan ve $n$'den önceki eleman olan $i$ ile tam bir kez ortaya çıkar. Bu, $(n - 1) \, c(n - 1, k)$ permütasyon verir ve toplama ilkesi iki durumu toplar.
:::

::: lean thm:stirling-first-recurrence
:::

Bu kural @eq:ptn-second-rule kuralından tek bir yerde ayrılır: ağırlık sütun numarası $k$ değil, satır numarası $n - 1$'dir. $n \le 7$ için satırlar şunlardır:

| $n$ | $c(n, 1)$ | $c(n, 2)$ | $c(n, 3)$ | $c(n, 4)$ | $c(n, 5)$ | $c(n, 6)$ | $c(n, 7)$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | | | | | | |
| 2 | 1 | 1 | | | | | |
| 3 | 2 | 3 | 1 | | | | |
| 4 | 6 | 11 | 6 | 1 | | | |
| 5 | 24 | 50 | 35 | 10 | 1 | | |
| 6 | 120 | 274 | 225 | 85 | 15 | 1 | |
| 7 | 720 | 1764 | 1624 | 735 | 175 | 21 | 1 |

İlk sütun $(n - 1)!$'dir, yani tek devirli permütasyonların sayısıdır (@exr:ptn-one-cycle).

## Artan faktöriyel

::: definition def:rising-factorial (Artan faktöriyel)
Bir $x$ sayısı ve bir $n \ge 0$ tam sayısı için $x^{\overline{n}} = x (x + 1) \cdots (x + n - 1)$ ifadesine **artan faktöriyel** (rising factorial) denir. Bu, $x$'ten başlayıp 1'er artan $n$ çarpanın çarpımıdır ve $x^{\overline{0}} = 1$'dir.
:::

::: lean def:rising-factorial
:::

::: proposition prop:ptn-rising-expansion (Artan faktöriyel ve devirler)
Her $n \ge 0$ tam sayısı için şu eşitlik geçerlidir:
$$ x^{\overline{n}} = \sum_{k=0}^{n} c(n, k) \, x^k . $$ {#eq:ptn-rising}
:::

::: proof
$n$ üzerinden tümevarım kullanın. $n = 0$ için iki taraf da 1'dir. $n \ge 1$ olsun ve formülün $n - 1$ için doğru olduğunu varsayın. O zaman şu eşitlik geçerlidir:
$$ x^{\overline{n}} = x^{\overline{n-1}} \, (x + n - 1) = \sum_{k} c(n - 1, k) \, x^{k+1} + (n - 1) \sum_{k} c(n - 1, k) \, x^k . $$
Sağ taraftaki $x^k$'nin katsayısı $c(n - 1, k - 1) + (n - 1) \, c(n - 1, k)$'dir ve $k \ge 1$ için bu, @eq:ptn-first-rule gereğince $c(n, k)$'dir. $k = 0$ için katsayı $(n - 1) \, c(n - 1, 0) = 0 = c(n, 0)$'dır.
:::

::: lean prop:ptn-rising-expansion
:::

Örneğin $x (x + 1) (x + 2) = x^3 + 3x^2 + 2x$ tablonun 3. satırını verir. $x = 1$ ile @eq:ptn-rising, $\sum_k c(n, k) = n!$ toplamını yeniden verir.

::: remark rem:ptn-two-kinds (İki tür birlikte)
@eq:ptn-rising içinde $x$ yerine $-x$ yazın. $(-x)^{\overline{n}} = (-1)^n x^{\underline{n}}$ olduğundan $x^{\underline{n}} = \sum_k (-1)^{n-k} c(n, k) \, x^k$ buluruz. Yani birinci türün işaretli sayıları azalan faktöriyelleri kuvvetlere çevirir ve @prop:powers-by-falling-factorials gereğince ikinci türün sayıları kuvvetleri azalan faktöriyellere çevirir. İki üçgen, matris olarak birbirinin tersidir: $\sum_k S(n, k) \, (-1)^{k-m} c(k, m)$ toplamı $m = n$ için 1, diğer durumlarda 0'dır.
:::

::: check chk:ptn-cycles
1. $[5]$ kümesinin $3\,1\,2\,5\,4$ permütasyonunu standart biçimde devirleriyle yazın.
2. Tablonun 4. satırını kullanarak $c(5, 2)$ değerini hesaplayın.
3. $x^{\overline{4}}$ ifadesini açın ve tablonun 4. satırıyla karşılaştırın.
:::
