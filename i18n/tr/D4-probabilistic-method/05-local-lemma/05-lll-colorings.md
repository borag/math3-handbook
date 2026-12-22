---
title: "Liste boyamaları ve yönlü çizgelerde döngüler"
source: content/D4-probabilistic-method/05-local-lemma/05-lll-colorings.md
source_hash: "65739557"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda rastgele seçim, her köşe için bir renktir. Kötü olaylar yereldir: iki ucu aynı renkte olan bir ayrıt ya da bütün çıkış komşuları kendisiyle aynı renkte olan bir köşe.

## Liste boyamaları

D3'ten hatırlayın: bir $L$ liste ataması, bir çizgenin her $v$ köşesine bir $L(v)$ renk kümesi verir. Bir $L$-boyaması, her $v$ için $c(v) \in L(v)$ olan bir uygun boyamadır (@def:lcol-list-assignment). $L(v)$'nin bir rengi $v$'nin az sayıda komşusunun listesinde bulunuyorsa, listelerden yapılan rastgele bir seçim nadiren çatışır.

::: theorem thm:lll-list-coloring (Az çatışmalı listeler) {lean="none: rests on the local lemma, and list colorings are not in Mathlib"}
$G$ sonlu bir çizge, $d \ge 1$ bir tam sayı ve $L$, $G$'nin, her $v$ köşesi için $|L(v)| \ge 2ed$ olan bir liste ataması olsun. Her $v$ köşesi ve her $c \in L(v)$ rengi için, $v$'nin, $c \in L(u)$ olan en çok $d$ komşusu $u$ bulunduğunu varsayalım. O zaman $G$'nin bir [[list-coloring|$L$-boyaması]] vardır.
:::

::: proof
$\ell = \lceil 2ed \rceil$ olsun. Her listenin yerine, tam olarak $\ell$ renginden oluşan bir alt kümesini koyun; küçük listeler için bir $L$-boyaması $L$ için de bir $L$-boyamasıdır ve varsayım hâlâ geçerlidir. $c(v)$'yi $L(v)$'den düzgün dağılımla, köşeler için birbirinden bağımsız olarak seçin. Her $uv$ ayrıtı ve her $c \in L(u) \cap L(v)$ rengi için $A_{uv, c}$, $c(u) = c(v) = c$ olayı olsun. O zaman $\mathbb{P}(A_{uv, c}) = 1/\ell^2$ olur ve boyama, ancak ve ancak böyle hiçbir olay gerçekleşmezse bir $L$-boyamasıdır.

