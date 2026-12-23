---
title: "Homojen olmayan bir davul"
source: content/N11-elliptic-equations/08-eigenvalue-problems/01-eei-opening.md
source_hash: "0aa3c20a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kütle ve gerginlik

$U$ üzerindeki bir zarın $x$ noktasındaki kütlesi $\rho(x)$, gerginliği $A(x)$'tir. Yüksekliği $u(x) \cos \omega t$ ise tek bir frekansla salınır. O zaman hareket denklemi şunu verir:
$$ -\operatorname{div}(A \nabla u) = \lambda \rho u \ \text{\ şurada: } U , \qquad u = 0 \ \text{\ şunun üzerinde: } \partial U , \qquad \lambda = \omega^2 . $$ {#eq:eei-drum}
İki malzemeyi birbirine yapıştırırsak $A$ ve $\rho$ sıçrar. Onları, Bölüm 3'teki gibi, sınırlı ve ölçülebilir alıyoruz.

$A = I$ ve $\rho = 1$ için bu, N9, Bölüm 7'nin problemidir. Orada özdeğerler $\infty$'a giden bir dizi oluşturur, özfonksiyonlar tamdır ve daha büyük bir bölgenin tonları daha pestir. Bu olguların hangileri Laplasyeni gerektirir?

::: example ex:eei-string (Bir yarısı ağır olan bir tel)
$U = (0, 1)$, $A = 1$ olsun ve $(0, \frac12)$ üzerinde $\rho = 1$, $(\frac12, 1)$ üzerinde $\rho = 4$ olsun. $\lambda = \omega^2$ ile bir çözüm, solda $\sin \omega x$'in, sağda $\sin 2\omega(1 - x)$'in bir katıdır. $x = \frac12$'de fonksiyon ve türevi süreklidir. $s = \frac\omega2$ olsun. Eğimler için olan koşulu değerler için olan koşula böleriz:
$$ \cot s = -2 \cot 2s = -\frac{\cot^2 s - 1}{\cot s} , \qquad \text{dolayısıyla } \quad \tan^2 s = 2 . $$ {#eq:eei-string}
Ortada iki sinüs de $0$ ise $s$, $\pi$'nin bir katıdır ve bu da bir çözüm verir. Demek ki $s = 0.9553$, $\pi - 0.9553$, $\pi$ ve benzerleri ile $\omega = 2s$'dir ve
$$ \lambda_1 = 3.6505 , \qquad \lambda_2 = 19.119 , \qquad \lambda_3 = 39.478 . $$
Yoğunlukları $1$ ve $4$ olan homojen teller için $\lambda_1 = \pi^2 = 9.870$ ve $\frac{\pi^2}{4} = 2.467$'dir. Yapıştırılmış telin değeri bunların arasındadır. Aynı kütlesi eşit yayılmış bir telin değeri olan $\frac{\pi^2}{2.5} = 3.948$'den daha küçüktür.
:::

Demek ki liste vardır, sayılar beklediğimiz yerdedir, ama kütlenin yeri önemlidir. Bir uca yakın kütle az hareket eder ve etkisi azdır. @fig:eei-opening aynı etkiyi, $\lambda_1 = 6.888$ olan bir kare davulda gösteriyor.

@sec:eei-symmetric liste için simetrinin ve kompaktlığın yettiğini gösterir. @sec:eei-principal birinci özdeğeri simetri olmadan korur ve @sec:eei-ground-state, denklem doğrusal olmadığında, Rayleigh bölümünün yerine başka bir şey koyar.

::: check chk:eei-opening
1. @ex:eei-string örneğinde solda $\rho = 4$ ve sağda $\rho = 1$ olsun. Özdeğerler nasıl değişir?
2. Bir $M$ kütlesi, telin $x = \frac12$ yakınındaki ya da $x = 0$ yakınındaki küçük bir aralığında durur. Hangisi $\lambda_1$'i daha çok düşürür?
3. @eq:eei-drum probleminin her özdeğeri için $\lambda > 0$ olduğunu gösterin.
:::
