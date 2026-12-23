---
title: "LOOP programları"
source: content/F5-computability/03-primitive-recursion/04-prec-loop.md
source_hash: "d8eb6570"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@alg:prec-eval içindeki döngü, turlarını başlamadan önce belirlenmiş bir sayıda yapar. Yalnızca böyle döngüleri olan bir programlama dili bu noktayı açıkça gösterir. Bu dilin programları sonsuza kadar çalışamaz ve hesapladıkları fonksiyonlar tam da ilkel özyinelemeli fonksiyonlardır.

::: definition def:prec-loop-program (LOOP programı)
$R_0, R_1, R_2, \dots$ yazmaçları üzerinde, her biri şu dört türden birinden olan komutların sonlu bir listesine **LOOP programı** (LOOP program) denir:

1. $R_i \leftarrow 0$;
2. $R_i \leftarrow R_i + 1$;
3. $R_i \leftarrow R_j$;
4. $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$; burada $Q$ bir LOOP programıdır ve döngünün *gövdesi*dir.

Program komutlarını sırayla çalıştırır. Bir döngü, başlarken $R_i$ içindeki $n$ sayısını okur ve gövdesini $n$ kez çalıştırır. Gövde içinde $R_i$'de yapılan bir değişiklik $n$'yi değiştirmez. Program, $R_1, \dots, R_k$ yazmaçlarında $x_1, \dots, x_k$ ve diğer her yazmaçta $0$ ile başlatıldığında, her $x \in \mathbb{N}^k$ için $R_0$ içinde $f(x)$ ile bitiyorsa $f \colon \mathbb{N}^k \to \mathbb{N}$ fonksiyonunu *hesaplar*.
:::

::: lean def:prec-loop-program
:::

Bir programın *derinliği*, birbirinin içine yerleştirilmiş döngülerin en büyük sayısıdır. Döngüsü olmayan bir programın derinliği $0$'dır. Her LOOP programı durur. Bunu program üzerinden tümevarımla görürüz: döngüsüz bir komut tek adımdır ve bir döngü, duran bir programı sabit sayıda kez çalıştırır. Bu yüzden bir LOOP programı, herhangi $k \ge 1$ sayıda argümanın bir tam fonksiyonunu hesaplar.

::: algorithm alg:prec-loop (Bir LOOP programını çalıştırın)
Girdi: bir $p$ LOOP programı ve $r$ yazmaçları. Çıktı: sonundaki yazmaçlar ve yürütülen komutların sayısı.

1. $s \leftarrow 0$
2. $p$'nin her $I$ komutu için sırayla: $s \leftarrow s + 1$ yapın ve
   - $I$ komutu $R_i \leftarrow 0$, $R_i \leftarrow R_i + 1$ ya da $R_i \leftarrow R_j$ ise $r$'yi komutun söylediği gibi değiştirin;
   - $I$ komutu $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$ ise $n \leftarrow r_i$ yapın ve $n$ kez $Q$'yu $r$ üzerinde bu algoritmayla çalıştırıp sayısını $s$'ye ekleyin
3. $r$ ve $s$ değerlerini döndürün
:::

Paketteki `RunLoop` fonksiyonu bunu yapar. Bir döngü, başladığında tek komut sayılır:

```go file=examples/F5/prec/loop.go region=loop
// RunLoop runs a LOOP program on the registers r and returns the number of
// instructions it executes, counting a loop once on entry. The number of
// passes of a loop is read once, when the loop starts, so changes to its
// register inside the body do not change it.
func RunLoop(p []LInstr, r []int) int {
    steps := 0
    for _, in := range p {
        steps++
        switch in.Op {
        case LZero:
            r[in.R] = 0
        case LInc:
            r[in.R]++
        case LCopy:
            r[in.R] = r[in.S]
        case LLoop:
            for n := r[in.R]; n > 0; n-- {
                steps += RunLoop(in.Body, r)
            }
        }
    }
    return steps
}
```

AddL programı, $R_0 \leftarrow R_1$ komutunu ve ardından $\mathrm{LOOP}\ R_2\ \mathrm{DO}\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$ komutunu içerir ve derinliği $1$'dir. MultL, $R_0$'ı sıfırlar ve $R_2$ üzerindeki bir döngünün içine $R_1$ üzerinde bir döngü yerleştirir. Derinliği $2$'dir. @fig:prec-loop, faktöriyel için FactL programını @prop:prec-arithmetic içindeki özyinelemeyle yan yana koyar. Dıştaki döngü $y$ üzerindeki özyinelemedir ve içteki iki döngü çarpmadır. $4$ girdisinde $63$ komut yürütür: dış döngünün dışında $4$ komut ve $y$. turda $4 + y\bigl(1 + (y - 1)!\bigr)$ komut. Bu sayılar $y = 1, 2, 3, 4$ için $6$, $8$, $13$ ve $32$'dir.

