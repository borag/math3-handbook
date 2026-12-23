---
title: Kuvvet yöntemi
source: content/C1-numerical-analysis/09-eigenvalue-computation/02-evc-power.md
source_hash: "2b75245d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir özvektörü bulmanın en basit yolu, $A$ ile tekrar tekrar çarpmaktır. A1 bu **kuvvet yöntemi**ni (power method) tanıttı (@alg:power-method) ve bir özdeğer mutlak değerce diğerlerinden kesin büyük olduğunda yöntemin yakınsadığını ispatladı (@prop:power-method). Bu kısımda hızı açılarla ölçeceğiz ve simetrik matrislerde Rayleigh bölümünün vektörden iki kat hızlı yakınsadığını göstereceğiz.

## Yöntem ve yakınsama hızı

Özdeğerleri $\lvert \lambda_1 \rvert \ge \lvert \lambda_2 \rvert \ge \dots \ge \lvert \lambda_n \rvert$ olacak şekilde sıralayın ve $\lvert \lambda_1 \rvert > \lvert \lambda_2 \rvert$ ise $\lambda_1$ özdeğerine baskın deyin. Her adım $A$ ile çarpar ve uzunluğu 1 olacak şekilde ölçekler. A1'deki (@def:eig-rayleigh) Rayleigh bölümü $R(x) = x^{*} A x / x^{*} x$, $\lambda_1$ için kestirimi verir:

```go file=examples/C1/eigen/eigen.go region=power
mulVec(A, x, y)            // y = A x_k
rq = append(rq, dot(x, y)) // the Rayleigh quotient of the unit vector x_k
s := norm(y)
for i := range x {
    x[i] = y[i] / s // x_{k+1} = A x_k / ||A x_k||
}
```

Her adımdaki iş, $A$ ile bir çarpımdır. Bu yüzden yöntem büyük seyrek matrislere uygundur. Doğrular arasındaki açı için $\angle(x, v) \in [0, \pi/2]$ yazarız ve $\cos \angle(x, v) = \lvert x^{*} v \rvert / (\lVert x \rVert \lVert v \rVert)$ olur.

