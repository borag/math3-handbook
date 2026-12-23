---
title: Polinom değişmezliği
source: content/F5-computability/14-time/02-pnp-invariance.md
source_hash: "6ca24abc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Polinom zaman, birkaç şeritte ve yazmaç programlarında aynıdır, ama çarpma bir adıma mal olduğunda aynı değildir.

::: definition def:pnp-time-class (Zaman sınıfları)
Bir Turing makinesi, her $w$ kelimesinde durur ve $w \in A$ ise kafanın altında $1$, $w \notin A$ ise $0$ bırakırsa $A \subseteq \{ 0, 1 \}^*$ kümesine *karar verir*. $\mathrm{TIME}(t)$, $t_M(n) = O(t(n))$ olan tek şeritli bir $M$ makinesinin karar verdiği kümelerin sınıfıdır ve
$$ \mathrm{P} = \bigcup_{k \ge 1} \mathrm{TIME}(n^k) . $$
:::

::: lean def:pnp-time-class
:::

## Birkaç şerit

::: theorem thm:pnp-multitape (Birkaç şerit bir kareye mal olur) {lean="none: the proof builds a simulation of several tapes on one and counts its steps, and it is long"}
$M$, $k$ şeritli olsun, $A$ kümesine karar versin ve $t = t_M(n) \ge n \ge 1$ olsun. O zaman tek şeritli bir makine, uzunluğu $n$ olan kelimelerde $A$ kümesine en çok $(t + 1)(4t + 2k + 5) + 2t + 3 + c\,t$ adımda karar verir; burada $c$ bir sabittir. Yani $A \in \mathrm{TIME}(t^2)$ olur ve makinelerin birkaç şeridi olabiliyorsa P değişmez.
:::

::: proof
@thm:turm-multitape içindeki $M'$ makinesini alın ve $n \le t$ eşitsizliğini @eq:turm-square-bound içine koyun. Temizlik en çok $c_0(n + t) \le 2c_0 t$ adım sürer, bu yüzden $c = 2c_0$ işe yarar. $t \ge 1$ olduğundan sınır en çok $(4k + 23 + c) t^2$ olur.
:::

Kare genel olarak ortadan kaldırılamaz: Pal2, $3n + 4$ adım sürer ve @thm:kolm-palindromes gereğince palindromlar için çalışan her tek şeritli makine $n^2$ mertebesinde zaman ister.

## Yazmaç programları

::: theorem thm:pnp-register-cost (Yazmaç programları ve makineler) {lean="none: this library has no cost model for register programs with arithmetic yet"}
Girdiler ve çıktılar ikili tabanda sayılardır; baştaki sıfırlar yoktur ve $0$ boş kelimedir. $n$ girdinin uzunluğudur.

1. Aritmetik işlemli her $P$ yazmaç programı için şu koşulu sağlayan birkaç şeritli bir $M$ makinesi ve bir $c$ sabiti vardır: $M$ ancak ve ancak $P$ durursa durur ve çıktısı aynıdır. $P$'nin çalışmasının logaritmik maliyeti $C$ ise $M$ en çok $c(n + C)^2$ adım sürer.
2. Her tek şeritli $M$ makinesi için şu koşulu sağlayan, $\mathrm{mul}$ içermeyen bir $P$ yazmaç programı ve bir $c$ sabiti vardır: $P$ ancak ve ancak $M$ durursa durur ve $M$'nin şeridi $P$'nin yazmaçlarında kodlanır. $M$, $t$ adım sürerse $P$'nin birim maliyeti en çok $c(n + t + 1)$, logaritmik maliyeti en çok $c(n + t + 1)^2$ olur.
:::