::: figure fig:prec-loop {fig=f5-prec-loop width=1.0}
Solda, derinliği $3$ olan FactL LOOP programı. Dış döngünün $y$. turundan önce $R_0 = (y - 1)!$ olur. Tur, $R_2$'ye $1$ ekler, böylece $R_2 = y$ olur. $R_0$'ı $R_3$'e kaydeder, $R_0$'ı sıfırlar ve $R_3$'ü $R_0$'a $R_2$ kez ekler, böylece $R_0 = y \cdot (y - 1)! = y!$ olur. Sağda, programın izlediği özyineleme ve $4$ girdisinde her turdan sonra $R_2$ ile $R_0$ yazmaçları. Çalışma $63$ komut yürütür.
:::

## LOOP, ilkel özyinelemeli fonksiyonları hesaplar

::: theorem thm:prec-loop (LOOP programları ve ilkel özyineleme) {lean="none: this library has no LOOP programs yet"}
Bir $f \colon \mathbb{N}^k \to \mathbb{N}$ fonksiyonu, ancak ve ancak onu hesaplayan bir LOOP programı varsa ilkel özyinelemelidir.
:::

::: proof
*İlkel özyinelemeli fonksiyonların LOOP programları vardır.* Terimler üzerinden tümevarımla, $k$ argümanlı her $t$ terimi için $t$'yi hesaplayan ve ayrıca $R_1, \dots, R_k$ yazmaçlarını olduğu gibi bırakan bir $P_t$ programı kurarız. $P_t$ programı $R_0, \dots, R_{m_t}$ yazmaçlarını kullansın.

- $\operatorname{zero}$ için program $R_0 \leftarrow 0$'dır. $\operatorname{succ}$ için $R_0 \leftarrow R_1$, $R_0 \leftarrow R_0 + 1$'dir. $\operatorname{proj}^k_i$ için $R_0 \leftarrow R_i$'dir.
- Bir $P$ programını verilen yazmaçlar üzerinde alt program olarak çalıştırmak için yazmaçlarını yeni yazmaçlarla yeniden adlandırın ve hepsini sıfırlayın. Argümanları yeniden adlandırılmış $R_1, \dots, R_k$ içine kopyalayın, programı çalıştırın ve yeniden adlandırılmış $R_0$'ını değerin istendiği yere kopyalayın. Sıfırlama, önceki turlar yazmaçlarında ne bırakmış olursa olsun, alt programın @def:prec-loop-program içindeki bir çalışma gibi başlamasını sağlar.
- $g \circ (f_1, \dots, f_l)$ için: $P_{f_1}, \dots, P_{f_l}$ programlarını $R_1, \dots, R_k$ üzerinde alt program olarak çalıştırın ve değerlerini yeni $S_1, \dots, S_l$ yazmaçlarında saklayın. Sonra $P_g$ programını $S_1, \dots, S_l$ üzerinde alt program olarak çalıştırın ve değeri $R_0$'a koyun.
- $k + 1$ argümanlı $\operatorname{Rec}(f, g)$ için: $P_f$ programını $R_1, \dots, R_k$ üzerinde alt program olarak çalıştırın ve değeri yeni bir $H$ yazmacına koyun. Yeni bir $Y$ yazmacını $Y \leftarrow 0$ yapın. Sonra şunu çalıştırın:
$$ \mathrm{LOOP}\ R_{k + 1}\ \mathrm{DO}\ \ H \leftarrow P_g(R_1, \dots, R_k, Y, H);\ \ Y \leftarrow Y + 1\ \ \mathrm{END}, $$
burada gövdenin ilk komutu $P_g$ programını alt program olarak çalıştırır. Son olarak $R_0 \leftarrow H$ yapın. Döngü $y = x_{k + 1}$ tur yapar ve $i$. turdan sonra, tümevarımla, $H = h(x, i)$ ve $Y = i$ olur. $\operatorname{Rec}(a, g)$ biçimi, $H \leftarrow 0$ ile ve $a$ tane $H \leftarrow H + 1$ komutuyla başlar.

