---
title: Büyüme
source: content/F14-monoidal-categories/12-deligne-theorem/04-dlgn-growth.md
source_hash: "5b7724df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(K^d)^{\otimes n}$ kuvvetinin boyutu $d^n$'dir. Genel bir Abel kategorisinde uzayların boyutları yoktur, ama basit parçaları sayabiliriz. Hiçbir Schur funktörü $X$'i sıfırlamıyorsa $X^{\otimes n}$'nin en az kaç parçası olmalıdır?

$n = 3$ için $X^{\otimes 3} \cong S_{(3)}(X) \oplus S_{(2, 1)}(X)^2 \oplus S_{(1^3)}(X)$ ayrışımının $1 + 2 + 1 = 4$ parçası vardır. Genel $n$ için $\sum_\lambda f^\lambda$ parçası vardır. $n = 1, \dots, 9$ için bu sayılar $1, 2, 4, 10, 26, 76, 232, 764, 2620$'dir. Her $N^n$ kuvvetinden daha hızlı büyürler (@fig:dlgn-growth).

::: definition def:dlgn-growth (Ilımlı büyüme)
$\mathcal{C}$ bir monoidal Abel kategorisi olsun. Bir $N$ doğal sayısı, bütün $n \geq 0$ için $X^{\otimes n}$'nin uzunluğu sonlu olacak ve aşağıdaki eşitsizlik sağlanacak biçimde varsa $X$ nesnesinin büyümesi **ılımlı büyüme**dir (moderate growth):
$$ \operatorname{length}(X^{\otimes n}) \leq N^n . $$ {#eq:dlgn-moderate}
:::

Bir grubun bir $V$ temsilinin büyümesi $N = \dim V$ ile ılımlıdır, çünkü bir alt temsiller zinciri bir alt uzaylar zinciridir. Genel olarak $F \colon \mathcal{C} \to \mathsf{sVect}_K$, sonlu boyutlu süper uzaylara giden iki yandan tam, sadık, güçlü monoidal bir funktör olsun. @lem:rgpv-length gereğince, paritesi çift olan ve paritesi tek olan taban vektörlerini saydığımız $N = \dim F(X)$, $X$ için işe yarar. Demek ki bütün nesnelerin ılımlı büyümesi, süper uzaylara giden bir funktör için gereklidir.

::: proposition prop:dlgn-growth-schur (Büyüme ve Schur funktörleri)
$K$'nin karakteristiği 0 olsun. $\mathcal{C}$, $K$ üzerinde doğrusal olan bir simetrik monoidal Abel kategorisi ve $X$ bir nesne olsun.

1. $n$'nin bütün $\lambda$ bölüntüleri için $S_\lambda(X) \neq 0$ ise $\operatorname{length}(X^{\otimes n}) \geq \sum_{\lambda \vdash n} f^\lambda \geq \sqrt{n!}$ olur.
2. $X$'in büyümesi ılımlıysa bir $\lambda$ için $S_\lambda(X) = 0$ olur.
3. $S_\mu(X) = 0$ ise ve $\mu$'nün diyagramı $\lambda$'nınkinin içindeyse $S_\lambda(X) = 0$ olur.
:::

::: proof
*Madde 1.* Bir Abel kategorisinin direkt toplamları vardır ve idempotentleri parçalanır, dolayısıyla @thm:dlgn-schur-decomposition geçerlidir. Bu teorem $X^{\otimes n}$'yi, sıfırdan farklı $\sum_\lambda f^\lambda$ nesnenin direkt toplamı olarak yazar. Kısmi toplamlar bu uzunlukta bir zincirdir. @prop:ytab-sum-squares gereğince $\sum_\lambda (f^\lambda)^2 = n!$'dir ve $(\sum_\lambda f^\lambda)^2 \geq \sum_\lambda (f^\lambda)^2$ olur.

*Madde 2.* Bütün $\lambda$'lar için $S_\lambda(X) \neq 0$ olduğunu varsayın. @eq:dlgn-moderate içinde $N \geq 1$ alabiliriz. Madde 1 ve @eq:dlgn-moderate gereğince bütün $n$ için $n! \leq N^{2 n}$ olur. Ama $n$ 1 arttığında $n! / N^{2 n}$, $(n + 1) / N^2$ ile çarpılır ve bu çarpan $n + 1 \geq 2 N^2$ için en az $2$'dir. Demek ki oran sınırlı değildir; bu bir çelişkidir.

*Madde 3.* $\mu \vdash m$ ve $\lambda \vdash n$ olsun. @sec:dlgn-schur kısmındaki dallanma kuralını $n - m$ kez kullanırız: $S^\mu$, $S^\lambda$'nın $S_m$'ye kısıtlanışının bir toplam terimidir. Demek ki $e_\mu \in K[S_m] \subseteq K[S_n]$, $S^\lambda$ üzerinde, sıfırdan farklı bir $a$ elemanı olan bir matrisle etki eder; $a$, $i$ satırında ve $j$ sütununda olsun. O zaman $E^\lambda_{1i} \, e_\mu \, E^\lambda_{j1} = a \, e_\lambda$ olur. $X^{\otimes n}$ üzerindeki $P(e_\mu)$ idempotentinin görüntüsü $S_\mu(X) \otimes X^{\otimes (n - m)} = 0$'dır. Demek ki $P(e_\mu) = 0$ ve $P(e_\lambda) = a^{-1} P(E^\lambda_{1i}) P(e_\mu) P(E^\lambda_{j1}) = 0$ olur.
:::

::: figure fig:dlgn-growth {fig=f14-dlgn-growth width=0.95}
$\sum_\lambda f^\lambda$ sayısı (noktalar) ve $\sqrt{n!}$ alt sınırı (eğri), $2^n$ ve $3^n$ doğrularıyla birlikte. Düşey ölçek logaritmiktir. Hiçbir Schur funktörünün sıfırlamadığı bir nesnenin $X^{\otimes n}$ kuvvetlerinin uzunlukları bu noktalarda ya da onların üstündedir.
:::

Eğri $2^n$'yi $n = 9$'da geçer, çünkü $9! = 362\,880 > 4^9 = 262\,144$'tür; $3^n$'yi ise $n = 22$'de geçer.

Madde 3, @fig:dlgn-hook-shape içindeki şekli açıklar. $S_\lambda(X) \neq 0$ olan diyagramlar, kutu çıkarma altında kapalıdır. Bir $(p + 1, q + 1)$ kutusu bunların hepsinde eksikse en çok $p$ satırı ve $q$ sütunu doldururlar.

## Boyutlar tam sayıdır

::: corollary cor:dlgn-integer (Ilımlı büyüme boyutu bir tam sayı yapar)
$K$'nin karakteristiği 0 olsun. $\mathcal{C}$, $\operatorname{End}(I) = K$ olan ve $K$ üzerinde kompakt kapalı bir doğrusal monoidal kategori olan bir Abel kategorisi olsun. $\dim X$ bir tam sayı değilse bütün $n$ için $\operatorname{length}(X^{\otimes n}) \geq \sqrt{n!}$ olur ve $X$'in büyümesi ılımlı değildir.
:::

::: proof
İçerikler tam sayıdır. Demek ki @eq:dlgn-dimension içindeki hiçbir $t + c(i, j)$ çarpanı $0$ değildir ve bütün $\lambda$'lar için $\dim S_\lambda(X) \neq 0$ olur. Buna göre $S_\lambda(X) \neq 0$'dır ve @prop:dlgn-growth-schur uygulanır.
:::

Boyutun bir tam sayı olması hiçbir şey ispatlamaz: boyutu $-1$ olan, ama paritesi tek olan bir doğru olmayan ve büyümesi ılımlı olmayan bir nesne göreceğiz (@prop:dlgn-no-fibre).

::: check chk:dlgn-growth
1. $n = 4$ için $\sum_\lambda f^\lambda$'yı kanca uzunluklarından hesaplayın ve onu $\sqrt{4!}$ ile karşılaştırın.
2. Bütün $n$ için $X^{\otimes n}$'nin uzunluğu en çok $2^n$ ise $S_\lambda(X) = 0$ olan hangi $\lambda$'yı elde ederiz? Bu kısmın başındaki sayılardan $\lvert \lambda \rvert$ için bir sınır verin.
3. @cor:dlgn-integer içindeki gibi bir kategoride $\lambda = (2, 2)$ için $S_\lambda(X) = 0$ olsun. $\dim X$ hangi değerleri alabilir?
:::
