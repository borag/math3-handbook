---
title: Tamlık aksiyomu
source: content/N1-calculus/01-real-numbers/03-completeness-axiom.md
source_hash: "58bcf1fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rasyonel sayılar @def:reals-ordered-field içindeki bütün kurallara uyar ve yine de @prop:reals-rationals-gap içindeki boşluk onlarda vardır. Demek ki boşluk bir aritmetik ya da sıralama meselesi değildir. Bir küme meselesidir: üstten sınırlı bir rasyonel sayı kümesinin en küçük üst sınırı olmayabilir. Tamlık aksiyomu, $\mathbb{R}$ içinde bunun hiçbir zaman olmadığını söyler.

## Üst sınırlar ve supremum

F1, Bölüm 6, herhangi bir sıralı kümede üst sınırları ve en küçük üst sınırları tanımlar. Tanımları bir $F$ sıralı cismi için hatırlatır ve öbür taraf için gerekli sözcükleri ekleriz.

::: definition def:reals-bounded (Sınırlı kümeler)
$A$, bir $F$ sıralı cisminin bir alt kümesi olsun. Her $a \in A$ için $a \le b$ ise $b$ sayısı $A$'nın bir üst sınırıdır. Her $a \in A$ için $a \ge b$ ise $b$ sayısı $A$'nın bir alt sınırıdır. $A$ kümesinin bir üst sınırı varsa $A$ **üstten sınırlı**dır (bounded above); bir alt sınırı varsa **alttan sınırlı**dır (bounded below); ikisi de varsa $A$ bir **sınırlı küme**dir (bounded set).
:::

::: lean def:reals-bounded
:::

::: definition def:reals-supremum (Supremum)
$A$, bir sıralı cismin alt kümesi olsun. $s$ sayısı $A$'nın bir üst sınırıysa ve $A$'nın her $b$ üst sınırı için $s \le b$ ise $s$ sayısına $A$'nın **supremum**u denir. Bunu $s = \sup A$ diye yazarız.
:::

::: lean def:reals-supremum
:::

Demek ki supremum, en küçük üst sınırdır. Bir kümenin en fazla bir supremumu vardır: $s$ ve $s'$ ikisi de supremum ise $s'$ bir üst sınır olduğu için $s \le s'$ olur, aynı nedenle $s' \le s$ olur, dolayısıyla $s = s'$ bulunur. Supremum $A$ içinde yer alırsa, $A$'nın en büyük elemanıdır, yani onun maksimumu $\max A$ olur.

::: definition def:reals-infimum (Infimum)
$t$ sayısı $A$'nın bir alt sınırıysa ve $A$'nın her $b$ alt sınırı için $t \ge b$ ise $t$ sayısına $A$'nın **infimum**u denir. Bunu $t = \inf A$ diye yazarız. $\inf A$, $A$ içinde yer alırsa $A$'nın minimumu $\min A$ olur.
:::

::: lean def:reals-infimum
:::

::: example ex:reals-sup-examples (Supremumlar ve infimumlar)
1. Boş olmayan sonlu bir kümenin bir maksimumu ve bir minimumu vardır, bunlar da onun supremumu ve infimumudur. $A = \{3, -1, 7, 2\}$ için $\sup A = 7$ ve $\inf A = -1$ olur.
2. $A = \{ 1 - 1/n : n = 1, 2, 3, \dots \} = \{ 0, \tfrac{1}{2}, \tfrac{2}{3}, \tfrac{3}{4}, \dots \}$ olsun. Her eleman 1'den küçüktür, bu yüzden 1 bir üst sınırdır. $b < 1$ olan hiçbir sayı üst sınır değildir: $1/n < 1 - b$ olur olmaz $1 - 1/n$ elemanı $b$'den büyük olur. Böylece $\sup A = 1$ olur ve 1 sayısı $A$ içinde olmadığından $A$'nın maksimumu yoktur. İnfimumu $0 = \min A$ olur. @fig:reals-sup-inf bu türden bir kümeyi çiziyor.
3. $\{x \in \mathbb{Q} : x < 5\}$ kümesinin supremumu 5'tir ve küme alttan sınırlı olmadığı için infimumu yoktur.
4. Her sayı boş kümenin bir üst sınırıdır, bu yüzden boş kümenin supremumu yoktur.
:::