$A_{uv, c}$ olayını $c(u)$ ve $c(v)$ belirler. Bir $A_{uw, c'}$ olayında $u$, $\ell$ tane $c' \in L(u)$ renginden biriyle yer alır ve her $c'$ için $u$'nun en çok $d$ komşusu $w$'nin listesinde $c'$ vardır. Demek ki en çok $\ell d$ olayda $u$, en çok $\ell d$ olayda $v$ yer alır ve $A_{uv, c}$ ikisinde de sayılır. @lem:lll-variables gereğince, olayların, derecesi en çok $2\ell d - 2$ olan bir bağımlılık çizgesi vardır. $\ell \ge 2ed$ olduğundan
$$ e \cdot \frac{1}{\ell^2} \, (2 \ell d - 1) < \frac{2ed}{\ell} \le 1 , $$
ve @cor:lll-symmetric bir $L$-boyaması verir.
:::

Listelerin aynı olması gerekmez ve $G$'nin [[choice-number|seçim sayısı]] büyük olabilir: koşul her renge ayrı ayrı bakar. Yeniden örnekleme algoritması boyamayı bulur. @fig:lll-list içindeki gibi, çatışan bir ayrıtın iki ucunun renklerini yeniden çeker.

::: example ex:lll-list-k33 ($K_{3,3}$ üzerinde listeler)
$G = K_{3,3}$, parçaları da $\{u_1, u_2, u_3\}$ ve $\{v_1, v_2, v_3\}$ olsun. $\{1, \dots, 18\}$'in $6(i - 1) + 2(j - 1) + 1$ ve $6(i - 1) + 2(j - 1) + 2$ renkleri $u_i v_j$ ikilisine aittir. Her köşe, bulunduğu üç ikilinin renklerini, yani 6 renkli bir liste alır. $L(v)$'nin bir rengi, $v$'nin tek bir komşusunun listesindedir, bu yüzden $d = 1$ ve $2e \approx 5.44 \le 6$ olur. Demek ki @thm:lll-list-coloring uygulanır. Burada $u_i v_j$ ayrıtında bir çatışma için iki ucun da, iki ortak renginden aynı olanı seçmesi gerekir.
:::

::: figure fig:lll-list {fig=d4-lll-list width=1}
$\{1, \dots, 18\}$'den alınan 6 renkli listelerle $K_{3,3}$ çizgesi; her $u_i v_j$ ikilisine iki renk aittir (@ex:lll-list-k33), bu yüzden $d = 1$ ve $2ed \approx 5.44 \le 6$ olur. Seçilen renkler (kalın yazılmış), yeniden örnekleme algoritmasından (tohum 3) 2 yeniden örneklemeden sonra gelir: $u_1, u_2, u_3$ sırasıyla 4, 11, 17 ve $v_1, v_2, v_3$ sırasıyla 14, 9, 5 alır.
:::

## Yönlü çizgelerde uzunluğu çift sayı olan döngüler

Her köşesinin çıkış derecesi en az 1 olan bir [[directed-graph|yönlü çizgede]] yönlü bir döngü vardır: bir köşe tekrarlanana kadar yayları izleyin. N. Alon ve N. Linial, çıkış dereceleri büyük olduğunda ve giriş dereceleri onlardan çok büyük olmadığında uzunluğu çift sayı olan bir döngü bulmak için yerel lemmayı kullandı [@alonlinial1989].

::: proposition prop:lll-even-cycle (Uzunluğu çift sayı olan döngüler) {lean="none: rests on the local lemma"}
$D$, her köşesinin [[out-degree|çıkış derecesi]] en az $\delta \ge 1$ ve giriş derecesi en çok $\Delta$ olan sonlu bir yönlü çizge olsun. Şu eşitsizlik geçerliyse:
$$ e \, (\Delta \delta + 1) \, 2^{-\delta} \le 1 , $$ {#eq:lll-even-cycle}
$D$'nin uzunluğu çift sayı olan bir yönlü döngüsü vardır.
:::

::: proof
Her köşenin çıkış derecesi tam olarak $\delta$ olana kadar yay silin. Giriş dereceleri büyümez ve yeni çizgenin bir döngüsü $D$'nin de bir döngüsüdür. $v$'nin $\delta$ çıkış komşusunun kümesi için $N^+(v)$ yazın.

Her köşeyi 0'a ya da 1'e, bağımsız olarak ve düzgün dağılımla boyayın ve $A_v$, $v$'nin bütün çıkış komşularının $v$'nin renginde olması olayı olsun. Hiçbir $A_v$'nin gerçekleşmediğini varsayalım. Herhangi bir $v_0$ köşesinden başlayın ve $v_t$'den, öteki renkte olan bir $v_{t+1}$ çıkış komşusuna geçin. Yürüyüş boyunca renkler almaşır. Çizge sonludur, bu yüzden daha önceki bir $v_i$'ye eşit olan bir $v_j$ vardır; böyle en küçük $j$'yi alın. O zaman $v_i, \dots, v_{j-1}$, uzunluğu $j - i$ olan yönlü bir döngüdür ve $v_i$ ile $v_j$ aynı renkte olduğundan $j - i$ çift sayıdır.

$v$'yi sabitleyin. $N^+(v)$'nin dışındaki köşelerin her boyaması için, $A_v$ olayının koşullu olasılığı $2^{-\delta}$'dır, çünkü $\delta$ çıkış komşusunun $v$'nin rengini alması gerekir. @lem:lll-variables lemmasının ispatındaki gibi bu boyamalar üzerinden toplamak, $A_v$'nin, $N^+(v)$'nin dışındaki renklerin belirlediği her olaydan bağımsız olduğunu gösterir. $A_u$ olayını $u$'nun ve $N^+(u)$'nun renkleri belirler. Demek ki $A_v$, $u \notin N^+(v)$ ve $N^+(u) \cap N^+(v) = \emptyset$ olan $A_u$'lardan karşılıklı bağımsızdır. $\delta$ tane $u \in N^+(v)$ köşesi vardır. Her $w \in N^+(v)$'nin $v$'den başka en çok $\Delta - 1$ giriş komşusu vardır, bu yüzden en çok $\delta (\Delta - 1)$ tane $u \ne v$ köşesi için $N^+(u) \cap N^+(v) \ne \emptyset$ olur. Demek ki olayların, derecesi en çok $\delta \Delta$ olan bir bağımlılık çizgesi vardır ve @eq:lll-even-cycle, $p = 2^{-\delta}$ ve $d = \delta \Delta$ ile @eq:lll-symmetric koşuludur. @cor:lll-symmetric gereğince bütün $A_v$'lerden kaçınan bir boyama vardır.
:::

İspat, @lem:lll-variables lemmasının çizgesini kullanmaz. O çizge $A_v$'yi, $v \in N^+(u)$ olan her $A_u$ ile, yani en çok $\Delta$ olayla daha birleştirirdi. Daha ince argüman, $v$'nin rengi bilindiğinde $A_v$'nin bağımsız kalmasını kullanır. Aynı ispat, 2 renk yerine $k$ renkle, uzunluğu $k$ ile bölünen bir döngü verir (@exr:lll-even-cycle-mod-k).

::: check chk:lll-colorings
1. @thm:lll-list-coloring teoreminde $d = 3$ olduğunda listeler ne kadar uzun olmalıdır?
2. @prop:lll-even-cycle önermesinin ispatında önce yay silmemize neden izin vardır?
3. $u \in N^+(v)$ olduğunda $A_v$ ve $A_u$ neden genel olarak bağımsız değildir?
:::
