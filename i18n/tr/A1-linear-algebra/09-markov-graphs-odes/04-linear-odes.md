---
title: Diferansiyel denklem sistemleri
source: content/A1-linear-algebra/09-markov-graphs-odes/04-linear-odes.md
source_hash: "e2a280da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Markov zinciri adım adım ilerler. Birçok süreç ise sürekli ilerler: birbirine dönüşen iki kimyasalın miktarları, yaylar üzerindeki kütlelerin konumları ve hızları, bir denge çevresindeki avcı ve av sayıları. Bu süreçlerin yasaları niceliklerin değişim hızlarını verir ve küçük değişimlerde bu hızlar niceliklerin doğrusal fonksiyonudur. Bu, $\mathbf{x}' = A\mathbf{x}$ biçiminde bir diferansiyel denklem sistemi verir. Bu kısım sistemi $A$'nın özvektörleriyle çözer, tıpkı @sec:recurrences kısmında $\mathbf{u}_{k+1} = A\mathbf{u}_k$ sisteminin çözülmesi gibi.

Bu kısım ve sonraki kısım biraz analiz kullanır. Henüz türevle karşılaşmadıysanız ifadeleri ve resimleri okuyabilir, ispatlara sonra dönebilirsiniz. $t$ gerçek değişkenine bağlı bir $f$ fonksiyonunun $f'$ türevi hakkında şu bilgileri kullanırız:

- türev doğrusaldır: $a, b$ sayıları için $(af + bg)' = af' + bg'$;
- çarpım kuralı $(fg)' = f'g + fg'$;
- $(e^{at})' = ae^{at}$, $(\cos bt)' = -b\sin bt$ ve $(\sin bt)' = b\cos bt$;
- bir aralığın her noktasında $f' = 0$ olan fonksiyon o aralıkta sabittir.

## Tek denklem

$x' = ax$ denklemi, $x$'in büyüklüğüyle orantılı bir hızla büyüdüğünü söyler: sabit faiz oranıyla artan para ya da sınırsız bir nüfus gibi. Üçüncü bilgiye göre, $x(t) = ce^{at}$ fonksiyonu her $c$ sayısı için denklemi çözer. Başka çözüm yoktur.

