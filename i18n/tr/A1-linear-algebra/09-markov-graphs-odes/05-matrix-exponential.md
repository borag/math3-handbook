---
title: Matris üsteli
source: content/A1-linear-algebra/09-markov-graphs-odes/05-matrix-exponential.md
source_hash: "32703094"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x' = ax$ denkleminin çözümü $e^{at}x_0$ ifadesidir. $\mathbf{x}' = A\mathbf{x}$ sisteminin çözümünü de üsse bir matris koyarak $e^{tA}\mathbf{x}_0$ biçiminde yazabilir miyiz? @eq:dyn-solution formülü özvektörlerden oluşan bir tabana ihtiyaç duyar. Bazı matrislerin böyle bir tabanı yoktur, örneğin @sec:multiplicities kısmındaki kayma matrisi. Bu kısım, her kare matrisin üstelini $e^x$ fonksiyonunun kuvvet serisiyle tanımlar ve her $A$ için $e^{tA}\mathbf{x}_0$ ifadesinin tek çözüm olduğunu gösterir.

@sec:linear-odes kısmında sıralanan olgulara ek olarak bu kısım, analizden seriler hakkında üç olgu kullanır:

- her gerçek $x$ için $e^x = \sum_{k=0}^{\infty} x^k/k!$, $\cos x = \sum_{k=0}^{\infty} (-1)^kx^{2k}/(2k)!$ ve $\sin x = \sum_{k=0}^{\infty} (-1)^kx^{2k+1}/(2k+1)!$;
- her $k$ için $|u_k| \le v_k$ ise ve $\sum v_k$ yakınsıyorsa, $\sum u_k$ da yakınsar;
- her $t$ için yakınsayan bir $\sum c_kt^k$ kuvvet serisinin türevi, terim terim alınan $\sum kc_kt^{k-1}$ serisidir.

## Tanım

