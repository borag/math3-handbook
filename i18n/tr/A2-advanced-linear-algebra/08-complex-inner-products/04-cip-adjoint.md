---
title: Eşlenik operatör
source: content/A2-advanced-linear-algebra/08-complex-inner-products/04-cip-adjoint.md
source_hash: "5063e423"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karmaşık bir $A$ matrisi için @eq:cip-move formülü $A$'yı iç çarpımın bir yuvasından diğerine taşır: $\langle Az, w \rangle = \langle z, A^*w \rangle$. Bu kısımda aynısını, sonlu boyutlu karmaşık iç çarpım uzayları arasındaki bir $T : V \to W$ doğrusal dönüşümü için yaparız. $T^*$ eşlenik operatörü $W$'den $V$'ye geri gider ve ortonormal tabanlarda matrisi eşlenik devriktir. Bölümün geri kalanı ve Bölüm 9, operatörleri $T$ ile $T^*$'ın birbirine nasıl bağlandığına göre sınıflandırır.

## Varlık

$W$'den bir $w$ seçin. $v \mapsto \langle w, Tv \rangle$ dönüşümü $V$ üzerinde bir doğrusal fonksiyoneldir, çünkü $T$ doğrusaldır ve ikinci yuva doğrusaldır. @thm:cip-riesz gereğince bu dönüşümün $V$ içinde bir Riesz vektörü vardır. Bu vektöre $T^*w$ deriz.

