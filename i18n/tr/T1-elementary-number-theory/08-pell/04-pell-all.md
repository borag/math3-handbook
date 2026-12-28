---
title: Tüm çözümler
source: content/T1-elementary-number-theory/08-pell/04-pell-all.md
source_hash: "bab1cd17"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pozitif çözümler büyüklüklerine göre sıralanır, bu yüzden bir en küçük çözüm vardır.

::: definition def:pell-fundamental (Esas çözüm)
$x^2 - d y^2 = 1$ denkleminin, $y_1$ değeri en küçük olan $(x_1, y_1)$ pozitif çözümüne **esas çözüm** (fundamental solution) denir. $\varepsilon = x_1 + y_1 \sqrt d$ sayısına da esas çözüm deriz.
:::

::: lean def:pell-fundamental
:::

@lem:pell-sizes gereğince $\varepsilon$, $\mathbb{Z}[\sqrt d]$ içinde normu 1 olan ve 1'den büyük en küçük sayıdır. @thm:pell-from-cf gereğince, periyot uzunluğu $k$ çiftse $(x_1, y_1) = (p_{k-1}, q_{k-1})$, $k$ tek sayıysa $(p_{2k-1}, q_{2k-1})$ olur. Aşağıdaki tablo birkaç örnek verir.

| $d$ | $\sqrt d$ | $k$ | $(x_1, y_1)$ |
| --- | ------ | --- | ------ |
| 2 | $[1; \overline{2}]$ | 1 | $(3, 2)$ |
| 3 | $[1; \overline{1, 2}]$ | 2 | $(2, 1)$ |
| 7 | $[2; \overline{1, 1, 1, 4}]$ | 4 | $(8, 3)$ |
| 13 | $[3; \overline{1, 1, 1, 1, 6}]$ | 5 | $(649, 180)$ |
| 29 | $[5; \overline{2, 1, 1, 2, 10}]$ | 5 | $(9801, 1820)$ |
| 61 | $[7; \overline{1, 4, 3, 1, 2, 2, 1, 3, 4, 1, 14}]$ | 11 | $(1\,766\,319\,049, 226\,153\,980)$ |

::: theorem thm:pell-all-solutions (Tüm çözümler kuvvettir)
$\varepsilon$ esas çözüm olsun. $x^2 - d y^2 = 1$ denkleminin tam sayı çözümleri, şu koşulu sağlayan $(x, y)$ ikilileri ve yalnızca bunlardır:
$$
x + y\sqrt d = \pm \varepsilon^n, \qquad n \in \mathbb{Z} .
$$
Farklı $(\pm 1, n)$ ikilileri farklı çözümler verir. Pozitif çözümler, işaretin $+$ ve $n \geq 1$ olduğu çözümlerdir.
:::

::: proof
@prop:pell-composition gereğince her $\pm\varepsilon^n$ sayısının normu $(\pm 1)^2 N(\varepsilon)^n = 1$'dir. Ayrıca $\varepsilon^{-1} = \varepsilon'$ sayısı $\mathbb{Z}[\sqrt d]$ içinde olduğundan $\pm\varepsilon^n$ de $\mathbb{Z}[\sqrt d]$ içindedir. Tersine, $\alpha = x + y\sqrt d$ sayısının normu 1 olsun. Gerekirse $\alpha$ yerine $-\alpha$ alarak $\alpha > 0$ varsayabiliriz. $\varepsilon > 1$ olduğundan, $\varepsilon^n$ kuvvetleri $n \to \infty$ iken artarak sonsuza ıraksar, $n \to -\infty$ iken azalarak 0'a yakınsar. Bu yüzden $\varepsilon^n \leq \alpha < \varepsilon^{n+1}$ koşulunu sağlayan tek bir $n$ vardır. O zaman $\beta = \alpha \varepsilon^{-n}$ sayısının normu 1'dir ve $1 \leq \beta < \varepsilon$ olur. $\beta > 1$ olsaydı $\varepsilon$'dan küçük bir çözüm olurdu, bu da olanaksızdır. Demek ki $\beta = 1$ ve $\alpha = \varepsilon^n$ olur.