::: definition def:matrix-exponential (Matris üsteli)
$n \times n$ boyutlu bir $A$ matrisinin **matris üsteli** (matrix exponential) şudur:
$$ e^{A} = \sum_{k=0}^{\infty} \frac{A^k}{k!} = I + A + \frac{A^2}{2!} + \frac{A^3}{3!} + \cdots , $$ {#eq:dyn-exp}
burada seri eleman eleman yakınsar. Bir $t$ gerçek sayısı için $tA$ matrisinin üstelini $e^{tA}$ diye yazarız.
:::

::: lean def:matrix-exponential
:::

Seri her $A$ için yakınsar. $m$, $A$'nın elemanlarının en büyük mutlak değeri olsun. $k$ üzerinde tümevarımla, $A^k$ matrisinin her elemanının büyüklüğü en çok $n^{k-1}m^k \le (nm)^k$ olur: $A^{k+1} = A^kA$ matrisinin bir elemanı, her birinin büyüklüğü en çok $(nm)^k \cdot m$ olan $n$ çarpımın toplamıdır. Böylece $t^kA^k/k!$ teriminin $(i, j)$ elemanının büyüklüğü en çok $(|t|nm)^k/k!$ olur ve bu sayıların toplamı $e^{|t|nm}$ eder. İkinci olguya göre @eq:dyn-exp serisinin her elemanı yakınsar.

::: example ex:dyn-exp-examples (Dört üstel)
1. $D = \operatorname{diag}(d_1, \dots, d_n)$ köşegen matrisi için kuvvetler $D^k = \operatorname{diag}(d_1^k, \dots, d_n^k)$ olur ve seri $e^{tD} = \operatorname{diag}(e^{td_1}, \dots, e^{td_n})$ verir.
2. $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ için $N^2 = 0$ olduğundan seri durur: $e^{tN} = I + tN = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$.
3. $A = \lambda I + N$ için $\lambda I$ ve $N$ matrisleri değişmelidir ve binom formülü $A^k = \lambda^kI + k\lambda^{k-1}N$ verir. O zaman $e^{tA} = \sum_k \frac{t^k\lambda^k}{k!}I + \sum_{k \ge 1} \frac{t^k\lambda^{k-1}}{(k-1)!}N = e^{\lambda t}(I + tN)$ olur. $A$ matrisi köşegenleştirilebilir değildir ve $\mathbf{x}' = A\mathbf{x}$ sisteminin çözümleri $te^{\lambda t}$ terimini içerir.
4. $J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ için kuvvetler 4 periyotla tekrar eder: $J^2 = -I$, $J^3 = -J$, $J^4 = I$. Serinin çift terimleri $(1 - t^2/2! + t^4/4! - \cdots)I = (\cos t)I$ verir, tek terimleri $(\sin t)J$ verir. Böylece $e^{tJ} = \begin{bmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{bmatrix}$ olur. Bu, $t$ açısı kadar dönmedir.
:::

Dördüncü üstel @prop:dyn-rotation önermesini açıklar: $aI$ matrisi $J$ ile değişmeli olduğundan, dönme-ölçekleme matrisi $C = aI + bJ$ için $e^{tC} = e^{at}e^{btJ}$ olur. @fig:exp-series, serinin kısmi toplamlarının dönmeye nasıl yaklaştığını gösteriyor.

::: figure fig:exp-series {fig=a1-exp-series width=0.65}
$e^{tJ}$ serisinin $S_N(t) = \sum_{k=0}^{N} t^kJ^k/k!$ kısmi toplamları, $\mathbf{x}_0 = (1, 0)$ vektörüne uygulanmış olarak, $0 \le t \le 2\pi$ ve $N = 2, 4, 8$ ile 16 için. Kesin çözüm $e^{tJ}\mathbf{x}_0$ birim çemberdir (vurgu renginde). Her kısmi toplam küçük $t$ için çemberi izler ve $N$ büyüdükçe çemberden daha geç ayrılır. $S_{16}$ çemberden yalnızca $t = 2\pi$ yakınında ayrılır.
:::

## Köşegenleştirilebilir matrisler

Köşegenleştirilebilir bir matris için seriye gerek yoktur. Üstel, kuvvetlerde olduğu gibi özdeğerlerden elde edilir.

::: theorem thm:exp-diagonal (Köşegenleştirilebilir bir matrisin üsteli)
$A = PDP^{-1}$ ve $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ ise
$$ e^{tA} = Pe^{tD}P^{-1}, \qquad e^{tD} = \operatorname{diag}(e^{\lambda_1 t}, \dots, e^{\lambda_n t}) . $$
:::

::: proof
Her $k$ için $A^k = PD^kP^{-1}$ olur (@sec:diagonalization). Böylece kısmi toplamlar şu eşitliği sağlar:
$$ \sum_{k=0}^{N} \frac{t^kA^k}{k!} = P\Bigl(\sum_{k=0}^{N} \frac{t^kD^k}{k!}\Bigr)P^{-1} . $$
Sağ tarafın her elemanı, ortadaki toplamın elemanlarının $P$ ve $P^{-1}$ matrislerinden gelen katsayılarla yapılmış sabit bir bileşimidir. Bu yüzden $e^{tD}$ elemanlarının aynı bileşimine yakınsar. $N \to \infty$ iken iki taraf da yakınsar ve $e^{tA} = Pe^{tD}P^{-1}$ olur. $e^{tD}$ değeri @ex:dyn-exp-examples içindeki ilk durumdur.
:::

::: lean thm:exp-diagonal
:::

::: example ex:dyn-exp-saddle (Eyerin üsteli)
@ex:dyn-saddle içindeki $A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$ matrisi için $P = \begin{bmatrix} 1 & 1 \\ 2 & -2 \end{bmatrix}$ ve $P^{-1} = \frac14\begin{bmatrix} 2 & 1 \\ 2 & -1 \end{bmatrix}$ olur. O zaman
$$ e^{tA} = P\begin{bmatrix} e^{3t} & 0 \\ 0 & e^{-t} \end{bmatrix}P^{-1} = \begin{bmatrix} (e^{3t} + e^{-t})/2 & (e^{3t} - e^{-t})/4 \\ e^{3t} - e^{-t} & (e^{3t} + e^{-t})/2 \end{bmatrix} . $$
İlk sütunu, @ex:dyn-saddle içinde bulunan ve $(1, 0)$ noktasından başlayan çözümdür. Determinantı $e^{2t}$'dir ve $2 = \operatorname{tr} A$.
:::

## $\mathbf{x}' = A\mathbf{x}$ sisteminin çözümü

::: theorem thm:linear-ode (Doğrusal bir sistemin çözümü)
Her gerçek $n \times n$ boyutlu $A$ matrisi ve her $\mathbf{x}_0 \in \mathbb{R}^n$ için, $\mathbf{x}' = A\mathbf{x}$ sisteminin $\mathbf{x}(0) = \mathbf{x}_0$ koşulunu sağlayan tek çözümü $\mathbf{x}(t) = e^{tA}\mathbf{x}_0$ ifadesidir.
:::

::: proof
$e^{tA}$ matrisinin her elemanı, her $t$ için yakınsayan, $t$ cinsinden bir kuvvet serisidir. Üçüncü olguya göre türevi, türevlerin serisidir:
$$ \frac{d}{dt}e^{tA} = \sum_{k \ge 1} \frac{kt^{k-1}A^k}{k!} = A\sum_{k \ge 1} \frac{t^{k-1}A^{k-1}}{(k-1)!} = Ae^{tA} . $$
$A$ sağda olmak üzere aynı hesap $e^{tA}A$ verir, yani $A$ ile $e^{tA}$ değişmelidir. O zaman $\mathbf{x}(t) = e^{tA}\mathbf{x}_0$ için $\mathbf{x}' = Ae^{tA}\mathbf{x}_0 = A\mathbf{x}$ ve $\mathbf{x}(0) = I\mathbf{x}_0 = \mathbf{x}_0$ olur.

Çarpım kuralı, çarpanların sırasını koruduğumuz sürece matris fonksiyonlarının çarpımları için eleman eleman geçerlidir. Önce $W(t) = e^{tA}e^{-tA}$ için $W' = Ae^{tA}e^{-tA} - e^{tA}Ae^{-tA} = 0$ olur, çünkü $A$ ile $e^{tA}$ değişmelidir. Yani $W$ sabittir ve $W(t) = W(0) = I$ olur. Şimdi $\mathbf{x}$ herhangi bir çözüm olsun ve $\mathbf{z}(t) = e^{-tA}\mathbf{x}(t)$ yazalım. O zaman $\mathbf{z}' = -Ae^{-tA}\mathbf{x} + e^{-tA}A\mathbf{x} = \mathbf{0}$ olur, dolayısıyla $\mathbf{z}(t) = \mathbf{z}(0) = \mathbf{x}_0$. $e^{tA}$ ile çarpın: $\mathbf{x}(t) = e^{tA}e^{-tA}\mathbf{x}(t) = e^{tA}\mathbf{x}_0$.
:::

::: lean thm:linear-ode
:::

İspat, $e^{-tA}$ matrisinin $e^{tA}$ matrisinin tersi olduğunu gösterir. Yani $e^{tA}$ her $A$ ve $t$ için tersinirdir. Aynı fikir $e^{(s+t)A} = e^{sA}e^{tA}$ eşitliğini verir: sabit bir $s$ için iki taraf da $t$'nin matris fonksiyonlarıdır, sütunları $\mathbf{x}' = A\mathbf{x}$ sistemini çözer ve $t = 0$ anında aynı sütunlara sahiptir. Yani $s + t$ anındaki çözüm, $s$ anındaki çözümden başlayan ve $t$ süre ilerleyen çözümdür. $e^{hA}$ matrisi her durumu $h$ süre ileri taşır ve $\mathbf{x}(0), \mathbf{x}(h), \mathbf{x}(2h), \dots$ örnekleri $\mathbf{u}_{k+1} = e^{hA}\mathbf{u}_k$ yinelemesidir. @thm:exp-diagonal teoremine göre $e^{hA}$ matrisinin özdeğerleri $e^{h\lambda_i}$ sayılarıdır.

::: pitfall pit:dyn-exp-sum ($e^{A+B}$ her zaman $e^Ae^B$ değildir)
Sayılar için $e^{a+b} = e^ae^b$ olur. Matrisler için bu, $AB = BA$ iken geçerlidir ama genel olarak geçerli değildir: @exr:dyn-exp-sum, $e^{A+B} \ne e^Ae^B$ olan iki $2 \times 2$ matris verir. Ayrıca $e^{tA}$, $e^{ta_{ij}}$ sayılarından oluşan matris değildir. Örneğin sıfır matrisinin üsteli $I$'dır, 1'lerden oluşan matris değil.
:::

## Üsteli hesaplamak

Küçük bir $tA$ için serinin birkaç terimi $e^{tA}$ değerini tam duyarlıkla verir. Büyük bir $tA$ için terimler önce büyür, sonra birbirini götürür. $-20$ sayısı için $\sum (-20)^k/k!$ serisinin en büyük terimi yaklaşık $4 \cdot 10^7$'dir, oysa $e^{-20} \approx 2 \cdot 10^{-9}$. En büyük terime göre $10^{-16}$'lık bir yuvarlama hatası bile cevaptan büyüktür. [Ölçekleme ve kare alma]{.idx} yöntemi, $e^{tA} = (e^{tA/2^s})^{2^s}$ kuralıyla büyük terimlerden kaçınır [@molervanloan2003].

::: algorithm alg:expm (Ölçekleme ve kare alma)
1. $B = tA/2^s$ matrisinin normu için $\max_i \sum_j |b_{ij}| \le \tfrac12$ olacak biçimde en küçük $s \ge 0$ sayısını seçin
2. $E \gets I + B + B^2/2! + \dots + B^{12}/12!$
3. $s$ kez tekrarlayın: $E \gets E^2$
4. $E$ matrisini döndürün
:::

```go file=examples/A1/ode/expm.go region=expm
s := 0
for x := math.Abs(t) * norm(a); x > 0.5; x /= 2 {
    s++ // halve until the norm of tA / 2^s is at most 1/2
}
b := scaled(a, t/math.Ldexp(1, s))
e, term := identity(n), identity(n)
for k := 1; k <= Terms; k++ {
    term = scaled(mul(term, b), 1/float64(k)) // B^k / k!
    addTo(e, term)
}
for range s {
    e = mul(e, e) // e^{2B} = e^B e^B
}
return e
```

$B$ matrisinin normu en çok $\tfrac12$ iken $B^k$ matrisinin normu en çok $2^{-k}$ olur ve $B^{12}/12!$ teriminden sonraki terimler her elemanı $2^{-12}/13! \approx 4 \cdot 10^{-14}$ değerinden az değiştirir. Her kare alma zaman adımını iki katına çıkarır ve bir matris çarpımı ister, bu yüzden maliyet yaklaşık $12 + s$ çarpımdır. Programın testleri onu @thm:exp-diagonal teoremiyle, $e^{tJ}$ dönmeleriyle ve $e^{tN} = I + tN$ ifadesiyle karşılaştırır. Uygulamadaki programlar Taylor polinomunun yerine daha iyi bir rasyonel fonksiyon kullanır ve onun derecesini ile $s$ sayısını normdan seçer [@molervanloan2003].

::: check chk:dyn-exp
1. $A = \begin{bmatrix} 2 & 0 \\ 0 & -3 \end{bmatrix}$ ve $A = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ için $e^{tA}$ matrisini hesaplayın.
2. Sıfır matrisi için $e^{0}$ nedir ve $e^{tI}$ nedir?
3. Köşegenleştirilebilir bir $A$ için $\det e^{tA} = e^{t\operatorname{tr} A}$ olduğunu gösterin.
:::
