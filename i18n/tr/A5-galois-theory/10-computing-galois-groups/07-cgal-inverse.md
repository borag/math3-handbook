---
title: Ters problem
source: content/A5-galois-theory/10-computing-galois-groups/07-cgal-inverse.md
source_hash: "be17a85e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki kısımlar bir polinomla başlayıp onun grubunu buldu. **Ters Galois problemi** (inverse Galois problem) bunun tersini sorar: sonlu bir $G$ grubu verildiğinde, $\operatorname{Gal}(L/\mathbb{Q}) \cong G$ olacak biçimde bir $L/\mathbb{Q}$ Galois genişlemesi var mıdır? Aynı soruyu şöyle de sorabiliriz: $G$, $\mathbb{Q}[x]$ içindeki bir polinomun grubu mudur? Bunun cevabını bütün sonlu gruplar için kimse bilmiyor. Bu kısım cevabı değişmeli gruplar için ispatlar ve geri kalan durumları özetler.

## Değişmeli gruplar

Siklotomik cisimlerin grupları değişmelidir ve bu cisimlerin alt cisimleri her değişmeli grubu verir.

::: theorem thm:cgal-abelian-inverse (Her sonlu değişmeli grup Q üzerinde ortaya çıkar) {lean="none: the proof needs primes in arithmetic progressions, which is left to a later pass"}
$A$ sonlu bir değişmeli grup olsun. O zaman bir siklotomik cismin içinde, $\operatorname{Gal}(E/\mathbb{Q}) \cong A$ olan bir $E/\mathbb{Q}$ Galois genişlemesi vardır.
:::

::: proof
@thm:fab-structure gereğince, bazı $n_j \geq 2$ sayıları için $A \cong C_{n_1} \times \dots \times C_{n_r}$ olur. @prop:cycl-primes-1-mod-n, 2. madde, gereğince her $j$ için $p \equiv 1 \pmod{n_j}$ olan sonsuz sayıda asal vardır. Bu yüzden her $j$ için $p_j \equiv 1 \pmod{n_j}$ olacak biçimde birbirinden farklı $p_1, \dots, p_r$ asallarını seçebiliriz. $m = p_1 \cdots p_r$ ve $G = \operatorname{Gal}(\mathbb{Q}(\zeta_m)/\mathbb{Q})$ olsun.

@thm:cycl-galois-group gereğince $G \cong (\mathbb{Z}/m\mathbb{Z})^\times$ olur. Çin kalan teoremi (@cor:rcrt-f1) bir halka izomorfizması olarak $\mathbb{Z}/m \cong \prod_j \mathbb{Z}/p_j$ verir ve bir çarpımın tersinir elemanları, tersinir elemanların çarpımıdır (@prop:rcrt-units-product). Böylece şu bulunur:
$$ G \cong (\mathbb{Z}/p_1)^\times \times \dots \times (\mathbb{Z}/p_r)^\times \cong C_{p_1 - 1} \times \dots \times C_{p_r - 1} , $$
çünkü her $(\mathbb{Z}/p_j)^\times$ devirlidir (@prop:fab-field-cyclic). $n_j$ sayısı $p_j - 1$'i böldüğü için $g \mapsto g^{(p_j - 1)/n_j}$ dönüşümü $C_{p_j - 1}$ grubunu, mertebesi $n_j$ olan alt grubuna, yani $C_{n_j}$'ye örten biçimde gönderir. Bu dönüşümler birlikte örten bir $G \to A$ homomorfizması verir. Çekirdeği $N$, $N$'nin sabit cismi de $E$ olsun. $G$ değişmeli olduğu için $N$ normaldir ve @thm:ftgt-fundamental, 3. madde, gereğince $E/\mathbb{Q}$ bir Galois genişlemesidir ve grubu $G/N \cong A$ olur.
:::

