---
title: "Paydaları yok etmek"
source: content/G13-schemes/07-proj/01-prj-opening.md
source_hash: "0bc7a452"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün asallar için tek bir vektör

$\mathbb{P}^1(\mathbb{Q})$'da $P = (2/3 : 5/7)$ olsun. $21$ ile çarpar ve $P = (14 : 15)$'i elde ederiz. $14$ ve $15$ tam sayılarının ortak çarpanı yoktur. Demek ki her $p$ asalı için $(14, 15)$ vektörü $p$ modülünde sıfırdan farklıdır ve $\mathbb{F}_p$ üzerindeki projektif doğrunun bir noktasını verir:

| $p$ | $2$ | $3$ | $5$ | $7$ | $11$ |
|---|---|---|---|---|---|
| $(14 : 15)$ | $(0 : 1)$ | $(1 : 0)$ | $(1 : 0)$ | $(0 : 1)$ | $(3 : 4)$ |

$15/14$ sayısının $2$ modülünde ve $7$ modülünde bir değeri yoktur. $P$ noktasının vardır: sonsuzdaki $(0 : 1)$ noktası. $\mathbb{Q}^{n + 1}$'deki sıfırdan farklı her vektör, en büyük ortak böleni $1$ olan bir tam sayı vektörünün bir katıdır ve bu vektör işaret farkıyla biriciktir. Ona noktanın *ilkel tam sayı vektörü* deriz. Bunun şemalar için ne demek olduğunu @ex:schm-integer-points örneğinde gördük:
$$ \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}) = \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Q}) , \qquad \mathbb{A}^n_{\mathbb{Z}}(\mathbb{Z}) = \mathbb{Z}^n \ne \mathbb{Q}^n = \mathbb{A}^n_{\mathbb{Z}}(\mathbb{Q}) \quad (n \ge 1) . $$ {#eq:prj-integral-points}

@fig:prj-opening içindeki noktaların $24$ sayısı, Euler'in $\varphi$ fonksiyonuyla $4(\varphi(1) + \varphi(2) + \varphi(3) + \varphi(4))$'tür. Neden, $b \ge 2$ için $0 < a < b$ olan $\varphi(b)$ ilkel $(a, b)$ vektörü bulunması ve geri kalanı karenin simetrilerinin vermesidir.

## Kesirler için kural

Her seferinde bir $p$ asalına bakın. $(2/3, 5/7)$ vektörünün $3$-adik değerleri $-1$ ve $0$'dır. Değeri en küçük olan bileşene böler ve $\mathbb{Z}_{(3)}$ yerel halkası üzerinde, bileşenleri arasında bir tersinir eleman bulunan $(1, 15/14)$ vektörünü elde ederiz. Bu, $\mathbb{Z}_{(3)}$ değerleme halkası için değerleme ölçütündeki kaldırmadır (@ex:vlc-projective-space). $2$'de onun yerine $5/7$'ye böleriz. Paydaları yok etmek bunu her asalda bir kerede yapar. $\mathbb{Z}$ bir esas ideal bölgesi olduğundan işler. Bir Dedekind bölgesi üzerinde, halka üzerindeki noktalar ile onun kesirler cismi üzerindeki noktalar yine aynıdır (@prop:vlc-dedekind), ama ortak bir vektör bulunmayabilir.

Bir vektörü bir sayıyla çarptıktan sonra homojen bir denklemin çözümleri aynıdır. Demek ki akıl yürütme, $\mathbb{P}^n$'nin, katsayıları $\mathbb{Z}$'de olan homojen denklemlerle verilen her alt kümesi için işler. $u^2 + v^2 = 1$ çemberinin, bir tam sayı noktası olmayan $(3/5, 4/5)$ rasyonel noktası vardır. $x^2 + y^2 = z^2$ homojen denklemi onu $(3 : 4 : 5)$ tam sayı noktasına dönüştürür. $5$ modülünde bu nokta $(3 : 4 : 0)$'dır ve sonsuzdadır.

Böyle bir şema üzerindeki fonksiyonlar nelerdir? $\mathbb{P}^n_A$'nın $U_i$ parçası üzerinde bunlar $x_j/x_i$ oranlarının polinomlarıdır (@eq:schm-pieces). Her biri, $F$, derecesi $m$ olan bir form olmak üzere, bir $F/x_i^m$ kesridir. Vektörü bir tersinir elemanla çarptığımızda böyle bir kesrin değeri değişmez. Bütün bölümün kuralı budur: *bir fonksiyon yerel olarak, aynı dereceden iki homojen elemanın bir kesridir.* Kural yalnızca dereceyi kullanır. Derecelendirmesi olan her halka için, $A[x_0, \dots, x_n]$'nin bölüm halkaları için, dereceleri farklı değişkenler için ve sonlu sayıda elemanla üretilmeyen halkalar için bir anlamı vardır.

::: check chk:prj-opening
1. $(1/2 : 1/3 : 1/4)$'ün ve $(-3/5 : 9/10)$'un ilkel tam sayı vektörlerini bulun.
2. Hangi asallar üzerinde $(14 : 15)$ ve $(1 : 0)$'ın indirgemesi aynıdır?
3. $x_0^2/x_1^2$, $x_0^2/x_1$ ve $(x_0^2 + x_1^2)/(x_0x_1)$'den hangileri $\mathbb{P}^1$'in bir açık kümesi üzerinde fonksiyondur ve hangi küme üzerinde?
4. $\mathbb{P}^1(\mathbb{Q})$'nun kaç noktasının, bileşenlerinin mutlak değeri en çok $5$ olan bir ilkel tam sayı vektörü vardır?
:::