$\pm\varepsilon^n$ sayılarının hepsi farklıdır, çünkü pozitif olanlar $n$ ile birlikte kesin artar. @lem:pell-sizes gereğince pozitif çözümler 1'den büyük olanlardır, yani $n \geq 1$ için $\varepsilon^n$.
:::

::: lean thm:pell-all-solutions
:::

Demek ki çözümlerin grubu $\{\pm 1\} \times \{\varepsilon^n\}$ grubudur, yani mertebesi 2 olan bir grup ile sonsuz bir devirli grubun çarpımıdır. $d = 2$ için her çözüm $\pm(3 + 2\sqrt 2)^n$ biçimindedir ve @fig:pell-composition içindeki resim 1'in yörüngesini gösterir.

## İndirgeme bağıntısı

$n \geq 0$ için $\varepsilon^n = x_n + y_n \sqrt d$ yazın. Böylece $(x_0, y_0) = (1, 0)$ olur ve $(x_1, y_1)$ esas çözümdür. $\varepsilon$ ile çarpmak, $n$'den $n + 1$'e geçişi verir.

::: proposition prop:pell-recurrence (Çözümler için indirgeme bağıntısı)
$n \geq 1$ için şu eşitlikler geçerlidir:
$$
x_{n+1} = x_1 x_n + d y_1 y_n, \qquad y_{n+1} = y_1 x_n + x_1 y_n ,
$$
ayrıca her iki dizi de $u_{n+1} = 2x_1 u_n - u_{n-1}$ bağıntısını sağlar.
:::

::: proof
İlk ikili, $\varepsilon^{n+1} = \varepsilon \cdot \varepsilon^n$ çarpımının açılmış hâlidir. İkincisi için $\varepsilon + \varepsilon' = 2x_1$ ve $\varepsilon \varepsilon' = 1$ olduğundan $\varepsilon^2 = 2x_1 \varepsilon - 1$ olur. Bunu $\varepsilon^{n-1}$ ile çarparsak $\varepsilon^{n+1} = 2x_1 \varepsilon^n - \varepsilon^{n-1}$ elde ederiz. $\sqrt d$ içeren ve içermeyen kısımları karşılaştırmak, $x_n$ ve $y_n$ için indirgeme bağıntısını verir.
:::

::: lean prop:pell-recurrence
:::

$d = 2$ için bağıntı $u_{n+1} = 6u_n - u_{n-1}$ olur. Bu, $x_n = 1, 3, 17, 99, 577, \dots$ ve $y_n = 0, 2, 12, 70, 408, \dots$ değerlerini verir. Terimler $\varepsilon^n$ gibi büyür, bu yüzden çözümler seyrektir: $N$'nin altında yaklaşık $\log N/\log \varepsilon$ tane çözüm vardır.

::: example ex:pell-triangular (Kare üçgensel sayılar)
$n(n+1)/2$ üçgensel sayısı ne zaman bir $m^2$ karesi olur? $n(n+1) = 2m^2$ eşitliğini 4 ile çarpıp 1 ekleyin: $(2n+1)^2 - 8m^2 = 1$. Burada $\sqrt 8 = [2; \overline{1, 4}]$ olduğundan $k = 2$ ve esas çözüm $(p_1, q_1) = (3, 1)$'dir. $(3 + \sqrt 8)^j$ çözümleri $(3, 1)$, $(17, 6)$, $(99, 35)$, $(577, 204)$ ikilileridir ve bunlar $n = 1, 8, 49, 288$ ile sırasıyla $m = 1, 6, 35, 204$ değerlerini verir. Demek ki $1$, $36$, $1225$ ve $41\,616$ hem kare hem üçgensel sayıdır.
:::

::: check chk:pell-all
1. İndirgeme bağıntısıyla $x^2 - 3y^2 = 1$ denkleminin ilk dört pozitif çözümünü listeleyin.
2. $d = 2$ için $(-3, 2)$ bir çözüm müdür? Onu $\pm\varepsilon^n$ biçiminde yazın.
3. $d = 2$ iken her $n$ için $y_n$ sayısının çift olduğunu ispatlayın.
:::
