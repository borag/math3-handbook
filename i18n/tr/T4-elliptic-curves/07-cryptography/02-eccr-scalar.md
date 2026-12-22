---
title: Katları hızlı hesaplamak
source: content/T4-elliptic-curves/07-cryptography/02-eccr-scalar.md
source_hash: "db7cb4a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki her protokol, $n$ yaklaşık 256 bit olmak üzere $nP$ katlarını hesaplar. $P$'yi kendisiyle $n - 1$ kez toplamak söz konusu bile olamaz. T1'deki ardışık kare alma yöntemi (@alg:zn-power-mod) eğriye aktarılır; kare almanın yerini ikiye katlama alır.

## İkiye katla ve topla

$n = (d_{L-1} d_{L-2} \dots d_0)_2$ sayısını ikili düzende yazın ve $d_{L-1} = 1$ olsun. Böylece $L$, $n$'nin ikili basamak sayısıdır.

::: algorithm alg:eccr-double-add (İkiye katla ve topla)
Girdi: bir eliptik eğri üzerinde bir $P$ noktası ve ikili basamakları $d_{L-1} \dots d_0$ olan bir $n \geq 1$ tam sayısı.

1. $R \leftarrow P$ olsun.
2. $i = L - 2, L - 3, \dots, 0$ için: $R \leftarrow 2R$ yapın, sonra $d_i = 1$ ise $R \leftarrow R + P$ yapın.
3. $R$'yi döndürün.
:::

::: proposition prop:eccr-double-add-cost (İkiye katla ve topla yönteminin maliyeti)
$n \geq 1$ sayısının $L$ ikili basamağı olsun ve bunların $s$ tanesi 1 olsun. O zaman @alg:eccr-double-add, $L - 1$ ikiye katlama ve $s - 1$ toplama sonunda $nP$'yi döndürür. Toplamda en çok $2(L - 1) \leq 2 \log_2 n$ grup işlemi kullanır.
:::

::: proof
$m_i = (d_{L-1} \dots d_i)_2$ olsun; bu, baştaki basamaklardan $d_i$'ye kadar olan basamaklarla oluşan sayıdır. O zaman $m_{L-1} = 1$ ve $m_i = 2m_{i+1} + d_i$. 1. adımdan sonra $R = m_{L-1}P$ olur. $i$ için yapılan turdan önce $R = m_{i+1}P$ ise tur sonunda $R = (2m_{i+1} + d_i)P = m_iP$ olur. Sonuç $m_0P = nP$'dir. $L - 1$ turun her biri bir kez ikiye katlar ve baştaki basamaktan sonraki her 1 basamağı için bir kez toplar. Son olarak $s - 1 \leq L - 1$ ve $2^{L-1} \leq n$.
:::

İspat, çarpımların yerine toplamların geldiği @prop:zn-power-cost ispatıdır. @fig:eccr-double-add, $n = 89$ için izlenen adımları gösterir.

::: figure fig:eccr-double-add {fig=t4-eccr-double-add width=0.95}
$89 = 1011001_2$ için ikiye katla ve topla. Baştaki basamaktan sonra gelen altı basamağın her biri bir ikiye katlama (D) verir; her 1 basamağı ayrıca $P$'nin bir toplamasını (A) verir. $R$'de tutulan $P$ katı 1, 2, 4, 5, 10, 11, 22, 44, 88, 89 değerlerinden geçer: altı ikiye katlama ve üç toplama.
:::

256 bitlik rastgele bir $n$ için basamakların yaklaşık yarısı 1'dir. Dolayısıyla $nP$ yaklaşık 255 ikiye katlamaya ve 128 toplamaya mal olur. Algoritma Go dilinde şöyledir. `Add` fonksiyonu, bir cisim üzerinde grup işlemi olan @sec:eccr-ecm kısmındaki toplamadır.

```go file=examples/T4/ecc/scalar.go region=double-add
// DoubleAdd is nP for n >= 0, by doubling and adding along the binary
// digits of n from the left. It also returns the number of doublings and
// the number of additions it made.
func DoubleAdd(E *Curve, n *big.Int, P Point) (Point, int, int, error) {
    if n.Sign() == 0 {
        return E.O(), 0, 0, nil
    }
    R, dbl, add := P, 0, 0 // the leading digit 1 gives R = P
    for i := n.BitLen() - 2; i >= 0; i-- {
        var err error
        if R, err = Add(E, R, R); err != nil {
            return R, dbl, add, err
        }
        dbl++
        if n.Bit(i) == 1 {
            if R, err = Add(E, R, P); err != nil {
                return R, dbl, add, err
            }
            add++
        }
    }
    return R, dbl, add, nil
}
```

## İşaretli basamaklar