::: figure fig:reals-sup-inf {fig=n1-sup-inf width=1}
Sayı doğrusu üzerinde noktalarla çizilmiş sınırlı bir $A$ kümesi. Üst sınırları sağa doğru bir ışını, alt sınırları sola doğru bir ışını doldurur. Supremum, üst sınırlar ışınının sol ucudur. İnfimum ise alt sınırlar ışınının sağ ucudur. Burada $\sup A$, $A$ içinde değildir, $\inf A$ ise $A$ içindedir.
:::

İkinci maddedeki akıl yürütme, ancak @sec:archimedean kısmında ispatlayacağımız bir olguyu kullanır: her pozitif $\varepsilon$ için $1/n < \varepsilon$ olan bir $n$ vardır. Örneği burada resim için kullanıyoruz; @cor:reals-one-over-n onu bir ispata dönüştürür.

## Aksiyom

::: definition def:reals-complete-field (Tam ve sıralı cisim)
Bir $F$ sıralı cisminin üstten sınırlı ve boş olmayan her alt kümesinin $F$ içinde bir supremumu varsa $F$'ye **tam ve sıralı cisim** (complete ordered field) denir.
:::

::: lean def:reals-complete-field
:::

@prop:reals-rationals-gap gereğince $\mathbb{Q}$ bir tam ve sıralı cisim değildir. Bir tam ve sıralı cismin varlığını cildin başlangıç noktası olarak alırız.

::: definition def:reals-real-numbers (Gerçek sayılar)
$\mathbb{R}$ ile gösterilen **gerçek sayı** (real number) sistemi bir tam ve sıralı cisimdir. Elemanları gerçek sayılardır.
:::

::: lean def:reals-real-numbers
:::

Bu tanım, bu bölümde ispatlamadığımız iki olgu ister: bir tam ve sıralı cisim vardır ve herhangi iki tam ve sıralı cisim, elemanlarının yeniden adlandırılması farkıyla aynıdır. @sec:constructions-of-r bir tanesini $\mathbb{Q}$'dan kurar ve ikinci olguyu @prop:reals-unique-field olarak ifade eder. Bundan sonra $\mathbb{R}$ hakkında kullandığımız tek şey A1'den O4'e kadar olan aksiyomlar ve tamlıktır. Bu ciltteki gerçek sayılara dair her olgu, bunlardan çıkan bir teoremdir.

Tamlık üst sınırlar için ifade edilmiştir ama alt sınırları bedavaya verir. Doğruyu 0 etrafında ters çevirin.

::: proposition prop:reals-inf-exists (İnfimumlar vardır)
$\mathbb{R}$'nin alttan sınırlı ve boş olmayan her $A$ alt kümesinin bir infimumu vardır ve $\inf A = -\sup(-A)$ olur. Burada $-A = \{ -a : a \in A \}$ kümesidir.
:::

::: proof
@prop:reals-order-rules içindeki madde 2 gereğince, ancak ve ancak $-b$ sayısı $-A$'nın bir üst sınırı ise $b$ sayısı $A$'nın bir alt sınırıdır. Bu yüzden $-A$ boş değildir ve üstten sınırlıdır, dolayısıyla bir $s$ supremumu vardır. O zaman $-s$, $A$'nın bir alt sınırıdır. $b$, $A$'nın herhangi bir alt sınırı ise $-b$, $-A$'nın bir üst sınırıdır, bu yüzden $s \le -b$ olur ve $-s \ge b$ bulunur. Böylece $-s$ en büyük alt sınırdır.
:::

::: lean prop:reals-inf-exists
:::

## Supremuma yakın

