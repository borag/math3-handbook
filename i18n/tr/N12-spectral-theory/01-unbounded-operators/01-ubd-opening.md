---
title: "Sınırlı olamayan bir operatör"
source: content/N12-spectral-theory/01-unbounded-operators/01-ubd-opening.md
source_hash: "9cdf23ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir doğru üzerindeki bir parçacığın, $\lVert f \rVert_2 = 1$ olan bir $f \in L^2(\mathbb{R})$ dalga fonksiyonu vardır. Konumu $Q$ operatörü, momentumu $P$ operatörüdür; bunlar şöyle verilir:
$$ (Q f)(x) = x f(x) , \qquad (P f)(x) = -i f'(x) . $$ {#eq:ubd-position-momentum}
İki formülden hiçbirinin her $f \in L^2(\mathbb{R})$ için anlamlı olduğu doğru değildir. İkisi de $\mathcal{S}(\mathbb{R})$ Schwartz uzayında (@def:ftr-schwartz) anlamlıdır ve bu uzayı kendi içine götürür. @prop:ftr-schwartz-dense gereğince bu uzay $L^2(\mathbb{R})$'de yoğundur.

$f \in \mathcal{S}(\mathbb{R})$ için çarpım kuralı $P Q f = -i (x f)' = -i f - i x f'$ ve $Q P f = -i x f'$ verir. Demek ki şu geçerlidir:
$$ (PQ - QP) f = -i f \qquad \text{şu fonksiyonların her biri için: } f \in \mathcal{S}(\mathbb{R}) . $$ {#eq:ubd-ccr}
Bu, $\hbar = 1$ olan birimlerde, Heisenberg'in komütasyon bağıntısıdır.

## İlk engel: iz

Sonlu boyutta bağıntı basit bir nedenle olanaksızdır. $P$ ve $Q$, $m \times m$ matrislerse $\operatorname{tr}(PQ) = \operatorname{tr}(QP)$'dir, dolayısıyla $\operatorname{tr}(PQ - QP) = 0$ olur, oysa $\operatorname{tr}(-iI) = -im$'dir.

::: example ex:ubd-truncation
$B$, $k = 1, \dots, m-1$ için $B_{k+1, k} = \sqrt{k}$ olan ve öteki bütün elemanları $0$ olan $m \times m$ matris olsun ve şunları alalım:
$$ Q_m = \tfrac{1}{\sqrt 2} (B + B^T) , \qquad P_m = \tfrac{i}{\sqrt 2} (B - B^T) . $$
Bunlar, $e^{-x^2/2}$ ölçeğindeki ilk $m$ Hermite fonksiyonunun gerdiği uzay üzerinde $Q$ ve $P$'nin, bu uzaya kesilmiş matrisleridir. Doğrudan bir hesap $B^T B = \operatorname{diag}(1, 2, \dots, m-1, 0)$ ve $B B^T = \operatorname{diag}(0, 1, \dots, m-1)$ verir, dolayısıyla şu elde edilir:
$$ P_m Q_m - Q_m P_m = i (B B^T - B^T B) = -i \operatorname{diag}(1, \dots, 1, 1 - m) . $$
Bağıntı, $i(m - 1)$ olan son köşegen eleman dışında sağlanır. Bu eleman zorunludur: izi $0$ yapan odur.
:::

İz akıl yürütmesi sonsuz boyutta ayakta kalmaz, çünkü orada $I$'nın izi yoktur. Norm, ayakta kalan bir akıl yürütme verir.

## Wielandt teoremi

::: theorem thm:ubd-wielandt (Wielandt teoremi)
$X \ne \{0\}$ normlu bir uzay, $P$ ve $Q$ da $X$ üzerinde sınırlı operatörler olsun. O zaman her $c \ne 0$ için $PQ - QP \ne c I$'dır.
:::

::: proof
$c \ne 0$ olmak üzere $PQ - QP = cI$ olduğunu varsayalım. Tümevarımla şunu gösterelim:
$$ P Q^n - Q^n P = n c \, Q^{n-1} \qquad (n \ge 1) . $$ {#eq:ubd-wielandt-step}
$n = 1$ için bu, varsayımdır. $n$ için geçerliyse şu elde edilir:
$$ P Q^{n+1} - Q^{n+1} P = (P Q^n - Q^n P) Q + Q^n (P Q - Q P) = n c \, Q^n + c \, Q^n = (n + 1) c \, Q^n . $$

Önce her $n$ için $Q^n \ne 0$ olduğunu varsayalım. @eq:ubd-wielandt-step gereğince şu geçerlidir:
$$ n |c| \lVert Q^{n-1} \rVert \le \lVert P \rVert \lVert Q^n \rVert + \lVert Q^n \rVert \lVert P \rVert \le 2 \lVert P \rVert \lVert Q \rVert \lVert Q^{n-1} \rVert . $$
$\lVert Q^{n-1} \rVert > 0$ ile bölün. O zaman her $n$ için $n |c| \le 2 \lVert P \rVert \lVert Q \rVert$ olur; bu, büyük $n$ için yanlıştır.

Aksi hâlde $m \ge 1$, $Q^m = 0$ olan en küçük tam sayı olsun. $X \ne \{0\}$ olduğundan $Q^0 = I \ne 0$'dır. @eq:ubd-wielandt-step gereğince $m c \, Q^{m-1} = P Q^m - Q^m P = 0$, dolayısıyla $Q^{m-1} = 0$ olur ve bu, $m$'nin seçimiyle çelişir.
:::

@ex:ubd-truncation örneğindeki matrisler için, ispattaki oran $n$ gibi büyümek yerine $2 \lVert P_m \rVert \lVert Q_m \rVert$'nin altında kalır (@fig:ubd-opening).

## Fiziğin operatörlerinin neden tanım kümeleri vardır

::: corollary cor:ubd-no-bounded-ccr (Sınırlı konum ve momentum yoktur)
$D$, $\mathcal{H}$'nin yoğun bir alt uzayı, $P$ ve $Q$ da $D$'den $D$'ye, $x \in D$ için $(PQ - QP) x = -i x$ olan doğrusal dönüşümler olsun. O zaman $P$ ve $Q$'dan en az biri $D$ üzerinde sınırlı değildir. $P$ ve $Q$, $\mathcal{H}$'nin tamamında tanımlıysa bunlardan en az biri simetrik değildir.
:::

::: proof
İkisinin de $D$ üzerinde sınırlı olduğunu varsayalım. Yoğun bir alt uzay üzerindeki sınırlı bir doğrusal dönüşümün, düzgün süreklilik gereğince, $\mathcal{H}$'ye tek bir sınırlı genişlemesi vardır. Genişlemelere $\tilde P$ ve $\tilde Q$ diyelim. O zaman $\tilde P \tilde Q - \tilde Q \tilde P$ ve $-iI$ sınırlıdır ve $D$ üzerinde aynıdır, dolayısıyla $\mathcal{H}$ üzerinde de aynıdır; bu, @thm:ubd-wielandt ile çelişir. $P$ ve $Q$, $\mathcal{H}$ üzerinde tanımlı ve simetrikse @thm:omap-hellinger-toeplitz gereğince ikisi de sınırlıdır; birinci iddia bunu dışlar.
:::

Kuantum mekaniğinde gözlenebilirler simetriktir: $\langle P f, g \rangle = \langle f, P g \rangle$. $\mathcal{S}(\mathbb{R})$ üzerindeki $P$ ve $Q$ için bu, bir kısmi integrasyondan çıkar. Demek ki @cor:ubd-no-bounded-ccr, bunlardan en az birinin sınırsız olduğunu ve $L^2(\mathbb{R})$'nin tamamında simetrik operatörlere genişletilemeyeceklerini söyler. Gerçekte ikisi de sınırsızdır. $f \in \mathcal{S}(\mathbb{R})$ ve $s > 0$ için $f_s(x) = \sqrt{s} f(s x)$ alınırsa $\lVert f_s \rVert_2 = \lVert f \rVert_2$ olur, oysa $\lVert P f_s \rVert_2 = s \lVert P f \rVert_2$ ve $\lVert Q f_s \rVert_2 = s^{-1} \lVert Q f \rVert_2$'dir.

::: check chk:ubd-opening
1. @eq:ubd-ccr eşitliğini $f(x) = e^{-x^2/2}$ için kontrol edin.
2. @thm:ubd-wielandt teoreminin ispatı $P$ ve $Q$'nun sınırlı olduğunu nerede kullanır?
3. @ex:ubd-truncation örneğinde $m = 2$ olsun. $Q_2$ ve $P_2$'yi yazın ve $P_2 Q_2 - Q_2 P_2$'yi hesaplayın.
:::