::: proposition prop:dyn-scalar ($x' = ax$ denklemi)
$a$ ve $x_0$ gerçek sayılar olsun. $\mathbb{R}$ üzerinde $x' = ax$ ve $x(0) = x_0$ koşullarını sağlayan tek fonksiyon $x(t) = x_0e^{at}$'dir.
:::

::: proof
$x_0e^{at}$ fonksiyonu bir çözümdür. $x$ herhangi bir çözüm olsun ve $y(t) = e^{-at}x(t)$ alalım. Çarpım kuralına göre $y' = -ae^{-at}x + e^{-at}x' = -ae^{-at}x + e^{-at}ax = 0$. Yani $y$ sabittir ve $y(t) = y(0) = x_0$. O zaman $x(t) = e^{at}y(t) = x_0e^{at}$.
:::

::: lean prop:dyn-scalar
:::

$a > 0$ için çözüm büyür, $a < 0$ için 0'a doğru azalır, $a = 0$ için sabittir. Uzun vadeyi $a$'nın işareti belirler. Bir sistemde $a$'nın rolünü $A$'nın özdeğerleri oynar.

## Sistemler

Bir $\mathbf{x}(t) = (x_1(t), \dots, x_n(t))$ vektör fonksiyonunun türevi, eleman eleman alınarak $\mathbf{x}'(t) = (x_1'(t), \dots, x_n'(t))$ olur. Sabit bir $A$ matrisi için $A\mathbf{x}$'in $i$. elemanı $\sum_j a_{ij}x_j$'dir ve türevi $\sum_j a_{ij}x_j'$'dir, yani $(A\mathbf{x})' = A\mathbf{x}'$. Sabit katsayılı bir [doğrusal diferansiyel denklem sistemi]{.idx} şudur:
$$ \mathbf{x}' = A\mathbf{x}, \qquad \mathbf{x}(0) = \mathbf{x}_0 , $$ {#eq:dyn-system}
burada $A$, $n \times n$ gerçek bir matristir ve $\mathbf{x}_0$ başlangıç değeridir. Çözüm, her $t$ için iki denklemi de sağlayan bir vektör fonksiyonudur.

$\mathbf{x}$ ve $\mathbf{y}$, $\mathbf{x}' = A\mathbf{x}$ denklemini çözüyorsa $a\mathbf{x} + b\mathbf{y}$ de çözer, çünkü $(a\mathbf{x} + b\mathbf{y})' = aA\mathbf{x} + bA\mathbf{y} = A(a\mathbf{x} + b\mathbf{y})$. Yani çözümler, vektör fonksiyonlarının vektör uzayının bir alt uzayıdır. En basit çözümler özvektörlerden gelir.

::: proposition prop:dyn-eigen-solution (Özvektörlerden gelen çözümler)
$A\mathbf{v} = \lambda\mathbf{v}$ ise $\mathbf{x}(t) = e^{\lambda t}\mathbf{v}$ fonksiyonu $\mathbf{x}' = A\mathbf{x}$ denklemini ve $\mathbf{x}(0) = \mathbf{v}$ koşulunu sağlar.
:::

::: proof
$\mathbf{x}$'in her elemanı $v_ie^{\lambda t}$'dir ve türevi $\lambda v_ie^{\lambda t}$'dir. Böylece $\mathbf{x}'(t) = \lambda e^{\lambda t}\mathbf{v} = e^{\lambda t}A\mathbf{v} = A\mathbf{x}(t)$.
:::

::: lean prop:dyn-eigen-solution
:::

$e^{\lambda t}\mathbf{v}$ çözümü $\mathbf{v}$'nin doğrusu üzerinde kalır; $\lambda > 0$ için dışarı, $\lambda < 0$ için içeri doğru hareket eder. Bu, @fig:dynamics-opening içindeki düz çözümdür. Bir özvektör tabanıyla bu tür çözümleri birleştirerek her başlangıç değerini karşılayabiliriz.

::: proposition prop:dyn-diagonalizable ($\mathbf{x}' = A\mathbf{x}$ sisteminin özvektörlerle çözümü)
$A$'nın, $\lambda_1, \dots, \lambda_n$ özdeğerlerine karşılık gelen $\mathbf{v}_1, \dots, \mathbf{v}_n$ özvektörlerinden oluşan bir tabanı olsun ve $\mathbf{x}_0 = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ yazalım. O zaman @eq:dyn-system sisteminin tek çözümü şudur:
$$ \mathbf{x}(t) = c_1e^{\lambda_1 t}\mathbf{v}_1 + c_2e^{\lambda_2 t}\mathbf{v}_2 + \dots + c_ne^{\lambda_n t}\mathbf{v}_n . $$ {#eq:dyn-solution}
:::

::: proof
@prop:dyn-eigen-solution ve doğrusallık gereğince @eq:dyn-solution bir çözümdür ve $t = 0$ için $\sum c_i\mathbf{v}_i = \mathbf{x}_0$ olur. Tekliği göstermek için $P = [\mathbf{v}_1 \cdots \mathbf{v}_n]$ ve $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ alalım, böylece $A = PDP^{-1}$ olur. $\mathbf{x}$ herhangi bir çözüm olsun ve $\mathbf{y} = P^{-1}\mathbf{x}$ koyalım. O zaman $\mathbf{y}' = P^{-1}\mathbf{x}' = P^{-1}PDP^{-1}\mathbf{x} = D\mathbf{y}$. Bu sistem her $i$ için ayrı ayrı $y_i' = \lambda_iy_i$ der ve $\mathbf{y}(0) = P^{-1}\mathbf{x}_0 = (c_1, \dots, c_n)$ olduğundan $y_i(0) = c_i$'dir. @prop:dyn-scalar gereğince $y_i(t) = c_ie^{\lambda_i t}$. Böylece $\mathbf{x} = P\mathbf{y}$, @eq:dyn-solution eşitliğidir.
:::

::: lean prop:dyn-diagonalizable
:::

$\mathbf{y} = P^{-1}\mathbf{x}$ değişken değişikliği, @sec:diagonalization kısmındaki fikrin bir kez daha uygulanmasıdır: özvektör tabanında sistem, her koordinat için bir tane olmak üzere $n$ ayrı denkleme ayrılır. @eq:dyn-solution ile @eq:eig-recurrence eşitliğini karşılaştırın: bir adımın $\lambda^k$ kuvvetleri, bir akışın $e^{\lambda t}$ üstellerine dönüşür.

::: example ex:dyn-saddle (Bir eyer)
$A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$ olsun; bu, @fig:dynamics-opening içindeki matristir. İzi 2, determinantı $-3$'tür; bu yüzden özdeğerleri 3 ve $-1$'dir ve özvektörleri $(1, 2)$ ve $(1, -2)$'dir. $\mathbf{x}_0 = (1, 0) = \tfrac12(1, 2) + \tfrac12(1, -2)$ için
$$ \mathbf{x}(t) = \frac{e^{3t}}{2}\begin{bmatrix} 1 \\ 2 \end{bmatrix} + \frac{e^{-t}}{2}\begin{bmatrix} 1 \\ -2 \end{bmatrix} = \begin{bmatrix} (e^{3t} + e^{-t})/2 \\ e^{3t} - e^{-t} \end{bmatrix} . $$
Kontrol edin: $x_1' = (3e^{3t} - e^{-t})/2$ ve $x_1 + x_2 = (3e^{3t} - e^{-t})/2$. Büyük $t$ için birinci terim baskındır ve $\mathbf{x}(t)$, $(1, 2)$ doğrusu boyunca dışarı doğru gider. Büyük negatif $t$ için ikinci terim baskındır ve çözüm $(1, -2)$ doğrusu boyunca içeri doğru gelir.
:::

İkinci mertebeden bir diferansiyel denklem bir sisteme dönüşür. Sönümlü bir yayın $y'' + 3y' + 2y = 0$ denklemi, $\mathbf{x} = (y, y')$ ve $A = \begin{bmatrix} 0 & 1 \\ -2 & -3 \end{bmatrix}$ için $\mathbf{x}' = A\mathbf{x}$ sistemidir, çünkü $(y)' = y'$ ve $(y')' = -2y - 3y'$. Özdeğerler $\lambda^2 + 3\lambda + 2$ polinomunun kökleridir, yani $-1$ ve $-2$'dir; böylece $y(t) = c_1e^{-t} + c_2e^{-2t}$ olur.

## Karmaşık özdeğerler

Karmaşık özdeğerli gerçek bir matrisin gerçek özvektörü yoktur ve @eq:dyn-solution karmaşık sayılar kullanırdı. $2 \times 2$ bir matris için gerçek sayılarda kalabiliriz. @prop:eig-real-form gereğince, $a \pm bi$, $b \ne 0$ özdeğerlerine sahip gerçek bir $2 \times 2$ matris $A = PCP^{-1}$ biçimindedir, burada
$$ C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix} . $$
Daha önceki gibi $\mathbf{y} = P^{-1}\mathbf{x}$ koyarsak $\mathbf{y}' = C\mathbf{y}$ olur.