Her durumda program yalnızca $R_0$'a ve yeni yazmaçlara yazar, bu yüzden $R_1, \dots, R_k$'yı değiştirmez.

*LOOP programları ilkel özyinelemeli fonksiyonları hesaplar.* $P$ programı $f$'yi hesaplasın ve yalnızca $m \ge k$ olmak üzere $R_0, \dots, R_m$ arasındaki yazmaçları kullansın. Yazmaç değerlerinin vektörünü $r = (r_0, \dots, r_m)$ olarak yazın ve $P(r)$, $P$'nin $r$'den başlayan çalışmasının sonundaki vektör olsun. $P$ üzerinden tümevarımla, $m + 1$ argümanlı her $r \mapsto P(r)_j$ bileşeninin ilkel özyinelemeli olduğunu gösteririz.

- Üç basit komut bir bileşeni $0$'a, $r_i + 1$'e ya da $r_j$'ye değiştirir ve diğerlerini korur: her bileşen bir izdüşüm, bir sabit ya da bir izdüşümün ardılıdır.
- Boş program her bileşeni korur, bu yüzden her bileşen bir izdüşümdür.
- $n \ge 2$ için $I_1 \cdots I_n$ listesi önce $I_1$'i, sonra geri kalanı çalıştırır, bu yüzden sonucun her bileşeni parçaların bileşenlerinin bir bileşkesidir.
- $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$ için $Q$'nun ilkel özyinelemeli bileşenleri $q_0, \dots, q_m$ olsun. Bir vektörü @prop:prec-coding ile tek bir sayı olarak kodlayın: $c(r) = \operatorname{code}(r_0, \dots, r_m)$. $G(r, 0) = c(r)$ ve
$$ G(r, t + 1) = \operatorname{code}\bigl(q_0(e_1, \dots, e_{m + 1}), \dots, q_m(e_1, \dots, e_{m + 1})\bigr), \quad e_j = \operatorname{entry}(G(r, t), j), $$
yinelemesi bir ilkel özyinelemedir ve $t$ üzerinden tümevarımla $G(r, t)$, $Q$'nun $r$'den başlayarak $t$ kez çalıştırılmasının kodudur. Döngü $Q$'yu tam $r_i$ kez çalıştırır, bu yüzden sonucunun bileşenleri $\operatorname{entry}(G(r, r_i), j + 1)$ olur ve bunlar ilkel özyinelemelidir.

Böylece $f(x) = P(0, x_1, \dots, x_k, 0, \dots, 0)_0$ olur; bu, $P$'nin bir bileşeninin izdüşümler ve $0$ sabitiyle bileşkesidir.
:::

İki yön birer çeviridir ve yapıyı korur: bir özyineleme bir döngüye, bir döngü bir özyinelemeye dönüşür. Bir LOOP programını yazmak bir terimi yazmaktan kolaydır, bir terim üzerinde tümevarımla akıl yürütmek ise daha kolaydır.

## Derinlik

Derinliği $1$ olan bir döngü, AddL'deki gibi toplar. Derinlik $2$, MultL'deki gibi çarpar ve şimdiden $2^x$'i verir: Pow2L programı önce $R_0 \leftarrow 1$ yapar, sonra $x$ kez $R_0$'ı $R_2$'ye kopyalar ve içteki bir döngüyle $R_2$'yi $R_0$'a ekler. Derinlik $3$ kuvvet kuleleri verir. Meyer ve Ritchie LOOP programlarını derinliğe göre sınıflandırdı ve bir programın derinliğinin, hesapladığı fonksiyonların ne kadar hızlı büyüyebileceğini ve çalışmalarının ne kadar süreceğini sınırladığını gösterdi [@meyer1967]. Daha fazla derinlik kesin olarak daha fazla fonksiyon verir. @sec:prec-ackermann aynı büyümeyle öbür taraftan karşılaşır: her sabit derinliği aşan bir fonksiyonla.

::: check chk:prec-loop
1. $R_0 \leftarrow R_1$, $\mathrm{LOOP}\ R_1\ \mathrm{DO}\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$ programı neyi hesaplar? Gövde ayrıca $R_1 \leftarrow R_1 + 1$ komutunu da içerseydi ne olurdu?
2. $\operatorname{pred}(x)$ için derinliği $1$ olan bir LOOP programı yazın. (İpucu: bir sayacın son iki değerini tutun.)
3. FactL programının $0$, $1$ ve $2$ girdilerinde yürüttüğü komutları sayın.
:::