::: example ex:cgal-abelian-small (İki küçük durum)
1. $A = C_3$ için $p = 7$ alın. $(\mathbb{Z}/7)^\times$ grubunda mertebesi 2 olan alt grup $\{\pm 1\}$'dir ve sabit cismi gerçek alt cisim $\mathbb{Q}(\zeta_7 + \zeta_7^{-1})$'dir. $2\cos(2\pi/7)$ sayısının minimal polinomu $x^3 + x^2 - 2x - 1$'dir. Bu, @ex:cgal-cubic-discriminants örneğindeki $\Delta = 49$ olan kübik polinomdur.
2. $A = C_2 \times C_2$ için $p_1 = 3$ ve $p_2 = 5$ alın. O zaman $G \cong C_2 \times C_4$ olur ve $E$, karelerin sabit cismidir. @prop:cycl-quadratic-subfield gereğince $\sqrt{-3} \in \mathbb{Q}(\zeta_3)$ ve $\sqrt 5 \in \mathbb{Q}(\zeta_5)$ olduğundan $E = \mathbb{Q}(\sqrt{-3}, \sqrt 5)$ bulunur.
:::

Kronecker-Weber teoremi (@thm:cycl-kronecker-weber) karşıtını ekler: $\mathbb{Q}$ üzerindeki her Abel genişlemesi bir siklotomik cismin içindedir. Yani $\mathbb{Q}$ üzerindeki her Abel genişlemesi bir siklotomik cisimde yer alır. Ama ispatın kullandığı, $m$'nin tek sayı ve karesiz olduğu $\mathbb{Q}(\zeta_m)$ cisimlerinden birinde yer almak zorunda değildir; örneğin $\mathbb{Q}(i)$ bunların hiçbirinde yer almaz.

## Değişmeli grupların ötesi

Değişmeli olmayan gruplar için böyle düzenli bir cisim kaynağı yoktur. Ana araç Hilbert'in bir teoremidir. $f \in \mathbb{Q}(t)[x]$ polinomunun, rasyonel fonksiyonlar cismi $\mathbb{Q}(t)$ üzerinde bir Galois grubu vardır. Hilbert, $t$ değerlerinin çoğunun bu grubu koruduğunu gösterdi.

