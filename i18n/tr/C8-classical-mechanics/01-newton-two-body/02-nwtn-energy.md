---
title: "Momentum ve enerji"
source: content/C8-classical-mechanics/01-newton-two-body/02-nwtn-energy.md
source_hash: "df90958a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Newton denklemlerini genel olarak kapalı biçimde çözemeyiz. Ama durumun bazı fonksiyonları her hareket boyunca sabit kalır ve her biri bir bilinmeyeni ortadan kaldırır. Bu kısım bunlardan ikisini bulur [@arnold1989, §§3, 10]. Sistemin, kütleleri $m_i > 0$ olan $N$ noktası vardır ve toplam kütlesi $m = m_1 + \dots + m_N$'dir.

## Doğrusal momentum

::: definition def:nwtn-linear-momentum (Doğrusal momentum)
$\mathbf{P} = \sum_i m_i \mathbf{x}_i'$ vektörüne sistemin **doğrusal momentum**u (linear momentum) denir. Sistemin kütle merkezi $\mathbf{X} = \frac{1}{m} \sum_i m_i \mathbf{x}_i$'dir.
:::

::: lean def:nwtn-linear-momentum
:::

Bu, bir yoğunluğun yerine sonlu sayıda noktadaki kütleyle, @def:centre-of-mass tanımındaki [[centre-of-mass|kütle merkezi]]dir. $m\mathbf{X}' = \mathbf{P}$ ve Newton denklemleri gereğince $\mathbf{P}' = \sum_i \mathbf{F}_i$ olduğundan momentum, toplam kuvvete eşit bir hızla değişir.

::: proposition prop:nwtn-momentum (Momentumun korunumu)
Sistemin her durumunda $\mathbf{F}_1 + \dots + \mathbf{F}_N = \mathbf{0}$ olsun. O zaman $\mathbf{P}$ her hareket boyunca sabittir ve kütle merkezi düzgün hareket eder: $\mathbf{X}(t) = \mathbf{X}(0) + t\mathbf{P}/m$. Varsayım iki durumda geçerlidir:

1. kuvvetler çiftler hâlinde gelir: $\mathbf{F}_{ji} = -\mathbf{F}_{ij}$ ile $\mathbf{F}_i = \sum_{j \ne i} \mathbf{F}_{ij}$;
2. bütün $\mathbf{b} \in \mathbb{R}^3$ için $U(\mathbf{x}_1 + \mathbf{b}, \dots, \mathbf{x}_N + \mathbf{b}) = U(\mathbf{x}_1, \dots, \mathbf{x}_N)$ olan, $C^2$ sınıfından bir $U$ fonksiyonu için $\mathbf{F}_i = -\partial U / \partial \mathbf{x}_i$'dir.
:::

::: proof
$\mathbf{P}' = \sum_i \mathbf{F}_i = \mathbf{0}$'dır, dolayısıyla $\mathbf{P}$ ve $\mathbf{X}' = \mathbf{P}/m$ sabittir. 1. durumda toplamın $\mathbf{F}_{ij}$ ve $\mathbf{F}_{ji}$ terimleri birbirini götürür. 2. durumda $U$ için olan özdeşliğin $\mathbf{b}$'ye göre türevini $\mathbf{b} = \mathbf{0}$'da alın. Zincir kuralı $\sum_i \partial U / \partial \mathbf{x}_i = \mathbf{0}$ verir.
:::

::: lean prop:nwtn-momentum
:::

Durum 1, Newton'un üçüncü yasasıdır. @prop:nwtn-galilean-invariance önermesinden çıkmaz, dolayısıyla ek bir doğa yasasıdır. Potansiyeli olan kuvvetler için 2. durum onu $U$'nun kaydırmalar altındaki değişmezliğinden türetir.

## Kinetik enerji ve korunumlu kuvvetler

::: definition def:nwtn-kinetic-energy (Kinetik enerji)
$T = \frac12 \sum_i m_i \lvert \mathbf{x}_i' \rvert^2$ sayısına sistemin **kinetik enerji**si (kinetic energy) denir.
:::

::: lean def:nwtn-kinetic-energy
:::