::: proof
1. $M$, her yazmacı kendi şeridinde ikili tabanda, en düşük basamak önce olacak biçimde tutar ve üç çalışma şeridi kullanır. $\lambda$ maliyetli bir komut önce işlenenlerini çalışma şeritlerine kopyalar, böylece $i = j$ olması zarar vermez. Elde ya da ödünç içeren tek bir tarama, $\mathrm{inc}$, $\mathrm{dec}$, $\mathrm{add}$, $\mathrm{sub}$ ya da $\mathrm{half}$ işlemini en çok $c_0 \lambda$ adımda yapar. $\mathrm{mul}$, $R_k$'nin her basamağı için $R_j$'nin kaydırılmış bir kopyasını ekler; bu en çok $\lambda$ taramadır. Girdi ve çıktı $O(n + C + 1)$ adım sürer ve $\sum \lambda^2 \le (\sum \lambda)^2 = C^2$ olur.
2. @thm:turm-regm-simulates ispatını, $d = 2^b \ge |\Gamma|$ tabanıyla ve şeridi @eq:turm-move-numbers içindeki $L$ ve $R$ sayılarında tutarak izleriz. $d$ ile çarpmak $b$ tane $\mathrm{add}(i, i, i)$ komutudur, $\lfloor R / d \rfloor$ $b$ tane $\mathrm{half}$ komutudur ve $R \bmod d = R \mathbin{\dot -} d \lfloor R / d \rfloor$ olur. $P$ önce girdisinin basamaklarını en düşükten başlayarak $R$ içine taşır: her basamağın $i$ indisi için $R := d R + i$ ile, $O(n)$ komutta. Sonra $M$'nin her adımı en çok $c$ komuta mal olur. Boş olmayan hücreler en çok $n + t$ hücrelik bir bölgede bulunur, bu yüzden her komuta en çok $1 + 3b(n + t + 2)$ maliyet yazılır.
:::

Demek ki iki madde ve @thm:pnp-multitape gereğince bir küme, ancak ve ancak logaritmik maliyeti $n$'nin bir polinomuyla sınırlı olan bir yazmaç programı ona karar veriyorsa P içindedir.

## Birim maliyet

Birim maliyette $\mathrm{mul}$ bunu bozar, çünkü bir sayıyı karesine yükseltmek tek adımda sayının uzunluğunu iki katına çıkarır. Square programı şudur:
$$ \mathrm{inc}(2), \ \mathrm{inc}(2), \ \mathrm{dec}(1, 6), \ \mathrm{mul}(2, 2, 2), \ \mathrm{dec}(3, 3), \ \mathrm{add}(0, 2, 3), \ \mathrm{halt} , $$
burada $R_3 = 0$ olduğundan $\mathrm{dec}(3, 3)$ komutu $3$. satıra bir atlama olur.

::: proposition prop:pnp-unit-cost (Birim maliyet polinom değildir) {lean="none: this library has no cost model for register programs with arithmetic yet"}
$n$ girdisinde Square'in birim maliyeti $3n + 4$'tür ve çıktısı $2^{2^n}$'dir; bu sayının ikili tabanda $2^n + 1$ basamağı vardır. $n \mapsto 2^{2^n}$ fonksiyonunu ikili tabanda hesaplayan her Turing makinesi, $n$ girdisinde en az $2^n + 1 - \ell(n)$ adım sürer.
:::

::: proof
$3$'ten $5$'e kadar olan satırlardan, her biri üç komutluk $r$ geçiş yapıldıktan sonra $R_1 = n - r$ ve $R_2 = 2^{2^r}$ olur. Sonra $\mathrm{dec}(1, 6)$ atlar ve $\mathrm{add}$, $R_2$'yi $R_0$'a kopyalar, böylece birim maliyet $2 + 3n + 2$ olur. Çıktının boş olmayan $2^n + 1$ hücresi vardır ve bunların en çok $\ell(n)$ tanesi girdiyi tutmuştu. Bir adım bir hücre yazar.
:::

$\ell(n) \le 3n + 4$ olduğundan, @thm:pnp-register-cost içindeki logaritmik maliyetin aksine, birim maliyetin hiçbir polinomu bir Turing makinesinin zamanını sınırlamaz.

`Run`, $10$ girdisinde Square için $34$ birim maliyet ve $4188$ logaritmik maliyet verir; çıktının $1025$ basamağı vardır (@fig:pnp-unit-cost).

::: figure fig:pnp-unit-cost {fig=f5-pnp-unit-cost width=1.0}
Square programı, $n = 0, \dots, 10$ girdilerinde, logaritmik ölçekte. $3n + 4$ birim maliyeti yavaş büyür; çıktının $2^n + 1$ uzunluğu ve logaritmik maliyet ise her $n$ ile iki katına çıkar.
:::

Pratikte çözülebilen problemlerin P içindeki problemler olduğunu söyleyen ilkeye **Cobham-Edmonds tezi** (Cobham-Edmonds thesis) denir [@cobham1965; @edmonds1965]. Church-Turing tezi gibi (@def:murec-church-turing) bu da ispatlanamaz.

::: check chk:pnp-invariance
1. Üç şeritli bir makine $5n^2 + n$ zamanda çalışıyor. @thm:pnp-multitape tek şerit için hangi üssü verir?
2. @thm:pnp-register-cost ispatı işlenenleri neden önce kopyalar?
3. Square, $3$ girdisinde ne çıktı verir ve birim maliyeti kaçtır?
:::