::: theorem thm:evc-power-rate (Kuvvet yönteminin yakınsama hızı) {lean="none: the proof needs the expansion of the iterates in a basis of eigenvectors and bounds of the angles, and it is long"}
$A$ köşegenleştirilebilir olsun; baskın bir $\lambda_1$ özdeğeri ve buna ait bir $v_1$ özvektörü olsun. Özvektör tabanında $x_0$'ın $v_1$ boyunca $c_1$ bileşeni sıfırdan farklı olsun. O zaman kuvvet yönteminin $x_k$ yinelemeleri, $A$ ve $x_0$'a bağlı bir $C$ sabiti için $\sin \angle(x_k, v_1) \le C \lvert \lambda_2 / \lambda_1 \rvert^{k}$ eşitsizliğini sağlar. $A$ gerçek simetrik ise
$$ \tan \angle(x_k, v_1) \le \Bigl\lvert \frac{\lambda_2}{\lambda_1} \Bigr\rvert^{k} \tan \angle(x_0, v_1) . $$ {#eq:evc-power-tan}
:::

::: proof
$x_k$ vektörü, $A^{k} x_0$ vektörünün bir katıdır. @prop:power-method gereğince $A^{k} x_0 = c_1 \lambda_1^{k} (v_1 + e_k)$ ve $\lVert e_k \rVert \le K \lvert \lambda_2 / \lambda_1 \rvert^{k}$ olur. $v_1 + e_k$ ile $v_1$ arasındaki açının sinüsü, $v_1 + e_k$ vektörünün $v_1$ doğrusuna uzaklığının $\lVert v_1 + e_k \rVert$'ye bölümüdür. $\lVert e_k \rVert \le \lVert v_1 \rVert / 2$ olduğunda bu değer en çok $2 \lVert e_k \rVert / \lVert v_1 \rVert$'dir. Bundan önceki sonlu sayıda $k$ için sinüs en çok 1'dir ve daha büyük bir $C$ bunları kapsar. $A$ simetrik ise özvektörlerden oluşan bir ortonormal taban alalım ve $x_0 = \sum_i c_i v_i$ yazalım. O zaman $A^{k} x_0 = \sum_i c_i \lambda_i^{k} v_i$ olur ve şunu elde ederiz:
$$ \tan \angle(A^{k} x_0, v_1) = \frac{\bigl( \sum_{i \ge 2} \lvert c_i \rvert^{2} \lvert \lambda_i \rvert^{2k} \bigr)^{1/2}}{\lvert c_1 \rvert \, \lvert \lambda_1 \rvert^{k}} \le \Bigl\lvert \frac{\lambda_2}{\lambda_1} \Bigr\rvert^{k} \frac{\bigl( \sum_{i \ge 2} \lvert c_i \rvert^{2} \bigr)^{1/2}}{\lvert c_1 \rvert} , $$
burada son kesir $\tan \angle(x_0, v_1)$'dir.
:::

@fig:evc-power-vectors içindeki resim, simetrik durumu düzlemde, oran $\frac{1}{2}$ iken gösterir. Her adım, $v_1$ ile yapılan açının tanjantını yarıya indirir.

::: figure fig:evc-power-vectors {fig=c1-evc-power-vectors width=0.45}
Özdeğerleri 2 ve 1, özvektörleri $30^\circ$ ve $120^\circ$ yönünde olan simetrik $2 \times 2$ matris için kuvvet yöntemi. $x_0 = (0, 1)$ noktasından başlayan $x_1, \dots, x_6$ birim yinelemeleri $v_1$'e doğru döner.
:::

## Simetrik bir matrisin Rayleigh bölümü

Simetrik bir matris için bölüm, vektörden daha doğrudur. A1 bunu $v_1$'e yakın bir vektör için gösterdi; burada genel biçimini veriyoruz.

::: theorem thm:evc-rayleigh-symmetric (Rayleigh bölümünün karesel doğruluğu)
$A$ gerçek simetrik olsun, özdeğerleri $\lambda_1, \dots, \lambda_n$ ve ortonormal özvektörleri $v_1, \dots, v_n$ olsun. Bir $j$ için $\theta = \angle(x, v_j)$ olsun. O zaman
$$ \lvert R(x) - \lambda_j \rvert \le (\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta . $$ {#eq:evc-rayleigh-error}
Dolayısıyla kuvvet yönteminde $\lvert R(x_k) - \lambda_1 \rvert \le (\lambda_{\max} - \lambda_{\min}) \tan^{2} \angle(x_0, v_1) \, \lvert \lambda_2 / \lambda_1 \rvert^{2k}$ olur.
:::

::: proof
$\lVert x \rVert = 1$ olmak üzere $x = \sum_i c_i v_i$ yazalım. Böylece $\lvert c_j \rvert = \cos\theta$ ve $\sum_{i \ne j} c_i^{2} = \sin^{2}\theta$ olur. O zaman
$$ R(x) - \lambda_j = \sum_i c_i^{2} \lambda_i - \lambda_j \sum_i c_i^{2} = \sum_{i \ne j} c_i^{2} (\lambda_i - \lambda_j) , $$
ayrıca her $\lvert \lambda_i - \lambda_j \rvert \le \lambda_{\max} - \lambda_{\min}$ olur. Kuvvet yöntemi için $\sin \le \tan$ eşitsizliğini ve @eq:evc-power-tan eşitsizliğini kullanırız.
:::

::: lean thm:evc-rayleigh-symmetric
:::

@fig:evc-power içindeki resimde yöntem, özdeğerleri $10, 8, 5, 3, 2, 1$ olan simetrik bir $6 \times 6$ matris üzerinde çalıştırılır. İki teoremin öngördüğü gibi açı her adımda $0.8$ çarpanıyla, bölümün hatası $0.64$ çarpanıyla küçülür. On adım, vektörün bir, özdeğerin iki basamağını verir.

::: figure fig:evc-power {fig=c1-evc-power width=0.8}
$A = Q \operatorname{diag}(10, 8, 5, 3, 2, 1) Q^{\mathsf T}$ için, $x_0 = (1, \dots, 1)$ noktasından başlayan kuvvet yöntemi. Siyah: $x_k$ ile $v_1$ arasındaki açı. Vurgulu: Rayleigh bölümünün hatası. Kesikli doğruların adım başına eğimi $0.8$ ve $0.64$'tür.
:::

Simetrik olmayan bir matriste $\sin\theta$ cinsinden birinci mertebeden hata terimleri birbirini götürmez. O zaman bölüm de yalnızca vektörün $\lvert \lambda_2/\lambda_1 \rvert$ hızıyla yakınsar.

## Yöntem ne zaman başarısız olur

$\lvert \lambda_1 \rvert > \lvert \lambda_2 \rvert$ varsayımı şarttır. A1 iki başarısızlık gösterdi (@ex:eig-power-fail). $\lambda_2 = -\lambda_1$ ise çift ve tek yinelemeler iki farklı vektöre yakınsar ve genel olarak hiçbiri özvektör değildir (@exr:evc-power-opposite). Gerçek bir matrisin $r e^{\pm i\phi}$ biçiminde baskın bir karmaşık özdeğer çifti varsa, gerçek yinelemeler iki özvektörün düzleminde döner ve hiçbir zaman durulmaz. İki durum da aynı anda iki vektörle çalışan bir yöntem gerektirir; bu da Kısım 4'e götürür.

$c_1 = 0$ tam olarak sağlanıyorsa, yinelemeler kesin aritmetikte $v_2, \dots, v_n$ vektörlerinin germesinde kalır. Kayan noktada yuvarlama hataları $v_1$ boyunca bir bileşeni geri getirir ve bu bileşen sonra büyür. Rastgele bir başlangıç, $c_1 = 0$ olmasını olasılığı sıfır olan bir olay yapar.

::: pitfall pit:evc-power-stop
İki ardışık Rayleigh bölümü birbirini tuttuğunda durmayın. $\lvert \lambda_2/\lambda_1 \rvert = 0.999$ ise, vektör doğru olmadan çok önce bölümler altı basamağa kadar birbirine uyar. Durmaya $\lVert A x_k - R(x_k) x_k \rVert$ artığına bakarak karar verin ve bu artığın neyi sınırlayıp neyi sınırlamadığını @pit:evc-small-residual uyarısından hatırlayın.
:::

::: check chk:evc-power
1. Özdeğerler $4, 3.9, 1$ olsun. Kuvvet yöntemi yaklaşık kaç adımda vektöre bir basamak kazandırır?
2. $\tan\angle(x_0, v_1) = 1$ ve $\lvert \lambda_2/\lambda_1 \rvert = \frac{1}{2}$ iken, simetrik bir matris için 10 adım sonraki açıyı sınırlayın.
3. Kuvvet yöntemi, düzlemin $90^\circ$'lik dönmesi için neden başarısız olur?
:::