Bir eğri üzerinde çıkarma, toplama ile aynı maliyettedir; çünkü $-(x, y) = (x, y')$ ve $y' = -y$. Bu yüzden basamaklar $-1$, $0$ ve $1$ olabilir. $d_i \in \{-1, 0, 1\}$ olmak üzere $n = \sum_i d_i 2^i$ biçimindeki işaretli bir ikili açılım aynı döngüyü çalıştırır; $d_i = -1$ olduğunda $R \leftarrow R - P$ yapılır.

Yararlı açılımda sıfırdan farklı iki basamak yan yana bulunmaz. Buna bitişik olmayan biçim denir ve basamaklar sağdan gelir. $n$ çift sayı ise basamak 0'dır. $n$ tek sayı ise basamak $d = 2 - (n \bmod 4)$ olur ve bu 1 ya da $-1$'dir. Her iki durumda da $n$ yerine $(n - d)/2$ alınır ve devam edilir:
$$ d = \begin{cases} 0 , & n \text{ çift sayı} , \\ 2 - (n \bmod 4) , & n \text{ tek sayı} , \end{cases} \qquad n \leftarrow \frac{n - d}{2} . $$ {#eq:eccr-naf}
Tek sayı olan $n$ için $d$ seçimi $n - d$'yi 4'e bölünebilir yapar. Bu yüzden sonraki basamak 0'dır ve sıfırdan farklı iki basamak yan yana gelmez.

$n = 255 = 11111111_2$ için düz ikiye katla ve topla 7 ikiye katlama ve 7 toplama yapar. İşaretli biçim $255 = 2^8 - 1$ olduğundan 8 ikiye katlama ve bir çıkarma yapar. $n = 1000$ için ikili biçimde altı tane 1 basamağı vardır; $2^{10} - 2^5 + 2^3$ işaretli biçiminde ise sıfırdan farklı üç basamak vardır.

Sıfırdan farklı her basamaktan sonra zorunlu bir 0 gelir. Diğer yerlerde rastgele bir $n$, $1/2$ olasılıkla sıfırdan farklı basamak verir. Dolayısıyla sıfırdan farklı bir basamağı ortalama olarak bir zorunlu 0 ve sıfırdan farklı sonraki basamaktan önce bir 0 daha izler. Her üç basamaktan biri sıfırdan farklıdır; düz ikili düzende bu oran iki basamakta birdir. 256 bitlik $n$ için bu, 128 yerine yaklaşık 85 toplama demektir.

## Bölmesiz koordinatlar

@prop:glaw-formulas içindeki afin formüllerde her toplama, $\mathbb{F}_p$ içinde bir ters alma gerektirir. Genişletilmiş Öklid algoritmasıyla ters alma, bir çarpmadan kat kat yavaştır. Projektif koordinatlar, Bölüm 1'deki gibi bunu ortadan kaldırır: bir nokta bir $(X : Y : Z)$ üçlüsüdür ve $Z = 0$, $O$ noktasıdır.

Yaygın seçim, koordinatlara farklı ağırlıklar verir. Jacobi koordinatlarında $Z \neq 0$ olan $(X : Y : Z)$ üçlüsü, $(X/Z^2, Y/Z^3)$ afin noktasını gösterir. $u \neq 0$ olmak üzere $(u^2X : u^3Y : uZ)$ üçlüleri aynı noktayı gösterir ve $y^2 = x^3 + ax + b$ denklemi $Y^2 = X^3 + aXZ^4 + bZ^6$ olur. $Y \neq 0$ olan bir nokta için şunu yazın:
$$ S = 4XY^2 , \quad M = 3X^2 + aZ^4 , \quad X' = M^2 - 2S , \quad Y' = M(S - X') - 8Y^4 , \quad Z' = 2YZ . $$ {#eq:eccr-jacobian-double}
O zaman $2(X : Y : Z) = (X' : Y' : Z')$ olur. Bunu kontrol etmek için $x = X/Z^2$ ve $y = Y/Z^3$ alın. Teğetin eğimi $(3x^2 + a)/(2y) = M/Z'$ ve $2x = 8XY^2/Z'^2$ olur. Böylece $x(2P) = (M^2 - 2S)/Z'^2$ bulunur ve $y(2P)$ formülü aynı yolla çıkar.

$\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisindeki $G = (8 : 4 : 1)$ için @eq:eccr-jacobian-double şunları verir: $S = 512 \equiv 7$, $M = 193 \equiv 92$, $X' \equiv 67$, $Y' \equiv 7$ ve $Z' = 8$. Afin koordinatlara dönünce $x = 67/64 \equiv 67 \cdot 30 \equiv 91$ ve $y = 7/512 \equiv 7/7 = 1$ olur. Bu, $2G = (91, 1)$'dir; her adımda bir ters alma yerine sonda tek bir ters almayla bulunmuştur.

@eq:eccr-jacobian-double ile bir ikiye katlama, $\mathbb{F}_p$ içinde birkaç çarpmaya ve kare almaya mal olur; bir toplama biraz daha fazlasını ister. $nP$ hesabı boyunca sondaki tek bir ters alma, yüzlercesinin yerini tutar.

## Montgomery merdiveni

İkiye katla ve topla yöntemi yalnızca 1 basamakları için toplama yapar. Her adımın süresini ya da çektiği gücü ölçen bir casus, gizli $n$'nin basamaklarını okuyabilir. Montgomery merdiveni her basamak için aynı işi yapar [@montgomery1987].

::: algorithm alg:eccr-ladder (Montgomery merdiveni)
Girdi: bir $P$ noktası ve ikili basamakları $d_{L-1} \dots d_0$ olan bir $n \geq 1$ tam sayısı.

1. $R_0 \leftarrow O$ ve $R_1 \leftarrow P$ olsun.
2. $i = L - 1, L - 2, \dots, 0$ için: $d_i = 0$ ise $(R_0, R_1) \leftarrow (2R_0, R_0 + R_1)$ yapın; $d_i = 1$ ise $(R_0, R_1) \leftarrow (R_0 + R_1, 2R_1)$ yapın.
3. $R_0$'ı döndürün.
:::

Farkı her zaman $P$ olan iki yazmaç tutan bu yönteme **Montgomery merdiveni** (Montgomery ladder) denir.

::: proposition prop:eccr-ladder-correct (Merdiven doğru çalışır)
$m_i = (d_{L-1} \dots d_i)_2$ ve $m_L = 0$ olsun. 2. adımın $d_i$ basamağı için yapılan turundan sonra $R_0 = m_iP$ ve $R_1 = (m_i + 1)P$ olur. Böylece @alg:eccr-ladder tam olarak $L$ toplama ve $L$ ikiye katlama sonunda $nP$'yi döndürür.
:::

İspat @exr:eccr-ladder-proof alıştırmasıdır. İspat $m_i = 2m_{i+1} + d_i$ eşitliğine dayanır; bu eşitlik, iki durumun da ardışık katlardan oluşan çifti nasıl koruduğunu gösterir. @fig:eccr-ladder, $n = 11$ için izlenen adımları gösterir.

::: figure fig:eccr-ladder {fig=t4-eccr-ladder width=0.85}
$11 = 1011_2$ için merdiven. İki yazmaç $P$'nin ardışık $(m, m + 1)$ katlarını tutar: başlangıçta $(0, 1)$, sonra $(1, 2)$, $(2, 3)$, $(5, 6)$ ve $(11, 12)$. 0 basamağı $R_0$'ı, 1 basamağı $R_1$'i ikiye katlar; öbür yazmaç toplamı alır.
:::

```go file=examples/T4/ecc/scalar.go region=ladder
// Ladder is nP for n >= 0 by the Montgomery ladder. Every digit of n costs
// one addition and one doubling, whatever its value, and R1 - R0 = P
// before and after each step.
func Ladder(E *Curve, n *big.Int, P Point) (Point, error) {
    R0, R1 := E.O(), P
    for i := n.BitLen() - 1; i >= 0; i-- {
        var err error
        if n.Bit(i) == 0 {
            if R1, err = Add(E, R0, R1); err == nil {
                R0, err = Add(E, R0, R0)
            }
        } else {
            if R0, err = Add(E, R0, R1); err == nil {
                R1, err = Add(E, R1, R1)
            }
        }
        if err != nil {
            return R0, err
        }
    }
    return R0, nil
}
```

Bu kod, adımların sırasını gösterir; korumalı bir gerçekleştirme değildir: basamağa göre dallanma ve cisim aritmetiği de sabit sürede çalışmalıdır. Sabit $R_1 - R_0 = P$ farkının ikinci bir kullanımı vardır. $By^2 = x^3 + Ax^2 + x$ eğrisinde $R_0 + R_1$'in $x$-koordinatı, $R_0$, $R_1$ ve $P$'nin $x$-koordinatlarından bulunur. Bu yüzden merdiven yalnızca $x$-koordinatları üzerinde çalışabilir [@montgomery1987]. @sec:eccr-ecdsa kısmındaki Curve25519 bunun için tasarlanmıştır.

::: check chk:eccr-scalar
1. $n = 13$ için ikiye katla ve topla yönteminin geçtiği $P$ katlarını sıralayın ve ikiye katlamaları ile toplamaları sayın.
2. $\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisindeki $(53 : 62 : 2)$ Jacobi noktasının $3G = (89, 33)$ olduğunu gösterin.
3. $n = 6$ için merdiveni çalıştırın ve $(m, m + 1)$ çiftlerini sıralayın.
:::