Bir hareket boyunca $T' = \sum_i m_i \mathbf{x}_i' \cdot \mathbf{x}_i'' = \sum_i \mathbf{F}_i \cdot \mathbf{x}_i'$'dür. Kuvvetler yalnızca konumlara bağlı olduğunda integral almak, $\mathbf{F} = (\mathbf{F}_1, \dots, \mathbf{F}_N)$'nin, $\mathbf{x}$'in $\mathbb{R}^{3N}$'deki $\boldsymbol{\gamma}$ yolu boyunca yaptığı işi verir:
$$ T(t_1) - T(t_0) = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} . $$ {#eq:nwtn-work}
$\mathbf{F}$, bir $D \subseteq \mathbb{R}^{3N}$ açık kümesi üzerinde [[conservative-field|korunumlu bir alan]] olduğunda sistem korunumludur. Potansiyelini $-U$ olarak yazarız, dolayısıyla $\mathbf{F}_i = -\partial U / \partial \mathbf{x}_i$'dir, ve $U$'ya potansiyel enerji deriz. Yol bağlantılı bir $D$ için @thm:conservative-iff-path-independent, bunun ancak ve ancak @eq:nwtn-work işi yalnızca yolun uçlarına bağlıysa geçerli olduğunu söyler. O zaman iş $U(\mathbf{x}(t_0)) - U(\mathbf{x}(t_1))$'dir.

::: theorem thm:nwtn-energy (Enerjinin korunumu)
Sistem, $C^2$ sınıfından $U$ potansiyel enerjisiyle korunumlu olsun. O zaman $E = T + U$ **toplam enerji**si (total energy) her hareket boyunca sabittir.
:::

::: proof
Zincir kuralı ve Newton denklemleri gereğince
$$ E' = \sum_i m_i \mathbf{x}_i' \cdot \mathbf{x}_i'' + \sum_i \frac{\partial U}{\partial \mathbf{x}_i} \cdot \mathbf{x}_i' = \sum_i \mathbf{x}_i' \cdot \Bigl( \mathbf{F}_i + \frac{\partial U}{\partial \mathbf{x}_i} \Bigr) = 0 . $$
:::

::: lean thm:nwtn-energy
:::

Bir doğru üzerindeki bir nokta için bu, @thm:phpl-energy teoremidir. Sürtünme hız vektörüne bağlıdır ve potansiyeli yoktur; sürtünme varken enerji azalır.

::: example ex:nwtn-gravity (N cismin kütle çekimi)
Newton'un kütle çekimi yasasının potansiyel enerjisi, $G > 0$ sabitiyle, hiçbir iki noktanın buluşmadığı yerde şudur:
$$ U = -\sum_{i < j} \frac{G m_i m_j}{\lvert \mathbf{x}_i - \mathbf{x}_j \rvert} $$
$-\partial U / \partial \mathbf{x}_i$ kuvveti $i$ noktasını öteki her $j$ noktasına doğru $G m_i m_j / \lvert \mathbf{x}_i - \mathbf{x}_j \rvert^2$ şiddetiyle çeker. $U$ fonksiyonu kaydırmalar altında değişmezdir, dolayısıyla kütle merkezi düzgün hareket eder; $E$ de sabittir. @sec:nwtn-two-body kısmının gösterdiği gibi, $N = 2$ için bu sabitler hareketi çözer.
:::

::: pitfall pit:nwtn-energy-frame (Enerji çerçeveye bağlıdır)
$-\mathbf{u}$ hız vektörüyle hareket eden bir çerçevede momentum $\mathbf{P} + m\mathbf{u}$ olur ve $T$ de değişir. Korunum yasaları her eylemsiz çerçevede, başka sabitlerle geçerlidir.
:::

::: check chk:nwtn-energy
1. Kütleleri 1 ve 3 olan iki nokta $(0, 0, 0)$ ve $(4, 0, 0)$'dadır. Kütle merkezleri nerededir?
2. Bir birim kütle $(-x, -4y, 0)$ alanında hareket ediyor. Bir $U$ potansiyel enerjisini ve $(1, 0, 0)$'dan $(0, 1, 0)$ hız vektörüyle geçen hareketin enerjisini bulun.
3. $(-y, x, 0)$ alanı korunumlu mudur? $x^2 + y^2 = 1$ çemberini saat yönünün tersine dolanan bir noktanın kinetik enerjisine ne yapar?
:::