::: proposition prop:dyn-rotation (Dönme-ölçekleme sistemi)
$C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ olsun. Şu fonksiyon
$$ \mathbf{y}(t) = e^{at}\begin{bmatrix} \cos bt & -\sin bt \\ \sin bt & \cos bt \end{bmatrix}\mathbf{y}_0 $$
$\mathbf{y}' = C\mathbf{y}$ denklemini ve $\mathbf{y}(0) = \mathbf{y}_0$ koşulunu sağlar.
:::

::: proof
Dönme matrisine $R(t)$ diyelim ve $J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ yazalım, böylece $C = aI + bJ$ olur. $R(t)$'nin eleman eleman türevi $b\begin{bmatrix} -\sin bt & -\cos bt \\ \cos bt & -\sin bt \end{bmatrix} = bJR(t)$'dir. Çarpım kuralına göre $\mathbf{y}' = ae^{at}R(t)\mathbf{y}_0 + e^{at}bJR(t)\mathbf{y}_0 = (aI + bJ)\mathbf{y}$.
:::

::: lean prop:dyn-rotation
:::

Çözüm $b$ açısal hızıyla döner ve uzunluğu $e^{at}$ çarpanıyla değişir. Bunun tek çözüm olduğunu @sec:matrix-exponential gösterir. $\mathbf{x} = P\mathbf{y}$ koordinatlarında $\mathbf{y}$'nin çemberleri elipslere dönüşür ve $\mathbf{x}$'in eğrileri elipsler ya da spirallerdir.

## Faz portreleri

$2 \times 2$ bir sistemin [faz portresi]{.idx}, birçok $\mathbf{x}(t)$ çözümünü $t$'nin arttığı yönde oklarla düzlemde eğriler olarak çizer. Eğriler hiçbir zaman kesişmez, çünkü her nokta tek bir çözümün başlangıcıdır. Portrenin türünü özdeğerler belirler ve @fig:phase-gallery dört ana türü gösterir.