::: proposition prop:cgal-hilbert-irreducibility (Hilbert'in indirgenemezlik teoremi) {lean="none: Hilbert's irreducibility theorem is not in Mathlib, and its proof is beyond this volume"}
$f \in \mathbb{Q}[t_1, \dots, t_k][x]$, $\mathbb{Q}(t_1, \dots, t_k)$ cismi üzerinde indirgenemez, ayrılabilir ve grubu $G$ olan bir polinom olsun. O zaman, $f(c, x)$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğu ve grubunun $G$ olduğu sonsuz sayıda $c \in \mathbb{Q}^k$ vardır.
:::

Bunu ispatlamıyoruz; bölümün notları ispatlara yol gösterir. Teoremi şu genel polinoma uygulayın:
$$ f = x^n - t_1x^{n-1} + t_2x^{n-2} - \dots + (-1)^nt_n , $$
burada katsayılar yeni değişkenlerdir. Kökleri $y_1, \dots, y_n$ için $t_k = e_k(y_1, \dots, y_n)$ olur ve bu kökler bağımsız değişkenlerdir. Bu yüzden parçalanma cismi $\mathbb{Q}(y_1, \dots, y_n)$ olur. $y_i$ kökleri üzerindeki her permütasyon, $\mathbb{Q}(t)$ üzerinde bir otomorfizmadır ve grup $S_n$'dir. Hilbert teoremi gereğince $S_n$, her $n$ için $\mathbb{Q}[x]$ içindeki bir polinomun grubudur. Hilbert aynı makalede $A_n$ grubunu da elde etti.

Diğer sonuçlar daha fazla araç gerektirir. Shafarevich, her sonlu çözülebilir grubun $\mathbb{Q}$ üzerinde ortaya çıktığını ispatladı. Noether, $\mathbb{Q}(y_1, \dots, y_n)$ üzerinde etki eden bir grubun değişmezler cisminin ne zaman kendisi de bir rasyonel fonksiyonlar cismi olduğunu sordu. Öyle olduğunda Hilbert teoremi grubu $\mathbb{Q}$ üzerinde verir, ama bazı gruplar için cevap hayırdır. Katılık yöntemleri sonlu basit grupların çoğunu gerçekler. Biri dışında bütün sporadik basit grupların $\mathbb{Q}$ üzerinde ortaya çıktığı bilinmektedir; bu istisna Mathieu grubu $M_{23}$'tür [@malle1999].

## Mertebesi en çok 8 olan gruplar

Mertebesi en çok 8 olan her grup, bu ciltte bir polinomun grubu olarak ortaya çıkar. Tablo her biri için bir polinom verir.

| mertebe | grup | polinom | nerede |
| --- | --- | --- | --- |
| 1 | $1$ | $x$ | |
| 2 | $C_2$ | $x^2 + 1$ | |
| 3 | $C_3$ | $x^3 - 3x + 1$ | @ex:cgal-cubic-groups |
| 4 | $C_4$ | $x^4 - 4x^2 + 2$ | @ex:cgal-quartic-groups |
| 4 | $V_4$ | $x^4 + 1$ | @ex:cgal-quartic-groups |
| 5 | $C_5$ | $x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$ | @ex:cgal-sextic-four |
| 6 | $C_6$ | $\Phi_7$ | @thm:cycl-galois-group |
| 6 | $S_3$ | $x^3 - 2$ | @ex:cgal-cubic-groups |
| 7 | $C_7$ | $x^7 + x^6 - 12x^5 - 7x^4 + 28x^3 + 14x^2 - 9x + 1$ | $\zeta_{29}$ için bir Gauss periyodu |
| 8 | $C_8$ | $x^8 + x^7 - 7x^6 - 6x^5 + 15x^4 + 10x^3 - 10x^2 - 4x + 1$ | $2\cos(2\pi/17)$ |
| 8 | $C_4 \times C_2$ | $\Phi_{15}$ | @thm:cycl-galois-group |
| 8 | $C_2^3$ | $x^8 - 40x^6 + 352x^4 - 960x^2 + 576$ | $\sqrt 2 + \sqrt 3 + \sqrt 5$ |
| 8 | $D_4$ | $x^4 - 2$ | @prop:ftgt-d4 |
| 8 | $Q_8$ (@def:cos-quaternion) | $x^8 - 24x^6 + 144x^4 - 288x^2 + 144$ | $\sqrt{(2 + \sqrt 2)(3 + \sqrt 3)}$ |

$C_7$ satırı, $\zeta = \zeta_{29}$ için $\zeta + \zeta^{12} + \zeta^{17} + \zeta^{28}$ Gauss periyodunun minimal polinomudur. Bu, $(\mathbb{Z}/29)^\times$ grubunun mertebesi 4 olan alt grubu üzerindeki toplamdır (@def:cycl-gauss-period). Cismi, bu alt grubun sabit cismidir ve 7. dereceden devirli bir genişlemedir. $C_8$ satırı $\mathbb{Q}(\zeta_{17})$ cisminin gerçek alt cismidir. $Q_8$ satırı en zor olanıdır. $\mathbb{Q}(\sqrt{(2 + \sqrt 2)(3 + \sqrt 3)})$ cismi klasik bir örnektir: $\mathbb{Q}$ üzerinde bir Galois genişlemesidir, derecesi 8'dir ve grubu kuaterniyon grubudur (@exr:cgal-q8).

::: check chk:cgal-inverse
1. @thm:cgal-abelian-inverse ispatını $A = C_5$ için izleyin. Hangi asalı ve hangi siklotomik cismi kullanır?
2. $A = C_2 \times C_2$ için ispat neden aynı $p$ asalını iki kez kullanamaz?
3. $x^4 + 1$ polinomu, grubu $S_4$ olan dördüncü dereceden genel polinomun bir özelleştirmesi midir? Bu, Hilbert teoremiyle çelişir mi?
:::