::: theorem thm:cip-adjoint-exists (Eşlenik operatörün varlığı)
$V$ ve $W$ sonlu boyutlu karmaşık iç çarpım uzayları ve $T : V \to W$ doğrusal olsun. Şu koşulu sağlayan tek bir $T^* : W \to V$ dönüşümü vardır:
$$ \langle T^*w, v \rangle = \langle w, Tv \rangle \quad \text{şu vektörlerin her biri için: } v \text{, uzay: } V \text{; } w \text{, uzay: } W . $$ {#eq:cip-adjoint}
$T^*$ dönüşümü doğrusaldır.
:::

::: proof
Her $w$ için $v \mapsto \langle w, Tv \rangle$ dönüşümünün Riesz vektörü, @eq:cip-adjoint ile $T^*w$ için izin verilen tek vektördür. Demek ki $T^*$ vardır ve tektir. Doğrusallık için $W$'den $w_1$, $w_2$ ve bir skaler $c$ alın. Her $v$ için şu eşitlik geçerlidir:
$$ \langle T^*(w_1 + cw_2), v \rangle = \langle w_1 + cw_2, Tv \rangle = \langle w_1, Tv \rangle + \overline{c}\,\langle w_2, Tv \rangle = \langle T^*w_1 + cT^*w_2, v \rangle . $$
Birinci yuvadan gelen iki eşlenik birbirini götürür. Böylece $T^*(w_1 + cw_2) = T^*w_1 + cT^*w_2$ olur.
:::

::: lean thm:cip-adjoint-exists
:::

::: definition def:cip-adjoint (Eşlenik operatör)
@thm:cip-adjoint-exists içindeki $T^*$ dönüşümüne $T$'nin **eşlenik operatör**ü (adjoint) denir.
:::

::: lean def:cip-adjoint
:::

@eq:cip-adjoint eşitliğinin eşleniği, yuvaları yer değiştirmiş aynı kuralı verir: $\langle v, T^*w \rangle = \langle Tv, w \rangle$.

## Eşlenik operatörün matrisi

$e_1, \dots, e_n$, $V$'nin bir ortonormal tabanı ve $f_1, \dots, f_m$, $W$'nin bir ortonormal tabanı olsun. @eq:cip-coordinates gereğince $Te_k$'nın $j$. koordinatı $\langle f_j, Te_k \rangle$'dır. Bu yüzden $T$'nin $A$ matrisinin elemanları $a_{jk} = \langle f_j, Te_k \rangle$'dır. Aynı biçimde $T^*$'ın matrisinin elemanları şunlardır:
$$ \langle e_j, T^*f_k \rangle = \overline{\langle T^*f_k, e_j \rangle} = \overline{\langle f_k, Te_j \rangle} = \overline{a_{kj}} . $$
Demek ki $T^*$'ın matrisi $A^*$, yani $T$'nin matrisinin eşlenik devriğidir. Standart tabanlı $\mathbb{C}^n$ üzerinde bu yine @eq:cip-move olur.

::: pitfall pit:cip-adjoint-basis (Ortonormal olmayan bir taban)
“Eşlenik operatörün matrisi eşlenik devriktir” kuralı yalnızca ortonormal tabanlarda geçerlidir. $\mathbb{C}^2$ üzerinde @ex:cip-weighted içindeki $\langle z, w \rangle = \overline{z_1}w_1 + 2\overline{z_2}w_2$ çarpımını alın. $Te_1 = 0$ ve $Te_2 = e_1$ olsun. Eşlenik devrik $T^*e_1 = e_2$ sonucunu akla getirir, ama $\langle e_2, e_2 \rangle = 2 \neq 1 = \langle e_1, Te_2 \rangle$. Doğru değer $T^*e_1 = \tfrac12 e_2$'dir. Önce ortonormal bir tabana geçin, burada $e_1$ ve $e_2/\sqrt2$.
:::

## Kurallar

Eşlenik operatör, eşlenik devriğin kurallarına uyar:
$$ (S + T)^* = S^* + T^*, \quad (cT)^* = \overline{c}\,T^*, \quad (T^*)^* = T, \quad (ST)^* = T^*S^*, \quad I^* = I . $$ {#eq:cip-adjoint-rules}
Her kural @thm:cip-adjoint-exists içindeki teklikten çıkar. $ST$ için $\langle w, STu \rangle = \langle S^*w, Tu \rangle = \langle T^*S^*w, u \rangle$ olur. Bu yüzden $T^*S^*$, $(ST)^*$'ı tanımlayan özelliği taşır. $T$ tersinir ise $T^*(T^{-1})^* = (T^{-1}T)^* = I^* = I$ olur, dolayısıyla $(T^{-1})^* = (T^*)^{-1}$.

::: check chk:cip-adjoint-scalar
$\mathbb{C}^n$ üzerinde $T = 3iI$ olsun. $T^*$'ı bulun. $(cI)^* = cI$ eşitliğini sağlayan $c$ skalerlerini de bulun.
:::

## Çekirdekler ve görüntüler

A1, gerçek bir matrisin sıfır uzayının satır uzayının ortogonal tümleyeni olduğunu gösterdi. Eşlenik operatör bunu her $T : V \to W$ doğrusal dönüşümü için verir. Bir $w$ vektörü ancak ve ancak her $v$ için $\langle T^*w, v \rangle = 0$ ise, yani her $v$ için $\langle w, Tv \rangle = 0$ ise $\ker T^*$ içindedir. Böylece şunlar bulunur:
$$ \ker T^* = (\operatorname{range} T)^{\perp}, \qquad \operatorname{range} T^* = (\ker T)^{\perp} , $$ {#eq:cip-kernel-range}
ve $T$ ile $T^*$ yer değiştirince de aynı iki denklem geçerlidir. @exr:cip-kernel-range alıştırması ikinci denklemi birinciden ispatlamanızı ister. @fig:cip-adjoint-diagram içindeki resim, rankı 1 olan gerçek bir dönüşüm için dört alt uzayı çizer.

::: figure fig:cip-adjoint-diagram {fig=a2-cip-adjoint-diagram width=0.95}
Matrisi $\frac15\begin{pmatrix} 2 & 4 \\ 1 & 2 \end{pmatrix}$ ve rankı 1 olan $\mathbb{R}^2$ üzerindeki $T$ dönüşümünün dört alt uzayı. $V$ içinde $\ker T$ doğrusu $\operatorname{range} T^*$ doğrusuna diktir, $W$ içinde de $\operatorname{range} T$ doğrusu $\ker T^*$ doğrusuna diktir. $v = (1, 1)$ vektörü (renkli), $v_0 \in \ker T$ ve $v_1 \in \operatorname{range} T^*$ olmak üzere $v_0 + v_1$ olarak ayrışır ve $Tv = Tv_1 = (1.2, 0.6)$ olur.
:::

Rank-sıfırlık teoremiyle birlikte ikinci denklem, $T$ ile $T^*$'ın rankının aynı olduğunu gösterir.

## Fonksiyonlar üzerinde bir eşlenik operatör

::: example ex:cip-derivative (Trigonometrik polinomlar üzerinde türev)
$V$, $-N \le k \le N$ için $e_k(x) = e^{ikx}$ fonksiyonlarının germesi olsun. İç çarpım @eq:cip-integral ile verilsin ve $D f = f'$ olsun. $D e_k = ik\,e_k$ olduğundan $D$, $V$'yi $V$'ye gönderir. $V$ içindeki $f$ ve $g$ için kısmi integrasyon şunu verir:
$$ \langle Df, g \rangle = \frac{1}{2\pi}\Big[\overline{f(x)}\,g(x)\Big]_0^{2\pi} - \frac{1}{2\pi}\int_0^{2\pi} \overline{f(x)}\,g'(x)\,dx = -\langle f, Dg \rangle , $$
çünkü $f$ ve $g$ fonksiyonlarının 0 ve $2\pi$ noktalarındaki değerleri aynıdır. Böylece $D^* = -D$ olur. $e_{-N}, \dots, e_N$ tabanında $D$'nin matrisi köşegen elemanları $ik$ olan köşegen matristir ve bu sonuçla uyuşur. $-iD$ dönüşümü için $(-iD)^* = i(-D) = -iD$ olur, yani kendi eşleniğine eşittir. Kuantum mekaniğinde $-iD$ momentum operatörüdür ve @sec:cip-self-adjoint böyle bir operatörün özdeğerlerinin neden gerçek olduğunu gösterir.
:::

## Eşlenik operatör ve dual dönüşüm

Bölüm 3, $T : V \to W$ doğrusal dönüşümünün $T' : W^* \to V^*$ dual dönüşümünü $T'(\psi) = \psi \circ T$ ile tanımladı (@def:dual-map). Eşlenik operatör, Riesz temsili üzerinden görülen dual dönüşümdür. $\psi = \langle w, \cdot \rangle$ ise $T'(\psi)$ dönüşümü $v \mapsto \langle w, Tv \rangle$ olur ve Riesz vektörü $T^*w$'dır. Dual tabanlarda $T'$'nin matrisi $A^{\mathsf T}$'dir ve $A^*$'daki eşlenikler, eşlenik doğrusal olan iki Riesz dönüşümünden gelir.