1. Bir [eyer]{.idx}, $\lambda_1 < 0 < \lambda_2$ gerçek özdeğerlerine sahiptir. Çözümler $\lambda_1$'in özdoğrusu boyunca içeri gelir ve $\lambda_2$'nin özdoğrusu boyunca dışarı çıkar, tıpkı @ex:dyn-saddle içindeki gibi. Yalnızca birinci özdoğru üzerindeki çözümler $\mathbf{0}$'a ulaşır.
2. Bir [düğüm]{.idx}, aynı işaretli gerçek özdeğerlere sahiptir. İkisi de negatifse her çözüm $\mathbf{0}$'a gider ve $\mathbf{0}$'a yakın yerde, büyüklüğü daha küçük olan, yani daha yavaş olan özdeğerin özdoğrusu boyunca ilerler. İkisi de pozitifse çözümler $\mathbf{0}$'dan uzaklaşır.
3. Bir [spiral]{.idx}, $a \ne 0$ ve $b \ne 0$ olmak üzere $a \pm bi$ özdeğerlerine sahiptir. Çözümler $\mathbf{0}$ çevresinde döner ve $a < 0$ ise içeri, $a > 0$ ise dışarı doğru hareket eder.
4. Bir [merkez]{.idx}, $b \ne 0$ olmak üzere $\pm bi$ özdeğerlerine sahiptir. Çözümler kapalı elipslerdir ve her biri $2\pi/b$ süre sonra başlangıcına döner.

::: figure fig:phase-gallery {fig=a1-phase-gallery width=1}
Dört tür faz portresi; özdoğrular vurgu renginde. (a) Bir eyer, özdeğerleri 3 ve $-1$ olan $\begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$. (b) Bir düğüm, özdeğerleri $-1$ ve $-3$ olan $\begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$; çözümler $-1$'in yavaş özdoğrusu boyunca gelir. (c) Bir spiral, özdeğerleri $-1 \pm 2i$ olan $\begin{bmatrix} -1 & -4 \\ 1 & -1 \end{bmatrix}$. (d) Bir merkez, özdeğerleri $\pm 2i$ olan $\begin{bmatrix} 0 & 1 \\ -4 & 0 \end{bmatrix}$.
:::

Bir portreyi elle çizmek için özdeğerleri iz ve determinanttan bulun. Gerçek özdeğerlerde özdoğruları çizin; pozitif özdeğer için okları dışarı, negatif özdeğer için içeri doğru yerleştirin. Sonra düzlemi, uzakta daha hızlı özdoğruyu, $\mathbf{0}$'a yakın yerde daha yavaş olanı izleyen eğrilerle doldurun. Karmaşık özdeğerlerde dönüşün yönünü tek bir oktan bulun: $\mathbf{x} = (1, 0)$ noktasında hız vektörü $A$'nın ilk sütunudur. @fig:phase-gallery içindeki spiral için bu $(-1, 1)$'dir ve yukarı doğru bakar; yani dönüş saat yönünün tersinedir.

::: example ex:dyn-not-linear (Doğrusal olmayan bir sistem)
$x' = x^2$ denklemi doğrusal değildir: bir çözümün iki katı çözüm değildir. $x(0) = 1$ başlangıcından gelen çözümü $x(t) = 1/(1 - t)$'dir ve $t = 1$ anında sonsuz olur. Doğrusal bir sistemin hiçbir çözümü bunu yapmaz: @eq:dyn-solution gereğince her çözüm bütün $t$ değerleri için tanımlıdır. Sabit bir $\mathbf{b} \ne \mathbf{0}$ ile $\mathbf{x}' = A\mathbf{x} + \mathbf{b}$ sistemi de doğrusal değildir, ama $A$ tersinir ise $A\mathbf{x}^* = -\mathbf{b}$ olmak üzere $\mathbf{x} - \mathbf{x}^*$ cinsinden doğrusal olur.
:::

::: pitfall pit:dyn-signs (Büyüklük değil, işaret)
$\mathbf{x}' = A\mathbf{x}$ için büyümeyi ya da azalmayı bir özdeğerin büyüklüğü değil işareti belirler: $e^{-0.1t}$ azalır, $e^{0.1t}$ büyür. $\mathbf{u}_{k+1} = A\mathbf{u}_k$ için belirleyen büyüklüktür: $0.9^k$ azalır, $(-1.1)^k$ büyür. İki kuralı karıştırmayın.
:::

::: check chk:dyn-odes
1. $\mathbf{x}' = \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}\mathbf{x}$ sistemini $\mathbf{x}(0) = (3, 4)$ ile çözün.
2. $A$ matrisinin özdeğerleri $-2$ ve $-5$'tir. $\mathbf{x}' = A\mathbf{x}$ sisteminin portresi hangi türdendir ve çözümler $\mathbf{0}$'a hangi özdoğru boyunca ulaşır?
3. $y'' + y = 0$ denklemini $\mathbf{x}' = A\mathbf{x}$ sistemi olarak yazın. Portresi hangi türdendir?
:::
