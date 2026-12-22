---
title: Serbest modüllerin alt modülleri
source: content/A4-rings/09-pid-modules/02-snf-submodules.md
source_hash: "e62d0678"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F^n$ uzayının bir alt uzayının en çok $n$ vektörden oluşan bir tabanı vardır. Bir halka üzerinde bu durum bozulabilir. $\mathbb{Z}[x]$ içinde $(2, x)$ ideali, $\mathbb{Z}[x]^1$ serbest modülünün bir alt modülüdür ve @pit:snf-not-pid bunun bir tabanı olmadığını gösterir. Bir esas ideal bölgesi üzerinde doğrusal cebirdeki önerme geçerli kalır, ama bölme yapamadığımız için yeni bir ispat gerekir.

::: theorem thm:snf-submodule-free (Serbest bir modülün alt modülleri)
$R$ bir esas ideal bölgesi ve $N$, $R^n$ modülünün bir alt modülü olsun. O zaman $N$ serbesttir ve rankı en çok $n$'dir.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 0$ için $R^0$ modülü $0$'dır, $N$ de öyledir ve tabanı boştur.

$n \geq 1$ olsun ve $\pi: R^n \to R$ bir vektörü son bileşenine göndersin. Bu bir homomorfizmadır, bu yüzden $\pi(N)$, $R$'nin bir alt modülüdür, yani bir idealdir. $R$ bir esas ideal bölgesi olduğundan bir $d \in R$ için $\pi(N) = (d)$ olur. $N' = N \cap \ker \pi$ çekirdeği, $N$'nin son bileşeni $0$ olan vektörlerinden oluşur. Bu çekirdek, $R^{n-1}$'in bir kopyası olan $R^{n-1} \oplus 0$ modülünün bir alt modülüdür. Tümevarım varsayımı gereğince $N'$ modülünün $k \leq n - 1$ olmak üzere $h_1, \dots, h_k$ tabanı vardır.

$d = 0$ ise $N = N'$ olur ve işimiz biter. Değilse $\pi(h) = d$ olacak şekilde $h \in N$ seçin. $h_1, \dots, h_k, h$ kümesinin $N$ için bir taban olduğunu gösteririz. $v \in N$ olsun. O zaman bir $c \in R$ için $\pi(v) = cd$ olur. Bu yüzden $v - ch$, $N$ içindedir ve son bileşeni $0$'dır. Yani $v - ch \in N'$ olur ve bazı $a_i \in R$ için $v - ch = a_1 h_1 + \dots + a_k h_k$ olur. Bu, $v$'yi bir doğrusal bileşim olarak yazar. Bağımsızlık için $a_1 h_1 + \dots + a_k h_k + ch = 0$ olsun. $\pi$'yi uygulayın: $cd = 0$. $R$ bir tamlık bölgesi ve $d \neq 0$ olduğundan $c = 0$ olur. $h_i$ bağımsız olduğundan $a_1 = \dots = a_k = 0$ olur. Böylece $N$ serbesttir ve rankı $k + 1 \leq n$'dir.
:::

::: lean thm:snf-submodule-free
:::

Bu ispat, A3 içindeki @thm:fab-subgroup-free ispatıdır ve tek bir değişiklik içerir. A3, $\mathbb{Z}$ grubunun bir alt grubunun $d\mathbb{Z}$ olduğunu kullandı. Burada $R$'nin bir idealinin $(d)$ olduğunu ve $R$'de sıfır bölen bulunmadığını kullanırız. $R$ üzerindeki varsayımın devreye girdiği iki yer bunlardır.

