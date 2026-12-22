---
title: Özet
source: content/F5-computability/03-primitive-recursion/summary.md
source_hash: "12f29e6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Başlangıç fonksiyonları $\operatorname{zero}$, $\operatorname{succ}$ ve $\operatorname{proj}^k_i$ izdüşümleridir. Bileşke tek başına yalnızca sabitleri ve $x_i + c$ fonksiyonlarını verir (@def:prec-initial, @sec:prec-initial).
- İlkel özyineleme $h(x, 0) = f(x)$ ve $h(x, y + 1) = g(x, y, h(x, y))$ eşitlikleriyle bir $h$ fonksiyonu tanımlar. Bu, $y$ kez çalışan bir döngüdür (@def:prec-primitive-recursion, @eq:prec-schema, @fig:prec-schema). İlkel özyinelemeli fonksiyonlar, bileşke ve özyineleme ile kurulmuş bir terimin gösterdiği fonksiyonlardır (@def:prec-primitive-recursive, @fig:prec-tree). Toplama, çarpma, kuvvetler, faktöriyel ve kesik çıkarma bunların arasındadır (@prop:prec-arithmetic). Bu fonksiyonlar tam ve hesaplanabilirdir (@alg:prec-eval, @thm:prec-computable).
- İlkel özyinelemeli yüklemler bağlaçlar, sınırlı niceleyiciler, durumlarla tanım ve sınırlı minimizasyon altında kapalıdır (@def:prec-bounded-minimization, @thm:prec-closure, @fig:prec-bounded). Asallar, $p_n$, üsler ve Bölüm 1'deki dizilerin kodları ilkel özyinelemelidir (@prop:prec-nth-prime, @prop:prec-coding).
- Her döngünün tur sayısının girişte sabitlendiği LOOP programlarının hesapladığı fonksiyonlar tam da ilkel özyinelemeli fonksiyonlardır (@def:prec-loop-program, @alg:prec-loop, @thm:prec-loop, @fig:prec-loop). Döngülerin derinliği büyümeyi sınırlar.
- Eşzamanlı özyineleme ve daha önceki bütün değerleri kullanan değerler geçmişi özyinelemesi, bu sınıfın içinde kalır (@prop:prec-course-of-values).
- Ackermann-Péter fonksiyonu $A$, iç içe bir özyinelemeyle tanımlanır (@def:prec-ackermann). Satırları $n + 1$, $n + 2$, $2n + 3$, $2^{n + 3} - 3$ ve kule biçimindeki fonksiyonlardır (@fig:prec-growth). Yığınlı bir program onu hesaplar (@alg:prec-ackermann, @prop:prec-ackermann-computable, @fig:prec-ackermann-stack). Her ilkel özyinelemeli fonksiyon bir satırın altında kalır (@prop:prec-ackermann-monotone, @thm:prec-ackermann-dominates, @fig:prec-domination). Bu yüzden $n \mapsto A(n, n)$ tam ve hesaplanabilirdir ama ilkel özyinelemeli değildir (@thm:prec-ackermann-not-pr).
- Terimleri numaralamak ve köşegeni değiştirmek, böyle ikinci bir fonksiyon verir (@thm:prec-diagonal, @fig:prec-diagonal). Tam fonksiyonlardan oluşan hiçbir hesaplanabilir liste, hesaplanabilir tam fonksiyonların hepsini birden içermez. Bu da bizi Bölüm 4'teki kısmi fonksiyonlara götürür.

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{zero}$, $\operatorname{succ}$ | sıfır fonksiyonu ve ardıl | @sec:prec-initial |
| $\operatorname{proj}^k_i$ | $k$ argümanın $i$. argümana izdüşümü | @sec:prec-initial |
| $g \circ (f_1, \dots, f_l)$ | $g$ fonksiyonunun $f_1, \dots, f_l$ ile bileşkesi | @sec:prec-initial |
| $\operatorname{Rec}(f, g)$, $\operatorname{Rec}(a, g)$ | $f$ fonksiyonundan ya da $a$ sayısından, $g$ adımıyla, ilkel özyinelemeyle elde edilen fonksiyon | @sec:prec-recursion |
| $x \mathbin{\dot -} y$ | kesik çıkarma: $x \ge y$ ise $x - y$, değilse $0$ | @sec:prec-recursion |
| $\operatorname{sg}$, $\overline{\operatorname{sg}}$ | işaret fonksiyonu ($0$'da $0$, başka yerde $1$) ve $1 \mathbin{\dot -} \operatorname{sg}$ | @sec:prec-recursion |
| $\chi_P$ | bir $P$ yükleminin gösterge fonksiyonu | @sec:prec-predicates |
| $\mu y \le z \, [P(x, y)]$ | $P(x, y)$ koşulunu sağlayan en küçük $y \le z$; yoksa $z + 1$ | @sec:prec-predicates |
| $p_n$ | $n$. asal, $p_0 = 2$ | @sec:prec-predicates |
| $\operatorname{ex}(p, x)$ | $p$'nin $x$ içindeki üssü | @sec:prec-predicates |
| $\operatorname{cons}$, $\operatorname{hd}$, $\operatorname{tl}$ | bir sayıyı bir kodun önüne koymak; ilk eleman ve geri kalan | @sec:prec-predicates |
| $\overline{h}(x, y)$ | geçmiş, yani $h(x, y - 1), \dots, h(x, 0)$ değerlerinin kodu | @sec:prec-course-of-values |
| $A(m, n)$ | Ackermann-Péter fonksiyonu | @sec:prec-ackermann |
| $[t]$ | $t$ teriminin kodu | @sec:prec-diagonal |
| $f_e$ | kodların sırasına göre, aritesi $1$ olan $e$. terim | @sec:prec-diagonal |
| $d(e)$ | köşegen fonksiyonu $f_e(e) + 1$ | @sec:prec-diagonal |
