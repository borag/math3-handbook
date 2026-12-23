---
title: s-m-n teoremi
source: content/F5-computability/06-halting-problem/03-halt-smn.md
source_hash: "71bb5cd9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Evrensel program, girdi olarak bir program alır. **s-m-n teoremi** (s-m-n theorem) ise ters yönde çalışır: bir programın bazı girdilerini sabitler ve eski programdan hesaplanan yeni bir program verir. İkisi birlikte, programların numaraları üzerinde hesap yaparak başka programlardan program kurulmasını sağlar. Bu, cildin geri kalanındaki her indirgemenin arkasındaki araçtır.

::: theorem thm:halt-smn (s-m-n teoremi)
Her $m, n \ge 1$ için ilkel özyinelemeli bir $s^m_n \colon \mathbb{N}^{m + 1} \to \mathbb{N}$ fonksiyonu vardır öyle ki her $e$, her $a \in \mathbb{N}^m$ ve her $y \in \mathbb{N}^n$ için şu geçerlidir:
$$ \varphi^{(n)}_{s^m_n(e, a)}(y) \simeq \varphi^{(m + n)}_e(a, y). $$ {#eq:halt-smn}
:::

::: lean thm:halt-smn
:::

$P_{s^m_n(e, a)}$ programı, ilk $m$ girdisi $a$ olarak sabitlenmiş $P_e$ programıdır. Üç parçada kurulur.

::: algorithm alg:halt-smn (İlk girdileri sabitleyin)
1. girdi: $p$ komutlu bir $P$ programı, $n$ ve $a_1, \dots, a_m$
2. $z \leftarrow$ $m + n$ ile $P$'nin andığı yazmaçların en büyüğünden bir fazla; $Q \leftarrow$ boş program
3. $i = n, n - 1, \dots, 1$ için: $s$, $Q$'nun uzunluğunun bir fazlası olsun; $\mathrm{dec}(i, s + 3)$, $\mathrm{inc}(i + m)$, $\mathrm{dec}(z, s)$ komutlarını ekleyin
4. $j = 1, \dots, m$ için: $a_j$ tane $\mathrm{inc}(j)$ kopyası ekleyin
5. $h \leftarrow$ $Q$'nun uzunluğu; $P$'nin komutlarını ekleyin, her $\mathrm{dec}$ komutunun $k \ge 1$ olan her atlama hedefini $k + h$ ile değiştirin
6. $Q$'yu döndürün
:::

Adım 3'teki blok $R_i$'yi $R_{i + m}$'ye taşır: $\mathrm{dec}(i, s + 3)$ testi bir birim alır ya da bloktan çıkar, $\mathrm{dec}(z, s)$ ise “$s$'ye git” anlamına gelir, çünkü hiçbir şey $R_z$'yi artırmaz. Bloklar $i = n$'den aşağı doğru çalışır, bu yüzden $R_i$ içine taşınırken $R_{i + m}$ boştur. 4. adım $a$'yı $R_1, \dots, R_m$ yazmaçlarına yazar, 5. adım ise $P$'yi çalıştırır; atlamaları önekin uzunluğu $h$ kadar kaydırılmıştır. $0$'a atlama $0$'da kalır, $P$'nin sonunu aşan atlama $Q$'nun sonunu aşmış olarak kalır. Böylece $Q$, $P$'nin durduğu her yerde ve yalnızca orada durur. Go dilindeki `Smn` fonksiyonu $Q$'yu kurar.

@fig:halt-smn, ilk girdisi $2$ olarak sabitlenmiş Add programını gösteriyor. Paketin testleri @eq:halt-smn eşitliğini Add, Mult, Monus ve Rem için, ayrıca $(m, n) = (2, 1)$ ve $(1, 2)$ ile $2$'ye kadar girdilerde her $e < 5000$ için kontrol eder.

::: figure fig:halt-smn {fig=f5-halt-smn width=1.0}
Solda Add programı. Sağda $s^1_1(e_{\mathrm{Add}}, 2)$: $R_4$ boş yazmaç olmak üzere $R_1$'i $R_2$'ye taşıyan bir blok, iki $\mathrm{inc}(1)$ komutu ve her atlaması $5$ kaydırılmış Add. Oklar atlamaları gösterir. $y$ girdisinde $2 + y$ hesaplar.
:::

::: proof (@thm:halt-smn ispatı)
Yukarıdaki tartışmaya göre, @alg:halt-smn algoritmasındaki $Q$ programı $y$ girdisinde $h + 1$ numaralı komuta ulaştığında $R_1, \dots, R_m$ yazmaçlarında $a$, $R_{m + 1}, \dots, R_{m + n}$ yazmaçlarında $y$ vardır ve diğer her yazmaç $0$'dır. Buradan sonra $P_e$ programının $(a, y)$ üzerinde çalıştığı gibi çalışır, yani $\varphi^{(m + n)}_e(a, y)$ değerini hesaplar. $s^m_n(e, a)$, $P = P_e$ için $Q$'nun numarası olsun.

Şimdi $s^m_n$ fonksiyonunun ilkel özyinelemeli olduğunu görmemiz gerekir. @prop:prec-coding gereğince $z$, @thm:murec-step-primitive içindeki gibi $e$'nin bileşenleri üzerinde sınırlı bir maksimumdur. $Q$'nun $\ell$ numaralı komutunun numarası, $\ell$ üzerinde ilkel özyinelemeli durumlarla verilir. Bu numara, 3. adımda $\ell$, $m$, $n$ ve $z$'nin ilkel özyinelemeli bir fonksiyonudur; 4. adımda $2j + 1$'dir; 5. adımda ise atlama hedefi kaydırılmış $\operatorname{entry}(e, \ell - h)$ bileşenidir. $Q$'nun numarası da $3n + \sum a_j + \operatorname{lh}(e)$ komutun sonuncusundan ilkine doğru bir özyineleme ile kurulur (@thm:prec-closure).
:::

Mathlib'de kodları için $m = n = 1$ durumu vardır; birden çok girdi yerine ikililer kullanılır. `Nat.Partrec.Code.curry c n`, fonksiyonu $x$'i `c`'nin `Nat.pair n x` ikilisi üzerindeki değerine gönderen bir koddur. `Nat.Partrec.Code.smn` ise hesaplanabilir bir `f` fonksiyonunun bunu bütün kodlar için yaptığını ifade eder.

Teorem tek bir kalıpta, tekrar tekrar kullanılır. Program numaralarına giden bir $g(a)$ fonksiyonunun hesaplanabilir olduğunu göstermek için, $(a, y)$ üzerinde $P_{g(a)}$ programının $y$ üzerinde yapması gerekeni yapan, $m + n$ girdili bir program yazın; numarasına $e$ deyin; o zaman $g(a) = s^m_n(e, a)$ olur. Örneğin $P_e$ programı $(a, y)$ üzerinde $\Phi(a, a)$ hesabını çalıştırıp sonra $0$ çıktısı veriyorsa, $g(a) = s^1_1(e, a)$ olmak üzere $P_{g(a)}$ programı, $\varphi_a(a) \downarrow$ ise her $y$ için durur, değilse hiçbir $y$ için durmaz. Bölüm 7 indirgemelerini bu yolla kurar.

::: check chk:halt-smn
1. $s^1_1(e_{\mathrm{Add}}, 0)$ programını yazın. Kaç komutu var?
2. Adım 3'teki bloklar neden $i = n$'den $1$'e doğru çalışır? $m = 1$ ve $n = 2$ için, $i = 1, \dots, n$ sırasının yanlış sonuç verdiği bir girdi bulun.
3. $P_e$, $x \cdot y$ değerini hesaplasın. $s^1_1(e, 3)$ hangi fonksiyonu hesaplar?
:::