::: example ex:snf-submodules (Alt modüllerin tabanları)
1. $N = \{ (a, b) \in \mathbb{Z}^2 : a + b \text{ çift} \}$ olsun. $(1, 1) \in N$ olduğundan $N$'nin vektörlerinin son bileşenleri $\mathbb{Z}$'yi doldurur. Bu yüzden $d = 1$ ve $h = (1, 1)$ olur. $N$'nin son bileşeni $0$ olan vektörleri, $a$ çift olmak üzere $(a, 0)$ vektörleridir ve tabanları $(2, 0)$'dır. Böylece $N$'nin tabanı $(2, 0), (1, 1)$ olur.
2. $N = \{ (f, g) \in \mathbb{Q}[x]^2 : f(1) = g(1) \}$ olsun. $N$, $(1, 1)$ vektörünü içerir, bu yüzden yine $d = 1$ olur. $N$'nin $(f, 0)$ vektörleri için $f(1) = 0$ olur, yani $f$, $x - 1$'in bir katıdır. Böylece $N$'nin tabanı $(x - 1, 0), (1, 1)$ olur.
3. $\mathbb{Z}$'nin $2\mathbb{Z}$ alt modülü rankı $1$ olan serbest bir modüldür, yani rankı $\mathbb{Z}$'ninkiyle aynıdır ve $\mathbb{Z}$'nin tamamı değildir. Tabanı olan $2$, $\mathbb{Z}$'nin bir tabanına genişletilemez. $F^n$ uzayının alt uzayları için bu iki durumun hiçbiri olmaz.
:::

::: pitfall pit:snf-not-pid (Başka halkalar üzerinde)
İki varsayım da gereklidir.

1. $R = \mathbb{Z}[x]$ olsun. Bu, esas ideal bölgesi olmayan bir tamlık bölgesidir. $R$ içinde herhangi iki $a$ ve $b$ elemanı için $b \cdot a - a \cdot b = 0$ olur. Bu yüzden serbest bir idealin tabanı tek elemanlıdır ve ideal esastır. $(2, x)$ ideali esas değildir (Bölüm 4), bu yüzden $R^1$ modülünün serbest olmayan bir alt modülüdür.
2. $R = \mathbb{Z}/6$ olsun. Bu, sıfır bölenleri olan bir esas ideal halkasıdır. $R^1$ modülünün $\{0, 2, 4\}$ alt modülünün $3$ elemanı vardır. Rankı $k$ olan serbest bir $R$-modülünün $6^k$ elemanı vardır, bu yüzden bu alt modül serbest değildir.
:::

Teorem, bölümün geri kalanında ihtiyaç duyacağımız sonlu sunumları verir.

::: proposition prop:snf-presentation-exists (Sonlu sunumlar)
$R$ bir esas ideal bölgesi ve $M$, $n$ elemanla gerilen bir $R$-modülü olsun.

1. $M$'nin her alt modülü en çok $n$ elemanla gerilir.
2. $M$'nin $k \leq n$ olmak üzere, sütunları bağımsız olan $n \times k$ boyutunda bir sunum matrisi vardır.
:::

::: proof
$\pi: R^n \to M$, $e_i$ vektörünü $i$. üretece göndersin. @prop:modh-quotient-of-free gereğince $\pi$ örtendir. $M$'nin bir $L$ alt modülü için $\pi^{-1}(L)$, $R^n$ modülünün bir alt modülüdür. @thm:snf-submodule-free gereğince bunun en çok $n$ elemanlı bir tabanı vardır ve bu elemanların görüntüleri $L$'yi gerer. Bu, 1. maddeyi ispatlar. 2. madde için $L = 0$ alın: $K = \ker \pi$ çekirdeğinin, $k \leq n$ olmak üzere $c_1, \dots, c_k$ tabanı vardır. Sütunları $c_j$ olan matris $K$'yi gerer, bu yüzden $R^n / K \cong M$ modülünü sunar ve sütunları bağımsızdır.
:::

::: lean prop:snf-presentation-exists
:::

$\mathbb{Z}$ üzerinde 1. madde, A3 içindeki @cor:fab-subgroup-fg sonucudur. Esas ideal bölgesi olmayan bir halka üzerinde bu madde bozulabilir. Bölüm 11, sonlu üreteçli bir modülün her alt modülünün sonlu üreteçli olduğu halkaları inceler ve @exr:modh-not-finitely-generated bunun yanlış olduğu bir halka verir.

::: check chk:snf-submodules
1. $N = \{ (a, b, c) \in \mathbb{Z}^3 : a + 2b + 3c = 0 \}$ modülünün bir tabanını, @thm:snf-submodule-free ispatındaki yöntemle bulun. Rankı kaçtır?
2. $\mathbb{Q}[x]$ içindeki $(x^2 - 1, x - 1)$ ideali serbest midir? Bir taban ya da bir gerekçe verin.
3. $\mathbb{Z}^2$'nin rankı $2$ olan ama $\mathbb{Z}^2$'ye eşit olmayan bir alt modülünü ve rankı $1$ olan bir alt modülünü verin.
:::