Supremum, aşağı itilemeyen bir üst sınırdır. Onu sola doğru herhangi bir $\varepsilon > 0$ kadar kaydırırsanız yeni nokta bir üst sınır olmaz, yani kümenin bir elemanı onu geçer. Cildin ispatları supremumu bu biçimde kullanır. @fig:reals-sup-approx bunu bir küme için çiziyor.

::: proposition prop:reals-sup-approx (Yaklaşım özelliği)
$A$, $\mathbb{R}$'nin boş olmayan bir alt kümesi olsun ve $s$, $A$'nın bir üst sınırı olsun. O zaman, ancak ve ancak her $\varepsilon > 0$ için $a > s - \varepsilon$ olan bir $a \in A$ varsa $s = \sup A$ olur.
:::

::: proof
$s = \sup A$ ve $\varepsilon > 0$ olsun. $s - \varepsilon$ sayısı $s$'den küçüktür, bu yüzden $A$'nın bir üst sınırı değildir. Dolayısıyla bir $a \in A$ için $a > s - \varepsilon$ olur.

Tersine, koşul sağlansın ve $b$, $A$'nın bir üst sınırı olsun. $b < s$ ise $\varepsilon = s - b$ alın. Bir $a \in A$ için $a > s - \varepsilon = b$ olur ve bu, $b$'nin seçimiyle çelişir. Demek ki $b \ge s$ olur ve $s$ en küçük üst sınırdır.
:::

::: lean prop:reals-sup-approx
:::

::: figure fig:reals-sup-approx {fig=n1-sup-approx width=1}
$\sup A = 1$ olan $A = \{1 - 1/n\}$ için yaklaşım özelliği. Her $\varepsilon$ için $A$'nın bir elemanı $1 - \varepsilon$ ile 1 arasındaki bandın içinde yer alır. (a) $\varepsilon = 0.3$: $3/4$ elemanı bandın içindedir. (b) $\varepsilon = 0.1$: bant daha incedir ve içindeki ilk eleman $10/11$'dir.
:::

::: example ex:reals-sup-approx-numbers (Özellik sayılarla)
$A = \{1 - 1/n\}$ ve $\varepsilon = 0.1$ için $1 - 1/n > 0.9$ gerekir, yani $n > 10$. $1 - 1/11 = 10/11 \approx 0.909$ elemanı bandın içindeki ilk elemandır. $\varepsilon = 0.001$ için $n > 1000$ gerekir. $\varepsilon$ ne kadar küçük olursa olsun, $A$'nın bir elemanının 1'e uzaklığı $\varepsilon$'dan küçüktür ve hiçbir eleman 1'in üstünde değildir.
:::

İnfimumun ayna özelliği şudur: bir $t$ alt sınırı için, ancak ve ancak her $\varepsilon > 0$ için $a < t + \varepsilon$ olan bir $a \in A$ varsa $t = \inf A$ olur.

::: pitfall pit:reals-sup-not-max
Supremum kümenin bir elemanı olmak zorunda değildir ve üstten sınırlı bir kümenin en büyük elemanı olmayabilir. $A$ sonlu değilse ya da $\sup A \in A$ olduğunu göstermediyseniz “$a$, $A$'nın en büyük elemanı olsun” demek bir hatadır. Bunun yerine kullanılacak doğru araç yaklaşım özelliğidir: $\sup A$'ya istediğiniz kadar yakın elemanlar verir.
:::

::: check chk:completeness-axiom
1. $\{ (-1)^n / n : n = 1, 2, 3, \dots \}$ kümesinin $\sup$ ve $\inf$ değerlerini bulun. Hangisi kümenin içindedir?
2. $\mathbb{N}$ alttan sınırlı mıdır? Üstten sınırlı mıdır?
3. $A = \{ x \in \mathbb{R} : 0 < x < 1 \}$ ve $\varepsilon = 0.01$ olsun. $a > \sup A - \varepsilon$ olan bir $a \in A$ bulun.
:::
